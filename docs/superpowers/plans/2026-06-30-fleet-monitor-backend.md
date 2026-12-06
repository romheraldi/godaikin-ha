# GO DAIKIN Fleet Monitor — Backend Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the backend (infra + worker + API) for GO DAIKIN fleet monitoring — Docker Compose, 180s polling of up to 50,000 AC units, FastAPI REST + WebSocket, testable with curl.

**Architecture:** Worker container polls GO DAIKIN cloud API every 180s via `gethomepage` (which already includes full shadowState), writes current state to Redis + time-series to PostgreSQL. FastAPI API container reads Redis for low-latency responses and serves REST + WebSocket. Five containers: `worker`, `api`, `frontend` (placeholder nginx), `redis`, `postgres`.

**Tech Stack:** Python 3.11, FastAPI 0.110, SQLAlchemy 2.x async, asyncpg, redis-py 4.x async, cryptography (Fernet), aiosmtplib, python-jose, bcrypt, pytest + pytest-asyncio, fakeredis; PostgreSQL 15, Redis 7.

## Global Constraints

- New project at `/Users/romheraldi/Project/go-daikin/godaikin-fleet/` (sibling of `godaikin-ha/`)
- Python 3.11+ in all containers
- SQLAlchemy 2.x async style only — no sync sessions anywhere
- PostgreSQL 15, Redis 7
- **Container-internal ports:** postgres=5432, redis=6379, api=8092
- **Host-mapped ports:** postgres=54322, redis=6377, api=8092, frontend=3005
- Docker Compose build context: project root (`godaikin-fleet/`) so Dockerfiles can `COPY godaikin_client/`
- `godaikin_client/` files copied verbatim from `godaikin-ha/custom_components/godaikin/{api,auth,types}.py` — no modifications to those files
- GO DAIKIN account passwords encrypted with Fernet (CREDENTIAL_ENCRYPTION_KEY = 64-char hex = 32 bytes)
- Dashboard JWT: HS256, 24h expiry, secret from JWT_SECRET env
- Admin user seeded on API startup when `users` table is empty (ADMIN_USERNAME + ADMIN_PASSWORD env vars)
- Worker semaphore: `asyncio.Semaphore(20)` — max 20 concurrent account polls
- Poll interval: 180s; on-demand refresh: 5s after control command
- All secrets via env vars — never hardcoded
- No TimescaleDB — use native PostgreSQL with index on `(unit_id, time DESC)` for `state_history`

---

## File Map

```
godaikin-fleet/
├── docker-compose.yml
├── .env.example
├── .gitignore
├── godaikin_client/              # copied from godaikin-ha
│   ├── __init__.py               # empty
│   ├── api.py
│   ├── auth.py
│   └── types.py
├── migrations/
│   ├── 001_initial_schema.sql
│   └── run_migrations.py
├── worker/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── crypto.py                 # Fernet encrypt/decrypt
│   ├── alerter.py                # error detection + email
│   ├── poller.py                 # per-account poll logic
│   ├── main.py                   # event loop + 180s cycle
│   └── tests/
│       ├── test_poller.py
│       └── test_alerter.py
└── api/
    ├── Dockerfile
    ├── requirements.txt
    ├── config.py                 # env var config singleton
    ├── crypto.py                 # Fernet encrypt/decrypt (same as worker)
    ├── db.py                     # SQLAlchemy async engine + session
    ├── models.py                 # SQLAlchemy ORM models
    ├── schemas.py                # Pydantic request/response models
    ├── redis_client.py           # Redis connection singleton
    ├── deps.py                   # FastAPI dependencies (auth, db, redis)
    ├── client_cache.py           # in-memory ApiClient cache for control commands
    ├── main.py                   # FastAPI app + lifespan
    ├── routers/
    │   ├── auth.py               # POST /auth/login
    │   ├── accounts.py           # GET/POST/DELETE /accounts
    │   ├── units.py              # GET /units, GET /units/{id}/history, POST /units/{id}/control
    │   ├── alerts.py             # GET /alerts
    │   ├── settings.py           # GET/PUT /settings (SMTP config)
    │   └── ws.py                 # WS /ws + Redis keyspace broadcaster
    └── tests/
        ├── conftest.py           # test DB + fakeredis fixtures
        ├── test_auth.py
        ├── test_accounts.py
        └── test_units.py
```

---

### Task 1: Project Scaffold

**Files:**
- Create: `godaikin-fleet/docker-compose.yml`
- Create: `godaikin-fleet/.env.example`
- Create: `godaikin-fleet/.gitignore`
- Create: `godaikin-fleet/godaikin_client/__init__.py`
- Copy: `godaikin-fleet/godaikin_client/api.py` (from godaikin-ha)
- Copy: `godaikin-fleet/godaikin_client/auth.py`
- Copy: `godaikin-fleet/godaikin_client/types.py`

**Interfaces:**
- Produces: `godaikin_client` importable as a package; env vars defined in `.env.example`

- [ ] **Step 1: Create project directory**

```bash
mkdir -p /Users/romheraldi/Project/go-daikin/godaikin-fleet
cd /Users/romheraldi/Project/go-daikin/godaikin-fleet
git init
```

- [ ] **Step 2: Copy godaikin_client**

```bash
mkdir -p godaikin_client
touch godaikin_client/__init__.py
cp ../godaikin-ha/custom_components/godaikin/api.py godaikin_client/
cp ../godaikin-ha/custom_components/godaikin/auth.py godaikin_client/
cp ../godaikin-ha/custom_components/godaikin/types.py godaikin_client/
```

- [ ] **Step 3: Fix relative imports in copied files**

`api.py` and `types.py` use `from .auth import AuthClient` and `from .types import *`. These relative imports work as-is since `godaikin_client/` is a package. Verify:

```bash
cd /Users/romheraldi/Project/go-daikin/godaikin-fleet
python3 -c "from godaikin_client.auth import AuthClient; print('OK')"
python3 -c "from godaikin_client.types import Aircond, ShadowState; print('OK')"
python3 -c "from godaikin_client.api import ApiClient; print('OK')"
```

Expected: three `OK` lines. If import errors appear, check that `godaikin_client/__init__.py` exists.

- [ ] **Step 4: Write .gitignore**

```
.env
__pycache__/
*.pyc
.pytest_cache/
node_modules/
dist/
```

- [ ] **Step 5: Write .env.example**

```env
# Postgres (host port 54322 maps to container port 5432)
POSTGRES_DB=godaikin_fleet
POSTGRES_USER=godaikin
POSTGRES_PASSWORD=changeme

# Redis (host port 6377 maps to container port 6379)
# (no separate env needed — hardcoded in compose)

# API
JWT_SECRET=change-this-to-a-long-random-string
# 32 bytes as 64 hex chars: python3 -c "import os,binascii; print(binascii.hexlify(os.urandom(32)).decode())"
CREDENTIAL_ENCRYPTION_KEY=0000000000000000000000000000000000000000000000000000000000000000

# Admin dashboard user (seeded on first startup)
ADMIN_USERNAME=admin
ADMIN_PASSWORD=changeme

# Email alerts (leave blank to disable)
SMTP_HOST=
SMTP_PORT=587
SMTP_USER=
SMTP_PASSWORD=
SMTP_FROM=
ALERT_EMAIL_TO=
```

- [ ] **Step 6: Write docker-compose.yml**

```yaml
version: '3.9'

services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "54322:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 10

  redis:
    image: redis:7-alpine
    ports:
      - "6377:6379"
    command: redis-server --notify-keyspace-events KEA
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 10

  migrations:
    build:
      context: .
      dockerfile: migrations/Dockerfile
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_DB}
    depends_on:
      postgres:
        condition: service_healthy

  worker:
    build:
      context: .
      dockerfile: worker/Dockerfile
    environment:
      DATABASE_URL: postgresql+asyncpg://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_DB}
      REDIS_URL: redis://redis:6379
      CREDENTIAL_ENCRYPTION_KEY: ${CREDENTIAL_ENCRYPTION_KEY}
      SMTP_HOST: ${SMTP_HOST}
      SMTP_PORT: ${SMTP_PORT:-587}
      SMTP_USER: ${SMTP_USER}
      SMTP_PASSWORD: ${SMTP_PASSWORD}
      SMTP_FROM: ${SMTP_FROM}
      ALERT_EMAIL_TO: ${ALERT_EMAIL_TO}
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
      migrations:
        condition: service_completed_successfully
    restart: unless-stopped

  api:
    build:
      context: .
      dockerfile: api/Dockerfile
    ports:
      - "8092:8092"
    environment:
      DATABASE_URL: postgresql+asyncpg://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_DB}
      REDIS_URL: redis://redis:6379
      JWT_SECRET: ${JWT_SECRET}
      CREDENTIAL_ENCRYPTION_KEY: ${CREDENTIAL_ENCRYPTION_KEY}
      ADMIN_USERNAME: ${ADMIN_USERNAME:-admin}
      ADMIN_PASSWORD: ${ADMIN_PASSWORD}
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
      migrations:
        condition: service_completed_successfully
    restart: unless-stopped

  frontend:
    image: nginx:alpine
    ports:
      - "3005:80"
    # Placeholder until Plan 2 (Frontend) is built

volumes:
  postgres_data:
```

- [ ] **Step 7: Commit scaffold**

```bash
git add .
git commit -m "chore: scaffold godaikin-fleet project"
```

---

### Task 2: Database Schema + Migration

**Files:**
- Create: `godaikin-fleet/migrations/001_initial_schema.sql`
- Create: `godaikin-fleet/migrations/run_migrations.py`
- Create: `godaikin-fleet/migrations/Dockerfile`

**Interfaces:**
- Produces: tables `users`, `accounts`, `units`, `state_history`, `error_events`, `settings`

- [ ] **Step 1: Write 001_initial_schema.sql**

```sql
-- migrations/001_initial_schema.sql

CREATE TABLE IF NOT EXISTS users (
    id SERIAL PRIMARY KEY,
    username TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS accounts (
    id SERIAL PRIMARY KEY,
    label TEXT NOT NULL,
    username TEXT NOT NULL UNIQUE,
    password_enc TEXT NOT NULL,
    active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS units (
    id SERIAL PRIMARY KEY,
    account_id INT NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
    thing_name TEXT NOT NULL UNIQUE,
    ac_name TEXT NOT NULL,
    ac_group TEXT,
    unit_index INT,
    last_seen TIMESTAMPTZ
);

CREATE TABLE IF NOT EXISTS state_history (
    time TIMESTAMPTZ NOT NULL,
    unit_id INT NOT NULL REFERENCES units(id) ON DELETE CASCADE,
    power_w INT,
    room_temp INT,
    outdoor_temp INT,
    target_temp INT,
    mode SMALLINT,
    fan SMALLINT,
    is_on BOOLEAN,
    error_code INT,
    is_connected BOOLEAN
);

CREATE INDEX IF NOT EXISTS idx_state_history_unit_time
    ON state_history(unit_id, time DESC);

CREATE TABLE IF NOT EXISTS error_events (
    id SERIAL PRIMARY KEY,
    unit_id INT NOT NULL REFERENCES units(id) ON DELETE CASCADE,
    error_code INT,
    detected_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    resolved_at TIMESTAMPTZ,
    email_sent BOOLEAN NOT NULL DEFAULT false
);

CREATE TABLE IF NOT EXISTS settings (
    key TEXT PRIMARY KEY,
    value TEXT
);

INSERT INTO settings (key, value) VALUES
    ('smtp_host', ''),
    ('smtp_port', '587'),
    ('smtp_user', ''),
    ('smtp_password', ''),
    ('smtp_from', ''),
    ('alert_email_to', ''),
    ('state_history_retention_days', '0')
ON CONFLICT DO NOTHING;
```

- [ ] **Step 2: Write run_migrations.py**

```python
# migrations/run_migrations.py
import asyncio
import os
from pathlib import Path
import asyncpg

async def run() -> None:
    dsn = os.environ["DATABASE_URL"]
    conn = await asyncpg.connect(dsn)
    sql = (Path(__file__).parent / "001_initial_schema.sql").read_text()
    await conn.execute(sql)
    await conn.close()
    print("Migrations complete")

if __name__ == "__main__":
    asyncio.run(run())
```

- [ ] **Step 3: Write migrations/Dockerfile**

```dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install asyncpg
COPY migrations/ .
CMD ["python", "run_migrations.py"]
```

- [ ] **Step 4: Test migration locally**

```bash
# Spin up only postgres
docker compose up postgres -d
sleep 3

# Run migrations
docker compose run --rm migrations

# Verify tables exist
psql postgresql://godaikin:changeme@localhost:54322/godaikin_fleet -c "\dt"
```

Expected output includes: `accounts`, `error_events`, `settings`, `state_history`, `units`, `users`.

- [ ] **Step 5: Commit**

```bash
git add migrations/
git commit -m "feat: add database schema and migration runner"
```

---

### Task 3: API Foundation

**Files:**
- Create: `godaikin-fleet/api/requirements.txt`
- Create: `godaikin-fleet/api/config.py`
- Create: `godaikin-fleet/api/crypto.py`
- Create: `godaikin-fleet/api/db.py`
- Create: `godaikin-fleet/api/models.py`
- Create: `godaikin-fleet/api/schemas.py`
- Create: `godaikin-fleet/api/redis_client.py`
- Create: `godaikin-fleet/api/deps.py`
- Create: `godaikin-fleet/api/client_cache.py`

**Interfaces:**
- Produces:
  - `config.Config` singleton at `config.cfg`
  - `crypto.encrypt(plaintext: str) -> str`, `crypto.decrypt(ciphertext: str) -> str`
  - `db.SessionLocal` (async sessionmaker), `db.Base` (DeclarativeBase)
  - `models.User`, `models.Account`, `models.Unit`, `models.ErrorEvent`, `models.Setting`
  - `schemas.LoginRequest`, `schemas.LoginResponse`, `schemas.AccountCreate`, `schemas.AccountResponse`, `schemas.UnitState`, `schemas.HistoryPoint`, `schemas.ControlRequest`, `schemas.AlertResponse`, `schemas.SmtpSettings`, `schemas.SmtpSettingsUpdate`
  - `redis_client.get_redis() -> aioredis.Redis`, `redis_client.close_redis()`
  - `deps.get_db()`, `deps.get_current_user()`
  - `client_cache.api_client_cache` (singleton `ApiClientCache`)

- [ ] **Step 1: Write api/requirements.txt**

```
fastapi==0.110.0
uvicorn[standard]==0.29.0
sqlalchemy[asyncio]==2.0.29
asyncpg==0.29.0
redis[asyncio]==5.0.3
python-jose[cryptography]==3.3.0
bcrypt==4.1.2
cryptography==42.0.5
aiosmtplib==3.0.1
pydantic==2.6.4
httpx==0.27.0
pytest==8.1.1
pytest-asyncio==0.23.6
fakeredis[aioredis]==2.21.3
```

- [ ] **Step 2: Write api/config.py**

```python
import os

class _Config:
    @property
    def database_url(self) -> str:
        return os.environ["DATABASE_URL"]

    @property
    def redis_url(self) -> str:
        return os.environ["REDIS_URL"]

    @property
    def jwt_secret(self) -> str:
        return os.environ["JWT_SECRET"]

    @property
    def credential_encryption_key(self) -> str:
        return os.environ["CREDENTIAL_ENCRYPTION_KEY"]

    @property
    def admin_username(self) -> str:
        return os.environ.get("ADMIN_USERNAME", "admin")

    @property
    def admin_password(self) -> str:
        return os.environ.get("ADMIN_PASSWORD", "")

cfg = _Config()
```

- [ ] **Step 3: Write api/crypto.py**

```python
import base64
import os
from cryptography.fernet import Fernet

def _fernet() -> Fernet:
    raw = bytes.fromhex(os.environ["CREDENTIAL_ENCRYPTION_KEY"])
    return Fernet(base64.urlsafe_b64encode(raw))

def encrypt(plaintext: str) -> str:
    return _fernet().encrypt(plaintext.encode()).decode()

def decrypt(ciphertext: str) -> str:
    return _fernet().decrypt(ciphertext.encode()).decode()
```

- [ ] **Step 4: Write api/db.py**

```python
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker
from sqlalchemy.orm import DeclarativeBase
from .config import cfg

engine = create_async_engine(cfg.database_url, pool_size=10, max_overflow=20)
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)

class Base(DeclarativeBase):
    pass
```

- [ ] **Step 5: Write api/models.py**

```python
from datetime import datetime
from sqlalchemy import Boolean, ForeignKey, Integer, SmallInteger, Text
from sqlalchemy.orm import Mapped, mapped_column, relationship
from .db import Base

class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    username: Mapped[str] = mapped_column(Text, unique=True, nullable=False)
    password_hash: Mapped[str] = mapped_column(Text, nullable=False)
    created_at: Mapped[datetime] = mapped_column(nullable=False)

class Account(Base):
    __tablename__ = "accounts"
    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    label: Mapped[str] = mapped_column(Text, nullable=False)
    username: Mapped[str] = mapped_column(Text, unique=True, nullable=False)
    password_enc: Mapped[str] = mapped_column(Text, nullable=False)
    active: Mapped[bool] = mapped_column(Boolean, nullable=False, default=True)
    created_at: Mapped[datetime] = mapped_column(nullable=False)
    units: Mapped[list["Unit"]] = relationship("Unit", back_populates="account")

class Unit(Base):
    __tablename__ = "units"
    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    account_id: Mapped[int] = mapped_column(ForeignKey("accounts.id", ondelete="CASCADE"), nullable=False)
    thing_name: Mapped[str] = mapped_column(Text, unique=True, nullable=False)
    ac_name: Mapped[str] = mapped_column(Text, nullable=False)
    ac_group: Mapped[str | None] = mapped_column(Text)
    unit_index: Mapped[int | None] = mapped_column(Integer)
    last_seen: Mapped[datetime | None] = mapped_column()
    account: Mapped[Account] = relationship("Account", back_populates="units")

class ErrorEvent(Base):
    __tablename__ = "error_events"
    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    unit_id: Mapped[int] = mapped_column(ForeignKey("units.id", ondelete="CASCADE"), nullable=False)
    error_code: Mapped[int | None] = mapped_column(Integer)
    detected_at: Mapped[datetime] = mapped_column(nullable=False)
    resolved_at: Mapped[datetime | None] = mapped_column()
    email_sent: Mapped[bool] = mapped_column(Boolean, nullable=False, default=False)

class Setting(Base):
    __tablename__ = "settings"
    key: Mapped[str] = mapped_column(Text, primary_key=True)
    value: Mapped[str | None] = mapped_column(Text)
```

- [ ] **Step 6: Write api/schemas.py**

```python
from datetime import datetime
from typing import Optional
from pydantic import BaseModel

class LoginRequest(BaseModel):
    username: str
    password: str

class LoginResponse(BaseModel):
    access_token: str
    token_type: str = "bearer"

class AccountCreate(BaseModel):
    label: str
    username: str
    password: str

class AccountResponse(BaseModel):
    id: int
    label: str
    username: str
    active: bool
    created_at: datetime
    model_config = {"from_attributes": True}

class UnitState(BaseModel):
    unit_id: int
    thing_name: str
    ac_name: str
    ac_group: Optional[str]
    account_id: int
    is_on: bool
    mode: int
    fan: int
    room_temp: int
    target_temp: int
    outdoor_temp: int
    power_w: int
    error_code: int
    is_connected: bool
    last_seen: Optional[datetime]

class HistoryPoint(BaseModel):
    time: datetime
    power_w: Optional[int]
    room_temp: Optional[int]
    outdoor_temp: Optional[int]
    target_temp: Optional[int]
    is_on: Optional[bool]
    error_code: Optional[int]

class ControlRequest(BaseModel):
    action: str
    value: Optional[str | int | bool] = None

class AlertResponse(BaseModel):
    id: int
    unit_id: int
    error_code: Optional[int]
    detected_at: datetime
    email_sent: bool
    model_config = {"from_attributes": True}

class SmtpSettings(BaseModel):
    smtp_host: str
    smtp_port: int
    smtp_user: str
    smtp_from: str
    alert_email_to: str
    state_history_retention_days: int

class SmtpSettingsUpdate(SmtpSettings):
    smtp_password: str
```

- [ ] **Step 7: Write api/redis_client.py**

```python
import redis.asyncio as aioredis
from .config import cfg

_redis: aioredis.Redis | None = None

async def get_redis() -> aioredis.Redis:
    global _redis
    if _redis is None:
        _redis = aioredis.from_url(cfg.redis_url, decode_responses=True)
    return _redis

async def close_redis() -> None:
    global _redis
    if _redis:
        await _redis.aclose()
        _redis = None
```

- [ ] **Step 8: Write api/deps.py**

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from jose import JWTError, jwt
from sqlalchemy.ext.asyncio import AsyncSession
from .config import cfg
from .db import SessionLocal
from .redis_client import get_redis

bearer = HTTPBearer()

async def get_db():
    async with SessionLocal() as session:
        yield session

async def get_current_user(
    creds: HTTPAuthorizationCredentials = Depends(bearer),
) -> dict:
    try:
        return jwt.decode(creds.credentials, cfg.jwt_secret, algorithms=["HS256"])
    except JWTError:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Invalid token")
```

- [ ] **Step 9: Write api/client_cache.py**

```python
import asyncio
from godaikin_client.api import ApiClient
from godaikin_client.auth import AuthClient

class ApiClientCache:
    def __init__(self) -> None:
        self._clients: dict[int, ApiClient] = {}
        self._lock = asyncio.Lock()

    async def get(self, account_id: int, username: str, password: str) -> ApiClient:
        async with self._lock:
            if account_id not in self._clients:
                auth = AuthClient(username, password)
                client = ApiClient(auth)
                await client.get_airconds()  # populates airconds_by_unique_id
                self._clients[account_id] = client
            return self._clients[account_id]

    def invalidate(self, account_id: int) -> None:
        self._clients.pop(account_id, None)

api_client_cache = ApiClientCache()
```

- [ ] **Step 10: Commit**

```bash
git add api/
git commit -m "feat: add API foundation (config, crypto, db, models, schemas, deps)"
```

---

### Task 4: API Auth Router + Admin Seeding

**Files:**
- Create: `godaikin-fleet/api/routers/__init__.py`
- Create: `godaikin-fleet/api/routers/auth.py`
- Create: `godaikin-fleet/api/tests/__init__.py`
- Create: `godaikin-fleet/api/tests/conftest.py`
- Create: `godaikin-fleet/api/tests/test_auth.py`

**Interfaces:**
- Consumes: `deps.get_db`, `models.User`, `schemas.LoginRequest/Response`, `config.cfg`
- Produces: `POST /auth/login → LoginResponse`, `create_token(username) -> str`; admin seeding function `seed_admin_user()`

- [ ] **Step 1: Write failing test**

```python
# api/tests/conftest.py
import pytest
import pytest_asyncio
import os
os.environ.setdefault("DATABASE_URL", "postgresql+asyncpg://test:test@localhost:54322/test")
os.environ.setdefault("REDIS_URL", "redis://localhost:6377")
os.environ.setdefault("JWT_SECRET", "test-secret-key")
os.environ.setdefault("CREDENTIAL_ENCRYPTION_KEY", "a" * 64)
os.environ.setdefault("ADMIN_USERNAME", "admin")
os.environ.setdefault("ADMIN_PASSWORD", "testpass")

import fakeredis.aioredis
from httpx import AsyncClient, ASGITransport
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker
from sqlalchemy import text

from api.db import Base
from api import redis_client

TEST_DB_URL = "sqlite+aiosqlite:///./test.db"

@pytest_asyncio.fixture(scope="function")
async def db_session():
    engine = create_async_engine("sqlite+aiosqlite:///:memory:")
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    session_factory = async_sessionmaker(engine, expire_on_commit=False)
    async with session_factory() as session:
        yield session
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
    await engine.dispose()

@pytest_asyncio.fixture
async def fake_redis():
    r = fakeredis.aioredis.FakeRedis(decode_responses=True)
    redis_client._redis = r
    yield r
    redis_client._redis = None

@pytest_asyncio.fixture
async def client(db_session, fake_redis):
    from api.main import app
    from api.deps import get_db
    from api.redis_client import get_redis

    async def override_db():
        yield db_session

    async def override_redis():
        return fake_redis

    app.dependency_overrides[get_db] = override_db
    app.dependency_overrides[get_redis] = override_redis
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as c:
        yield c
    app.dependency_overrides.clear()
```

```python
# api/tests/test_auth.py
import pytest
import bcrypt
from api.models import User
from datetime import datetime, timezone

@pytest.mark.asyncio
async def test_login_success(client, db_session):
    hashed = bcrypt.hashpw(b"testpass", bcrypt.gensalt()).decode()
    db_session.add(User(username="admin", password_hash=hashed, created_at=datetime.now(timezone.utc)))
    await db_session.commit()

    resp = await client.post("/auth/login", json={"username": "admin", "password": "testpass"})
    assert resp.status_code == 200
    data = resp.json()
    assert "access_token" in data
    assert data["token_type"] == "bearer"

@pytest.mark.asyncio
async def test_login_wrong_password(client, db_session):
    hashed = bcrypt.hashpw(b"correct", bcrypt.gensalt()).decode()
    db_session.add(User(username="admin", password_hash=hashed, created_at=datetime.now(timezone.utc)))
    await db_session.commit()

    resp = await client.post("/auth/login", json={"username": "admin", "password": "wrong"})
    assert resp.status_code == 401

@pytest.mark.asyncio
async def test_login_unknown_user(client):
    resp = await client.post("/auth/login", json={"username": "nobody", "password": "x"})
    assert resp.status_code == 401
```

- [ ] **Step 2: Run test — expect FAIL (app doesn't exist yet)**

```bash
cd /Users/romheraldi/Project/go-daikin/godaikin-fleet
pip install -r api/requirements.txt aiosqlite
pytest api/tests/test_auth.py -v
```

Expected: `ModuleNotFoundError` or `ImportError` — app not written yet.

- [ ] **Step 3: Write api/routers/auth.py**

```python
from datetime import datetime, timedelta, timezone
from fastapi import APIRouter, Depends, HTTPException, status
from jose import jwt
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
import bcrypt

from ..config import cfg
from ..deps import get_db
from ..models import User
from ..schemas import LoginRequest, LoginResponse

router = APIRouter(prefix="/auth", tags=["auth"])

def create_token(username: str) -> str:
    expire = datetime.now(timezone.utc) + timedelta(hours=24)
    return jwt.encode({"sub": username, "exp": expire}, cfg.jwt_secret, algorithm="HS256")

@router.post("/login", response_model=LoginResponse)
async def login(body: LoginRequest, db: AsyncSession = Depends(get_db)):
    result = await db.execute(select(User).where(User.username == body.username))
    user = result.scalar_one_or_none()
    if not user or not bcrypt.checkpw(body.password.encode(), user.password_hash.encode()):
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Invalid credentials")
    return LoginResponse(access_token=create_token(user.username))
```

- [ ] **Step 4: Write api/main.py (minimal, enough for auth tests)**

```python
import bcrypt
import os
from contextlib import asynccontextmanager
from datetime import datetime, timezone

from fastapi import FastAPI
from sqlalchemy import func, select

from .db import SessionLocal
from .models import User
from .redis_client import close_redis
from .routers import auth

async def seed_admin_user() -> None:
    async with SessionLocal() as db:
        count = (await db.execute(select(func.count()).select_from(User))).scalar()
        if count == 0:
            password = os.environ.get("ADMIN_PASSWORD", "")
            if not password:
                raise RuntimeError("ADMIN_PASSWORD env var required on first run")
            hashed = bcrypt.hashpw(password.encode(), bcrypt.gensalt()).decode()
            db.add(User(
                username=os.environ.get("ADMIN_USERNAME", "admin"),
                password_hash=hashed,
                created_at=datetime.now(timezone.utc),
            ))
            await db.commit()

@asynccontextmanager
async def lifespan(app: FastAPI):
    await seed_admin_user()
    yield
    await close_redis()

app = FastAPI(title="GO DAIKIN Fleet Monitor", lifespan=lifespan)
app.include_router(auth.router)
```

- [ ] **Step 5: Run tests — expect PASS**

```bash
pytest api/tests/test_auth.py -v
```

Expected:
```
test_login_success PASSED
test_login_wrong_password PASSED
test_login_unknown_user PASSED
```

- [ ] **Step 6: Commit**

```bash
git add api/routers/ api/tests/ api/main.py
git commit -m "feat: add auth router with JWT login and admin seeding"
```

---

### Task 5: API Accounts Router

**Files:**
- Create: `godaikin-fleet/api/routers/accounts.py`
- Create: `godaikin-fleet/api/tests/test_accounts.py`

**Interfaces:**
- Consumes: `crypto.encrypt/decrypt`, `models.Account`, `deps.get_current_user`, `client_cache.api_client_cache`
- Produces: `GET /accounts`, `POST /accounts`, `DELETE /accounts/{id}`

- [ ] **Step 1: Write failing tests**

```python
# api/tests/test_accounts.py
import pytest
from api.routers.auth import create_token

def auth_headers():
    return {"Authorization": f"Bearer {create_token('admin')}"}

@pytest.mark.asyncio
async def test_list_accounts_empty(client):
    resp = await client.get("/accounts", headers=auth_headers())
    assert resp.status_code == 200
    assert resp.json() == []

@pytest.mark.asyncio
async def test_create_account(client):
    resp = await client.post("/accounts", headers=auth_headers(), json={
        "label": "Home",
        "username": "user@example.com",
        "password": "secret123",
    })
    assert resp.status_code == 201
    data = resp.json()
    assert data["label"] == "Home"
    assert data["username"] == "user@example.com"
    assert "password" not in data
    assert "password_enc" not in data

@pytest.mark.asyncio
async def test_delete_account(client):
    create = await client.post("/accounts", headers=auth_headers(), json={
        "label": "Office",
        "username": "office@example.com",
        "password": "secret",
    })
    account_id = create.json()["id"]
    resp = await client.delete(f"/accounts/{account_id}", headers=auth_headers())
    assert resp.status_code == 204
    list_resp = await client.get("/accounts", headers=auth_headers())
    assert all(a["id"] != account_id for a in list_resp.json())

@pytest.mark.asyncio
async def test_requires_auth(client):
    resp = await client.get("/accounts")
    assert resp.status_code == 403
```

- [ ] **Step 2: Run test — expect FAIL**

```bash
pytest api/tests/test_accounts.py -v
```

Expected: 404 errors — router not wired yet.

- [ ] **Step 3: Write api/routers/accounts.py**

```python
from datetime import datetime, timezone
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
import redis.asyncio as aioredis

from ..client_cache import api_client_cache
from ..crypto import encrypt
from ..deps import get_current_user, get_db
from ..models import Account
from ..redis_client import get_redis
from ..schemas import AccountCreate, AccountResponse

router = APIRouter(prefix="/accounts", tags=["accounts"])

@router.get("", response_model=list[AccountResponse])
async def list_accounts(
    db: AsyncSession = Depends(get_db),
    _=Depends(get_current_user),
):
    result = await db.execute(select(Account).order_by(Account.created_at))
    return result.scalars().all()

@router.post("", response_model=AccountResponse, status_code=201)
async def create_account(
    body: AccountCreate,
    db: AsyncSession = Depends(get_db),
    redis: aioredis.Redis = Depends(get_redis),
    _=Depends(get_current_user),
):
    account = Account(
        label=body.label,
        username=body.username,
        password_enc=encrypt(body.password),
        created_at=datetime.now(timezone.utc),
    )
    db.add(account)
    await db.commit()
    await db.refresh(account)
    await redis.publish("accounts:reload", "1")
    return account

@router.delete("/{account_id}", status_code=204)
async def delete_account(
    account_id: int,
    db: AsyncSession = Depends(get_db),
    redis: aioredis.Redis = Depends(get_redis),
    _=Depends(get_current_user),
):
    result = await db.execute(select(Account).where(Account.id == account_id))
    account = result.scalar_one_or_none()
    if not account:
        raise HTTPException(status_code=404, detail="Account not found")
    await db.delete(account)
    await db.commit()
    api_client_cache.invalidate(account_id)
    await redis.publish("accounts:reload", "1")
```

- [ ] **Step 4: Wire router into api/main.py**

Add to `api/main.py` after existing imports:

```python
from .routers import auth, accounts  # add accounts

# In app setup, after app.include_router(auth.router):
app.include_router(accounts.router)
```

- [ ] **Step 5: Run tests — expect PASS**

```bash
pytest api/tests/test_accounts.py -v
```

Expected: 4 tests PASSED.

- [ ] **Step 6: Commit**

```bash
git add api/routers/accounts.py api/tests/test_accounts.py api/main.py
git commit -m "feat: add accounts CRUD router"
```

---

### Task 6: API Units Router

**Files:**
- Create: `godaikin-fleet/api/routers/units.py`
- Create: `godaikin-fleet/api/tests/test_units.py`

**Interfaces:**
- Consumes: `redis_client.get_redis`, `models.Unit`, `models.Account`, `schemas.UnitState/HistoryPoint/ControlRequest`, `client_cache.api_client_cache`, `crypto.decrypt`
- Produces: `GET /units`, `GET /units/{id}/history`, `POST /units/{id}/control`

- [ ] **Step 1: Write failing tests**

```python
# api/tests/test_units.py
import json
import pytest
from datetime import datetime, timezone
from api.models import Account, Unit
from api.routers.auth import create_token
from api.crypto import encrypt

def auth_headers():
    return {"Authorization": f"Bearer {create_token('admin')}"}

@pytest_asyncio.fixture
async def unit_in_db(db_session, fake_redis):
    import pytest_asyncio
    account = Account(
        label="Test",
        username="test@test.com",
        password_enc=encrypt("pass"),
        created_at=datetime.now(timezone.utc),
    )
    db_session.add(account)
    await db_session.flush()
    unit = Unit(
        account_id=account.id,
        thing_name="Daikin_AABBCCDDEEFF",
        ac_name="Living Room",
        ac_group="Home",
        last_seen=datetime.now(timezone.utc),
    )
    db_session.add(unit)
    await db_session.commit()
    state = {
        "is_on": True, "mode": 1, "fan": 2,
        "room_temp": 27, "target_temp": 24,
        "outdoor_temp": 32, "power_w": 800,
        "error_code": 0, "is_connected": True,
    }
    await fake_redis.set("unit:Daikin_AABBCCDDEEFF", json.dumps(state))
    return unit

@pytest.mark.asyncio
async def test_list_units(client, unit_in_db):
    resp = await client.get("/units", headers=auth_headers())
    assert resp.status_code == 200
    units = resp.json()
    assert len(units) == 1
    assert units[0]["ac_name"] == "Living Room"
    assert units[0]["room_temp"] == 27
    assert units[0]["is_on"] is True

@pytest.mark.asyncio
async def test_list_units_empty_when_no_redis_data(client, db_session):
    resp = await client.get("/units", headers=auth_headers())
    assert resp.status_code == 200
    assert resp.json() == []
```

- [ ] **Step 2: Run test — expect FAIL**

```bash
pytest api/tests/test_units.py -v
```

Expected: Import errors or 404 — router not written yet.

- [ ] **Step 3: Write api/routers/units.py**

```python
import json
from datetime import datetime, timedelta, timezone
from typing import Optional

from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy import select, text
from sqlalchemy.ext.asyncio import AsyncSession
import redis.asyncio as aioredis

from godaikin_client.types import (
    AircondMode, AircondPreset, AircondSwing, FanSpeed, UniqueID,
)
from ..client_cache import api_client_cache
from ..crypto import decrypt
from ..deps import get_current_user, get_db
from ..models import Account, Unit
from ..redis_client import get_redis
from ..schemas import ControlRequest, HistoryPoint, UnitState

router = APIRouter(prefix="/units", tags=["units"])

@router.get("", response_model=list[UnitState])
async def list_units(
    db: AsyncSession = Depends(get_db),
    redis: aioredis.Redis = Depends(get_redis),
    _=Depends(get_current_user),
):
    result = await db.execute(select(Unit))
    units = result.scalars().all()
    states: list[UnitState] = []
    for unit in units:
        raw = await redis.get(f"unit:{unit.thing_name}")
        if raw:
            data = json.loads(raw)
            states.append(UnitState(
                unit_id=unit.id,
                thing_name=unit.thing_name,
                ac_name=unit.ac_name,
                ac_group=unit.ac_group,
                account_id=unit.account_id,
                last_seen=unit.last_seen,
                **data,
            ))
    return states

@router.get("/{unit_id}/history", response_model=list[HistoryPoint])
async def get_history(
    unit_id: int,
    from_: Optional[datetime] = None,
    to: Optional[datetime] = None,
    db: AsyncSession = Depends(get_db),
    _=Depends(get_current_user),
):
    if not from_:
        from_ = datetime.now(timezone.utc) - timedelta(hours=24)
    if not to:
        to = datetime.now(timezone.utc)
    rows = await db.execute(
        text("""
            SELECT time, power_w, room_temp, outdoor_temp, target_temp, is_on, error_code
            FROM state_history
            WHERE unit_id = :uid AND time BETWEEN :from_ AND :to
            ORDER BY time
        """),
        {"uid": unit_id, "from_": from_, "to": to},
    )
    return [HistoryPoint(**dict(row._mapping)) for row in rows]

@router.post("/{unit_id}/control", status_code=204)
async def control_unit(
    unit_id: int,
    body: ControlRequest,
    db: AsyncSession = Depends(get_db),
    redis: aioredis.Redis = Depends(get_redis),
    _=Depends(get_current_user),
):
    row = (await db.execute(
        select(Unit, Account).join(Account).where(Unit.id == unit_id)
    )).first()
    if not row:
        raise HTTPException(status_code=404, detail="Unit not found")
    unit, account = row

    client = await api_client_cache.get(account.id, account.username, decrypt(account.password_enc))
    uid = UniqueID(unit.thing_name.lower())

    match body.action:
        case "turn_on":
            await client.turn_on(uid)
        case "turn_off":
            await client.turn_off(uid)
        case "set_mode":
            await client.set_mode(uid, AircondMode(int(body.value)))
        case "set_temperature":
            await client.set_temperature(uid, int(body.value))
        case "set_fan_mode":
            await client.set_fan_mode(uid, FanSpeed(int(body.value)))
        case "set_swing":
            await client.set_swing(uid, AircondSwing(int(body.value)))
        case "set_preset":
            await client.set_preset(uid, AircondPreset(str(body.value)))
        case "set_status_led":
            await client.set_status_led(uid, str(body.value).lower() in ("true", "1"))
        case _:
            raise HTTPException(status_code=400, detail=f"Unknown action: {body.action}")

    await redis.publish(f"refresh:{unit.thing_name}", "1")
```

- [ ] **Step 4: Wire into api/main.py**

```python
from .routers import auth, accounts, units  # add units
# add after existing include_router calls:
app.include_router(units.router)
```

- [ ] **Step 5: Run tests — expect PASS**

```bash
pytest api/tests/test_units.py -v
```

Expected: 2 tests PASSED.

- [ ] **Step 6: Commit**

```bash
git add api/routers/units.py api/tests/test_units.py api/main.py
git commit -m "feat: add units router (list, history, control)"
```

---

### Task 7: API Alerts + Settings Routers

**Files:**
- Create: `godaikin-fleet/api/routers/alerts.py`
- Create: `godaikin-fleet/api/routers/settings.py`

**Interfaces:**
- Consumes: `models.ErrorEvent`, `models.Setting`, `models.Unit`
- Produces: `GET /alerts`, `GET /settings`, `PUT /settings`

- [ ] **Step 1: Write api/routers/alerts.py**

```python
from fastapi import APIRouter, Depends
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from ..deps import get_current_user, get_db
from ..models import ErrorEvent, Unit
from ..schemas import AlertResponse

router = APIRouter(prefix="/alerts", tags=["alerts"])

@router.get("", response_model=list[AlertResponse])
async def list_alerts(
    db: AsyncSession = Depends(get_db),
    _=Depends(get_current_user),
):
    result = await db.execute(
        select(ErrorEvent)
        .where(ErrorEvent.resolved_at.is_(None))
        .order_by(ErrorEvent.detected_at.desc())
    )
    return result.scalars().all()
```

- [ ] **Step 2: Write api/routers/settings.py**

```python
from fastapi import APIRouter, Depends
from sqlalchemy import select, update
from sqlalchemy.ext.asyncio import AsyncSession

from ..deps import get_current_user, get_db
from ..models import Setting
from ..schemas import SmtpSettings, SmtpSettingsUpdate

router = APIRouter(prefix="/settings", tags=["settings"])

KEYS = ["smtp_host", "smtp_port", "smtp_user", "smtp_password", "smtp_from", "alert_email_to", "state_history_retention_days"]

@router.get("", response_model=SmtpSettings)
async def get_settings(
    db: AsyncSession = Depends(get_db),
    _=Depends(get_current_user),
):
    rows = (await db.execute(select(Setting))).scalars().all()
    kv = {r.key: r.value or "" for r in rows}
    return SmtpSettings(
        smtp_host=kv.get("smtp_host", ""),
        smtp_port=int(kv.get("smtp_port", "587")),
        smtp_user=kv.get("smtp_user", ""),
        smtp_from=kv.get("smtp_from", ""),
        alert_email_to=kv.get("alert_email_to", ""),
        state_history_retention_days=int(kv.get("state_history_retention_days", "0")),
    )

@router.put("", response_model=SmtpSettings)
async def update_settings(
    body: SmtpSettingsUpdate,
    db: AsyncSession = Depends(get_db),
    _=Depends(get_current_user),
):
    updates = {
        "smtp_host": body.smtp_host,
        "smtp_port": str(body.smtp_port),
        "smtp_user": body.smtp_user,
        "smtp_password": body.smtp_password,
        "smtp_from": body.smtp_from,
        "alert_email_to": body.alert_email_to,
        "state_history_retention_days": str(body.state_history_retention_days),
    }
    for key, value in updates.items():
        await db.execute(
            update(Setting).where(Setting.key == key).values(value=value)
        )
    await db.commit()
    return SmtpSettings(
        smtp_host=body.smtp_host,
        smtp_port=body.smtp_port,
        smtp_user=body.smtp_user,
        smtp_from=body.smtp_from,
        alert_email_to=body.alert_email_to,
        state_history_retention_days=body.state_history_retention_days,
    )
```

- [ ] **Step 3: Wire into api/main.py**

```python
from .routers import auth, accounts, units, alerts, settings

app.include_router(alerts.router)
app.include_router(settings.router)
```

- [ ] **Step 4: Quick smoke test**

```bash
pytest api/tests/ -v
```

Expected: all previous tests still PASS.

- [ ] **Step 5: Commit**

```bash
git add api/routers/alerts.py api/routers/settings.py api/main.py
git commit -m "feat: add alerts and settings routers"
```

---

### Task 8: API WebSocket

**Files:**
- Create: `godaikin-fleet/api/routers/ws.py`

**Interfaces:**
- Consumes: `redis_client.get_redis`, `config.cfg.jwt_secret`
- Produces: `WS /ws?token=<jwt>` — snapshot on connect, `{type: "update", key, data}` on state change

- [ ] **Step 1: Write api/routers/ws.py**

```python
import asyncio
import json
import os

import redis.asyncio as aioredis
from fastapi import APIRouter, WebSocket, WebSocketDisconnect
from jose import JWTError, jwt

from ..config import cfg
from ..redis_client import get_redis

router = APIRouter(tags=["ws"])

class ConnectionManager:
    def __init__(self) -> None:
        self._connections: list[WebSocket] = []

    async def connect(self, ws: WebSocket) -> None:
        await ws.accept()
        self._connections.append(ws)

    def disconnect(self, ws: WebSocket) -> None:
        self._connections.discard(ws) if hasattr(self._connections, 'discard') else None
        if ws in self._connections:
            self._connections.remove(ws)

    async def broadcast(self, message: str) -> None:
        dead: list[WebSocket] = []
        for ws in list(self._connections):
            try:
                await ws.send_text(message)
            except Exception:
                dead.append(ws)
        for ws in dead:
            if ws in self._connections:
                self._connections.remove(ws)

manager = ConnectionManager()

async def start_redis_broadcaster() -> None:
    redis = await get_redis()
    pubsub = redis.pubsub()
    # Subscribe to keyspace events for SET operations on unit:* keys
    await pubsub.psubscribe("__keyevent@0__:set")
    async for message in pubsub.listen():
        if message["type"] == "pmessage":
            key: str = message["data"]
            if key.startswith("unit:"):
                val = await redis.get(key)
                if val:
                    await manager.broadcast(json.dumps({
                        "type": "update",
                        "key": key,
                        "data": json.loads(val),
                    }))

@router.websocket("/ws")
async def websocket_endpoint(ws: WebSocket, token: str):
    try:
        jwt.decode(token, cfg.jwt_secret, algorithms=["HS256"])
    except JWTError:
        await ws.close(code=1008)
        return

    await manager.connect(ws)
    try:
        redis = await get_redis()
        # Send snapshot of all current unit states
        keys = await redis.keys("unit:*")
        if keys:
            vals = await redis.mget(*keys)
            snapshot = [json.loads(v) for v in vals if v]
            await ws.send_text(json.dumps({"type": "snapshot", "data": snapshot}))

        # Keep connection alive with ping
        while True:
            await asyncio.sleep(30)
            await ws.send_text(json.dumps({"type": "ping"}))
    except WebSocketDisconnect:
        manager.disconnect(ws)
```

- [ ] **Step 2: Wire into api/main.py (add broadcaster to lifespan)**

```python
from .routers import auth, accounts, units, alerts, settings, ws as ws_router
from .routers.ws import manager, start_redis_broadcaster

@asynccontextmanager
async def lifespan(app: FastAPI):
    await seed_admin_user()
    broadcaster_task = asyncio.create_task(start_redis_broadcaster())
    yield
    broadcaster_task.cancel()
    await close_redis()

app.include_router(ws_router.router)
```

Also add `import asyncio` at top of `api/main.py`.

- [ ] **Step 3: Verify Redis keyspace events enabled**

Redis is started with `--notify-keyspace-events KEA` in docker-compose.yml (Task 1). Verify:

```bash
docker compose up redis -d
docker compose exec redis redis-cli CONFIG GET notify-keyspace-events
```

Expected: `["notify-keyspace-events", "KEA"]` or similar showing events enabled.

- [ ] **Step 4: Commit**

```bash
git add api/routers/ws.py api/main.py
git commit -m "feat: add WebSocket endpoint with Redis keyspace broadcaster"
```

---

### Task 9: API Dockerfile + Full api/main.py

**Files:**
- Modify: `godaikin-fleet/api/main.py` (finalize all imports/routes)
- Create: `godaikin-fleet/api/Dockerfile`

**Interfaces:**
- Produces: running API container at port 8092

- [ ] **Step 1: Finalize api/main.py**

```python
# api/main.py
import asyncio
import bcrypt
import os
from contextlib import asynccontextmanager
from datetime import datetime, timezone

from fastapi import FastAPI
from sqlalchemy import func, select

from .db import SessionLocal
from .models import User
from .redis_client import close_redis
from .routers import accounts, alerts, auth, settings, units
from .routers import ws as ws_router
from .routers.ws import start_redis_broadcaster

async def seed_admin_user() -> None:
    async with SessionLocal() as db:
        count = (await db.execute(select(func.count()).select_from(User))).scalar()
        if count == 0:
            password = os.environ.get("ADMIN_PASSWORD", "")
            if not password:
                raise RuntimeError("ADMIN_PASSWORD env var required on first run")
            hashed = bcrypt.hashpw(password.encode(), bcrypt.gensalt()).decode()
            db.add(User(
                username=os.environ.get("ADMIN_USERNAME", "admin"),
                password_hash=hashed,
                created_at=datetime.now(timezone.utc),
            ))
            await db.commit()

@asynccontextmanager
async def lifespan(app: FastAPI):
    await seed_admin_user()
    broadcaster = asyncio.create_task(start_redis_broadcaster())
    yield
    broadcaster.cancel()
    await close_redis()

app = FastAPI(title="GO DAIKIN Fleet Monitor", lifespan=lifespan)

app.include_router(auth.router)
app.include_router(accounts.router)
app.include_router(units.router)
app.include_router(alerts.router)
app.include_router(settings.router)
app.include_router(ws_router.router)
```

- [ ] **Step 2: Write api/Dockerfile**

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY api/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY godaikin_client/ ./godaikin_client/
COPY api/ ./api/
CMD ["uvicorn", "api.main:app", "--host", "0.0.0.0", "--port", "8092"]
```

- [ ] **Step 3: Run full test suite**

```bash
pytest api/tests/ -v
```

Expected: all tests PASS.

- [ ] **Step 4: Commit**

```bash
git add api/main.py api/Dockerfile
git commit -m "feat: finalize API service with Dockerfile"
```

---

### Task 10: Worker — Poller + Alerter

**Files:**
- Create: `godaikin-fleet/worker/requirements.txt`
- Create: `godaikin-fleet/worker/crypto.py`
- Create: `godaikin-fleet/worker/poller.py`
- Create: `godaikin-fleet/worker/alerter.py`
- Create: `godaikin-fleet/worker/tests/__init__.py`
- Create: `godaikin-fleet/worker/tests/test_poller.py`
- Create: `godaikin-fleet/worker/tests/test_alerter.py`

**Interfaces:**
- Consumes: `godaikin_client.api.ApiClient`, `godaikin_client.types.Aircond`
- Produces:
  - `poller.poll_account(account_id, client, pg, redis, alerter)` — upserts units, writes Redis + state_history
  - `alerter.Alerter.check(unit_id, ac_name, error_code, is_connected, pg)` — inserts error_events, sends email

- [ ] **Step 1: Write worker/requirements.txt**

```
asyncpg==0.29.0
redis[asyncio]==5.0.3
aiosmtplib==3.0.1
cryptography==42.0.5
pytest==8.1.1
pytest-asyncio==0.23.6
```

- [ ] **Step 2: Write worker/crypto.py**

```python
import base64
import os
from cryptography.fernet import Fernet

def decrypt(ciphertext: str) -> str:
    raw = bytes.fromhex(os.environ["CREDENTIAL_ENCRYPTION_KEY"])
    fernet = Fernet(base64.urlsafe_b64encode(raw))
    return fernet.decrypt(ciphertext.encode()).decode()
```

- [ ] **Step 3: Write failing tests**

```python
# worker/tests/test_poller.py
import asyncio
import json
import pytest
from unittest.mock import AsyncMock, MagicMock, patch
import os
os.environ.setdefault("CREDENTIAL_ENCRYPTION_KEY", "a" * 64)
os.environ.setdefault("ALERT_EMAIL_TO", "")

@pytest.fixture
def mock_aircond():
    ac = MagicMock()
    ac.ThingName = "Daikin_ABC123"
    ac.ACName = "Bedroom"
    ac.ACGroup = "Home"
    ac.unitIndex = 1
    ss = MagicMock()
    ss.Set_OnOff = 1
    ss.Set_Mode = 1
    ss.Set_Fan = 2
    ss.Sta_IDRoomTemp = 27
    ss.Set_Temp = 24
    ss.Sta_ODAirTemp = 32
    ss.Sta_ODPwrCon = 800
    ss.Sta_ErrCode = 0
    ss.eventType = "connected"
    ac.shadowState = ss
    return ac

@pytest.mark.asyncio
async def test_poll_account_writes_to_redis(mock_aircond):
    from worker.poller import poll_account

    mock_client = AsyncMock()
    mock_client.get_airconds = AsyncMock(return_value=[mock_aircond])

    mock_pg = AsyncMock()
    mock_pg.fetchval = AsyncMock(return_value=1)
    mock_pg.execute = AsyncMock()

    mock_redis = AsyncMock()
    mock_redis.set = AsyncMock()

    mock_alerter = AsyncMock()

    await poll_account(
        account_id=1,
        client=mock_client,
        pg=mock_pg,
        redis=mock_redis,
        alerter=mock_alerter,
    )

    mock_redis.set.assert_called_once()
    call_args = mock_redis.set.call_args
    assert call_args[0][0] == "unit:Daikin_ABC123"
    data = json.loads(call_args[0][1])
    assert data["room_temp"] == 27
    assert data["is_on"] is True
    assert data["error_code"] == 0
```

```python
# worker/tests/test_alerter.py
import pytest
from unittest.mock import AsyncMock, patch
import os
os.environ.setdefault("CREDENTIAL_ENCRYPTION_KEY", "a" * 64)
os.environ.setdefault("SMTP_HOST", "")
os.environ.setdefault("SMTP_PORT", "587")
os.environ.setdefault("SMTP_USER", "")
os.environ.setdefault("SMTP_PASSWORD", "")
os.environ.setdefault("SMTP_FROM", "")
os.environ.setdefault("ALERT_EMAIL_TO", "alerts@example.com")

@pytest.mark.asyncio
async def test_new_error_inserts_event_and_sends_email():
    from worker.alerter import Alerter

    alerter = Alerter()
    mock_pg = AsyncMock()
    mock_pg.fetchrow = AsyncMock(return_value=None)  # no open event
    mock_pg.fetchval = AsyncMock(return_value=42)    # new event id

    with patch("worker.alerter.aiosmtplib.send", new_callable=AsyncMock) as mock_send:
        await alerter.check(
            unit_id=1, ac_name="Bedroom",
            error_code=11, is_connected=True, pg=mock_pg,
        )
        mock_send.assert_called_once()

@pytest.mark.asyncio
async def test_no_email_when_already_open_event():
    from worker.alerter import Alerter

    alerter = Alerter()
    mock_pg = AsyncMock()
    mock_pg.fetchrow = AsyncMock(return_value={"id": 5})  # existing open event

    with patch("worker.alerter.aiosmtplib.send", new_callable=AsyncMock) as mock_send:
        await alerter.check(
            unit_id=1, ac_name="Bedroom",
            error_code=11, is_connected=True, pg=mock_pg,
        )
        mock_send.assert_not_called()

@pytest.mark.asyncio
async def test_resolves_open_event_when_recovered():
    from worker.alerter import Alerter

    alerter = Alerter()
    mock_pg = AsyncMock()
    mock_pg.fetchrow = AsyncMock(return_value={"id": 5})

    await alerter.check(
        unit_id=1, ac_name="Bedroom",
        error_code=0, is_connected=True, pg=mock_pg,
    )

    mock_pg.execute.assert_called_once()
    call_sql = mock_pg.execute.call_args[0][0]
    assert "resolved_at" in call_sql
```

- [ ] **Step 4: Run tests — expect FAIL**

```bash
cd /Users/romheraldi/Project/go-daikin/godaikin-fleet
pip install -r worker/requirements.txt
pytest worker/tests/ -v
```

Expected: `ModuleNotFoundError` — modules not written yet.

- [ ] **Step 5: Write worker/poller.py**

```python
import json
import logging
from datetime import datetime, timezone
import asyncio

import asyncpg
import redis.asyncio as aioredis

from godaikin_client.api import ApiClient

logger = logging.getLogger(__name__)

_SEMAPHORE = asyncio.Semaphore(20)

async def poll_account(
    account_id: int,
    client: ApiClient,
    pg: asyncpg.Connection,
    redis: aioredis.Redis,
    alerter,
) -> None:
    async with _SEMAPHORE:
        try:
            airconds = await client.get_airconds()
        except Exception as exc:
            logger.error("poll failed account_id=%s: %s", account_id, exc)
            return

        now = datetime.now(timezone.utc)
        for ac in airconds:
            ss = ac.shadowState
            unit_id: int = await pg.fetchval(
                """
                INSERT INTO units (account_id, thing_name, ac_name, ac_group, unit_index, last_seen)
                VALUES ($1, $2, $3, $4, $5, $6)
                ON CONFLICT (thing_name) DO UPDATE SET
                    ac_name = EXCLUDED.ac_name,
                    ac_group = EXCLUDED.ac_group,
                    last_seen = EXCLUDED.last_seen
                RETURNING id
                """,
                account_id, ac.ThingName, ac.ACName, ac.ACGroup, ac.unitIndex, now,
            )
            is_connected = ss.eventType == "connected"
            state = {
                "is_on": ss.Set_OnOff == 1,
                "mode": ss.Set_Mode,
                "fan": ss.Set_Fan,
                "room_temp": ss.Sta_IDRoomTemp,
                "target_temp": ss.Set_Temp,
                "outdoor_temp": ss.Sta_ODAirTemp,
                "power_w": ss.Sta_ODPwrCon,
                "error_code": ss.Sta_ErrCode,
                "is_connected": is_connected,
            }
            await redis.set(f"unit:{ac.ThingName}", json.dumps(state))
            await pg.execute(
                """
                INSERT INTO state_history
                    (time, unit_id, power_w, room_temp, outdoor_temp, target_temp, mode, fan, is_on, error_code, is_connected)
                VALUES ($1,$2,$3,$4,$5,$6,$7,$8,$9,$10,$11)
                """,
                now, unit_id,
                ss.Sta_ODPwrCon, ss.Sta_IDRoomTemp, ss.Sta_ODAirTemp, ss.Set_Temp,
                ss.Set_Mode, ss.Set_Fan, ss.Set_OnOff == 1, ss.Sta_ErrCode, is_connected,
            )
            await alerter.check(unit_id, ac.ACName, ss.Sta_ErrCode, is_connected, pg)
```

- [ ] **Step 6: Write worker/alerter.py**

```python
import logging
import os
from datetime import datetime, timezone
from email.message import EmailMessage

import aiosmtplib
import asyncpg

logger = logging.getLogger(__name__)

class Alerter:
    async def check(
        self,
        unit_id: int,
        ac_name: str,
        error_code: int,
        is_connected: bool,
        pg: asyncpg.Connection,
    ) -> None:
        has_error = error_code != 0 or not is_connected
        open_event = await pg.fetchrow(
            "SELECT id FROM error_events WHERE unit_id = $1 AND resolved_at IS NULL",
            unit_id,
        )
        if has_error and not open_event:
            event_id = await pg.fetchval(
                "INSERT INTO error_events (unit_id, error_code, detected_at) VALUES ($1,$2,$3) RETURNING id",
                unit_id, error_code if error_code != 0 else None, datetime.now(timezone.utc),
            )
            await self._send_email(ac_name, error_code, is_connected)
            await pg.execute("UPDATE error_events SET email_sent = true WHERE id = $1", event_id)
        elif not has_error and open_event:
            await pg.execute(
                "UPDATE error_events SET resolved_at = $1 WHERE id = $2",
                datetime.now(timezone.utc), open_event["id"],
            )

    async def _send_email(self, ac_name: str, error_code: int, is_connected: bool) -> None:
        to = os.environ.get("ALERT_EMAIL_TO", "")
        host = os.environ.get("SMTP_HOST", "")
        if not to or not host:
            return
        msg = EmailMessage()
        msg["From"] = os.environ.get("SMTP_FROM", "")
        msg["To"] = to
        msg["Subject"] = f"[GO DAIKIN] Alert: {ac_name}"
        lines = [f"Unit: {ac_name}"]
        if not is_connected:
            lines.append("Status: OFFLINE")
        if error_code != 0:
            lines.append(f"Error code: {error_code}")
        lines.append(f"Time: {datetime.now(timezone.utc).isoformat()}Z")
        msg.set_content("\n".join(lines))
        try:
            await aiosmtplib.send(
                msg,
                hostname=host,
                port=int(os.environ.get("SMTP_PORT", "587")),
                username=os.environ.get("SMTP_USER", ""),
                password=os.environ.get("SMTP_PASSWORD", ""),
                start_tls=True,
            )
        except Exception as exc:
            logger.error("Email alert failed: %s", exc)
```

- [ ] **Step 7: Run tests — expect PASS**

```bash
pytest worker/tests/ -v
```

Expected:
```
test_poll_account_writes_to_redis PASSED
test_new_error_inserts_event_and_sends_email PASSED
test_no_email_when_already_open_event PASSED
test_resolves_open_event_when_recovered PASSED
```

- [ ] **Step 8: Commit**

```bash
git add worker/
git commit -m "feat: add worker poller and alerter"
```

---

### Task 11: Worker main.py + Dockerfile

**Files:**
- Create: `godaikin-fleet/worker/main.py`
- Create: `godaikin-fleet/worker/Dockerfile`

**Interfaces:**
- Consumes: `poller.poll_account`, `alerter.Alerter`, `crypto.decrypt`
- Produces: running worker container, 180s poll cycle, hot-reload on `accounts:reload`, on-demand refresh on `refresh:{thing_name}`

- [ ] **Step 1: Write worker/main.py**

```python
import asyncio
import json
import logging
import os
from datetime import datetime, timezone

import asyncpg
import redis.asyncio as aioredis

from godaikin_client.api import ApiClient
from godaikin_client.auth import AuthClient
from godaikin_client.types import UniqueID

from .alerter import Alerter
from .crypto import decrypt
from .poller import poll_account

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s %(message)s")
logger = logging.getLogger(__name__)

POLL_INTERVAL = 180

async def load_accounts(pg: asyncpg.Connection) -> list[dict]:
    rows = await pg.fetch("SELECT id, username, password_enc FROM accounts WHERE active = true")
    return [dict(r) for r in rows]

async def main() -> None:
    dsn = os.environ["DATABASE_URL"].replace("postgresql+asyncpg://", "postgresql://")
    pg = await asyncpg.connect(dsn)
    redis = aioredis.from_url(os.environ["REDIS_URL"], decode_responses=True)
    alerter = Alerter()
    clients: dict[int, ApiClient] = {}

    async def reload_clients() -> None:
        accounts = await load_accounts(pg)
        active_ids = set()
        for acc in accounts:
            active_ids.add(acc["id"])
            if acc["id"] not in clients:
                password = decrypt(acc["password_enc"])
                clients[acc["id"]] = ApiClient(AuthClient(acc["username"], password))
        for aid in list(clients):
            if aid not in active_ids:
                del clients[aid]
        logger.info("Accounts loaded: %d", len(clients))

    await reload_clients()

    async def handle_reload() -> None:
        pubsub = redis.pubsub()
        await pubsub.subscribe("accounts:reload")
        async for msg in pubsub.listen():
            if msg["type"] == "message":
                await reload_clients()

    async def handle_refresh() -> None:
        pubsub = redis.pubsub()
        await pubsub.psubscribe("refresh:*")
        async for msg in pubsub.listen():
            if msg["type"] == "pmessage":
                thing_name: str = msg["channel"].split(":", 1)[1]
                await asyncio.sleep(5)
                row = await pg.fetchrow(
                    """SELECT a.id FROM units u
                       JOIN accounts a ON u.account_id = a.id
                       WHERE u.thing_name = $1""",
                    thing_name,
                )
                if row and row["id"] in clients:
                    client = clients[row["id"]]
                    try:
                        airconds = await client.get_airconds()
                        for ac in airconds:
                            if ac.ThingName == thing_name:
                                ss = await client.get_shadow_state(ac)
                                state = {
                                    "is_on": ss.Set_OnOff == 1,
                                    "mode": ss.Set_Mode,
                                    "fan": ss.Set_Fan,
                                    "room_temp": ss.Sta_IDRoomTemp,
                                    "target_temp": ss.Set_Temp,
                                    "outdoor_temp": ss.Sta_ODAirTemp,
                                    "power_w": ss.Sta_ODPwrCon,
                                    "error_code": ss.Sta_ErrCode,
                                    "is_connected": ss.eventType == "connected",
                                }
                                await redis.set(f"unit:{thing_name}", json.dumps(state))
                    except Exception as exc:
                        logger.error("On-demand refresh failed %s: %s", thing_name, exc)

    asyncio.create_task(handle_reload())
    asyncio.create_task(handle_refresh())

    while True:
        start = datetime.now(timezone.utc)
        accounts = await load_accounts(pg)
        tasks = [
            poll_account(acc["id"], clients[acc["id"]], pg, redis, alerter)
            for acc in accounts
            if acc["id"] in clients
        ]
        logger.info("Poll cycle: %d accounts", len(tasks))
        await asyncio.gather(*tasks, return_exceptions=True)
        elapsed = (datetime.now(timezone.utc) - start).total_seconds()
        sleep = max(0.0, POLL_INTERVAL - elapsed)
        logger.info("Cycle done in %.1fs, sleeping %.1fs", elapsed, sleep)
        await asyncio.sleep(sleep)

if __name__ == "__main__":
    asyncio.run(main())
```

- [ ] **Step 2: Write worker/Dockerfile**

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY worker/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY godaikin_client/ ./godaikin_client/
COPY worker/ ./worker/
CMD ["python", "-m", "worker.main"]
```

- [ ] **Step 3: Commit**

```bash
git add worker/main.py worker/Dockerfile
git commit -m "feat: add worker main loop with 180s cycle and hot-reload"
```

---

### Task 12: Integration Test — docker compose up

**Goal:** All containers start, API responds, worker polls, WebSocket works.

- [ ] **Step 1: Create .env from example**

```bash
cd /Users/romheraldi/Project/go-daikin/godaikin-fleet
cp .env.example .env
```

Edit `.env`:
- Set `POSTGRES_PASSWORD`, `JWT_SECRET`, `ADMIN_PASSWORD` to real values
- Generate `CREDENTIAL_ENCRYPTION_KEY`: `python3 -c "import os,binascii; print(binascii.hexlify(os.urandom(32)).decode())"`

- [ ] **Step 2: Build and start**

```bash
docker compose build
docker compose up -d
```

- [ ] **Step 3: Check all containers healthy**

```bash
docker compose ps
```

Expected: `postgres` healthy, `redis` healthy, `migrations` exited 0, `worker` running, `api` running.

- [ ] **Step 4: Test API health**

```bash
curl -s http://localhost:8092/docs | grep "Fleet Monitor"
```

Expected: HTML containing "Fleet Monitor".

- [ ] **Step 5: Test login**

```bash
curl -s -X POST http://localhost:8092/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"<your ADMIN_PASSWORD>"}' | jq .
```

Expected:
```json
{"access_token": "<jwt>", "token_type": "bearer"}
```

- [ ] **Step 6: Test add account**

```bash
TOKEN="<jwt from step 5>"
curl -s -X POST http://localhost:8092/accounts \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"label":"My Home","username":"<go_daikin_email>","password":"<go_daikin_password>"}' | jq .
```

Expected: `{"id": 1, "label": "My Home", ...}` — no password in response.

- [ ] **Step 7: Wait 180s, check units**

```bash
sleep 185
curl -s http://localhost:8092/units \
  -H "Authorization: Bearer $TOKEN" | jq 'length'
```

Expected: number of AC units registered under the GO DAIKIN account (0–10).

- [ ] **Step 8: Check worker logs**

```bash
docker compose logs worker --tail 20
```

Expected: lines like `Poll cycle: 1 accounts`, `Cycle done in X.Xs, sleeping XXXs`.

- [ ] **Step 9: Final commit**

```bash
git add .env.example docker-compose.yml
git commit -m "chore: finalize docker compose integration"
```

---

## Self-Review

**Spec coverage:**
- ✅ Docker Compose, 5 containers — Task 1, 12
- ✅ Custom ports (8092, 6377→6379, 54322→5432, 3005) — Task 1
- ✅ godaikin_client reused verbatim — Task 1
- ✅ DB schema (accounts, units, state_history, error_events, settings, users) — Task 2
- ✅ 180s poll cycle, gethomepage only — Task 11
- ✅ 20 concurrent semaphore — Task 10
- ✅ Fernet encryption for GO DAIKIN passwords — Task 3, 5
- ✅ Single admin user, bcrypt, JWT 24h — Task 4
- ✅ Admin seeded on first startup via env vars — Task 4, 9
- ✅ Error alerts (email, dedupe, resolve) — Task 10
- ✅ On-demand 5s refresh post-control — Task 11
- ✅ Hot-reload accounts without restart — Task 11
- ✅ GET /units from Redis (fast) — Task 6
- ✅ GET /units/{id}/history from PostgreSQL — Task 6
- ✅ POST /units/{id}/control — Task 6
- ✅ GET /alerts, GET/PUT /settings — Task 7
- ✅ WebSocket with snapshot + Redis keyspace broadcast — Task 8
- ✅ state_history index on (unit_id, time DESC) — Task 2

**Frontend:** Covered in Plan 2 (godaikin-fleet-frontend).
