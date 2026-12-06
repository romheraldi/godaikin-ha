# GO DAIKIN Fleet Monitor — Design Spec

**Date:** 2026-06-30  
**Status:** Approved

---

## Overview

Standalone web app untuk monitor dan control multi-akun GO DAIKIN AC units tanpa Home Assistant. Internal fleet tool — semua akun milik operator. Deploy via Docker Compose di mesin sendiri.

---

## Constraints & Decisions

| Concern | Decision |
|---|---|
| Deployment | Docker Compose (local machine) |
| Scale | Up to 5,000 GO DAIKIN accounts × 10 units = 50,000 units max |
| Poll interval | 180 seconds (background), on-demand 5s post-control-command |
| Polling strategy | `gethomepage` only — already includes full `shadowState`. `get_shadow_state` only called on-demand after control command |
| Ownership | Internal only — all accounts owned by operator |
| Dashboard auth | Single admin user (username + bcrypt password), JWT session |
| Alerts | Email (SMTP) on error (`Sta_ErrCode != 0`) or offline (`eventType != connected`) |
| Data retention | Indefinite (configurable via env, no default expiry) |
| Account management | Add/remove via dashboard UI form |
| Existing code | `api.py`, `auth.py`, `types.py` reused verbatim as shared package |

---

## Ports

| Service | Host Port | Container Port |
|---|---|---|
| Frontend (nginx) | 3005 | 80 |
| API (FastAPI) | 8092 | 8092 |
| Redis | 6377 | 6379 |
| PostgreSQL | 54322 | 5432 |

Inter-container communication uses container ports. Host ports are for external access (browser, psql client, redis-cli).

---

## Architecture

```
Browser
  React SPA (fleet grid · unit detail · settings)
        │ REST + WebSocket
        ▼
  api service (FastAPI :8092)
  JWT auth · REST endpoints · WebSocket broadcast
        │ read                    │ read/write
        ▼                        ▼
  redis:6377               postgres:54322
  current state cache      accounts · users · history · errors
        ▲                        ▲
        │ write                  │ write
  worker service (Python asyncio)
  20 concurrent workers · 180s cycle
  reuses api.py · auth.py · types.py
        │
  GO DAIKIN Cloud API (AWS API Gateway)
```

### Docker Compose Services

```
worker      — polling worker, asyncio, no HTTP port exposed
api         — FastAPI, port 8092
frontend    — nginx serving React build, port 3005
redis       — Redis, port 6377
postgres    — PostgreSQL, port 54322
```

Shared package `godaikin_client/` (extracted from existing HA integration):
- `api.py`, `auth.py`, `types.py` — zero modifications
- Mounted into both `worker` and `api` containers

---

## Data Model

### `accounts`
```sql
id          SERIAL PRIMARY KEY,
label       TEXT NOT NULL,
username    TEXT NOT NULL UNIQUE,
password_enc TEXT NOT NULL,        -- AES-256 encrypted, key from env
active      BOOLEAN DEFAULT true,
created_at  TIMESTAMPTZ DEFAULT NOW()
```

### `units`
```sql
id          SERIAL PRIMARY KEY,
account_id  INT REFERENCES accounts(id),
thing_name  TEXT NOT NULL UNIQUE,  -- ThingName from API
ac_name     TEXT NOT NULL,
ac_group    TEXT,
unit_index  INT,
last_seen   TIMESTAMPTZ
```

### `state_history`
```sql
time        TIMESTAMPTZ NOT NULL,  -- partition key
unit_id     INT REFERENCES units(id),
power_w     INT,
room_temp   INT,
outdoor_temp INT,
target_temp INT,
mode        SMALLINT,
fan         SMALLINT,
is_on       BOOLEAN,
error_code  INT,
is_connected BOOLEAN
```
Partitioned by `time` (monthly). Stores only actionable fields, not all 60+ shadow state fields.

### `users`
```sql
id            SERIAL PRIMARY KEY,
username      TEXT NOT NULL UNIQUE,
password_hash TEXT NOT NULL,       -- bcrypt
created_at    TIMESTAMPTZ DEFAULT NOW()
```

### `error_events`
```sql
id           SERIAL PRIMARY KEY,
unit_id      INT REFERENCES units(id),
error_code   INT,
detected_at  TIMESTAMPTZ DEFAULT NOW(),
resolved_at  TIMESTAMPTZ,
email_sent   BOOLEAN DEFAULT false
```

---

## Worker

### Startup
1. Load all `active` accounts from PostgreSQL
2. Initialize `AuthClient` per account (lazy JWT fetch)
3. Start 180s poll loop

### Poll Cycle
```
Every 180s:
  dispatch all accounts to asyncio semaphore pool (max 20 concurrent)
  per account:
    → api.get_airconds()          # gethomepage — returns shadowState included
    → upsert units in postgres
    → write current state to Redis (key: unit:{thing_name})
    → insert row to state_history
    → check error conditions → error_events + email alert
```

### Error Alert Logic
- Trigger: `Sta_ErrCode != 0` OR `eventType != "connected"`
- Dedupe: skip email if `error_events` row exists with `resolved_at IS NULL` for same unit
- Resolve: when unit recovers, set `resolved_at = NOW()` on open event
- Email: SMTP via env config (host, port, user, password, from, to)

### On-demand Refresh
- API publishes to Redis channel `refresh:{thing_name}` after control command
- Worker subscribes, triggers `get_shadow_state` for that unit after 5s delay
- Updates Redis + state_history

### Account Hot-reload
- API publishes to Redis channel `accounts:reload` when account added/removed
- Worker re-queries accounts table without restart

---

## API Service

### Auth
- `POST /auth/login` — returns JWT (HS256, secret from env, 24h expiry)
- All other endpoints require `Authorization: Bearer <token>`

### Endpoints

```
GET  /accounts              list accounts (no password returned)
POST /accounts              add GO DAIKIN account
DELETE /accounts/{id}       remove account

GET  /units                 all units + current state from Redis
GET  /units/{id}/history    time-series from state_history
                            ?from=&to=&interval=1h (default last 24h)
POST /units/{id}/control    forward control command to GO DAIKIN API
                            body: {action, value}

GET  /alerts                active error_events (resolved_at IS NULL)

GET  /settings              SMTP config (passwords masked)
PUT  /settings              update SMTP config

WS   /ws                    WebSocket — push state updates
```

### WebSocket
- On connect: send full current state (all units from Redis)
- On Redis keyspace event (unit state update): broadcast delta to all clients
- Heartbeat ping every 30s

### Control Actions
Forwarded to existing `api.py` methods:
```
turn_on, turn_off, set_mode, set_temperature,
set_fan_mode, set_swing, set_preset, set_status_led
```

---

## Frontend (React)

### Views

**Fleet Grid** (`/`)
- Card per unit: name · group · ON/OFF badge · mode · room temp → target temp · power W
- Error badge (red) if `error_code != 0` or offline
- Filter bar: by account · group · status (on/off/error/offline)
- Real-time update via WebSocket

**Unit Detail** (`/units/:id`)
- Full sensor panel: room temp, outdoor temp, coil temps, humidity, power W, RPM, error code
- Controls: on/off toggle · mode selector · temp slider · fan speed · swing · preset
- Chart: room temp + power W (last 24h, calls `/units/{id}/history`)

**Settings** (`/settings`)
- Add/remove GO DAIKIN accounts (form: label + username + password)
- Change admin password
- SMTP config for email alerts (host, port, user, password, from, to, test button)

### State Management
- Tanstack Query for REST data
- WebSocket context for real-time fleet state
- On control command: optimistic update → REST call → wait for WS confirmation

---

## Environment Variables

```env
# Ports
API_PORT=8092
REDIS_PORT=6377
POSTGRES_PORT=54322
FRONTEND_PORT=3005

# Database
POSTGRES_DB=godaikin_fleet
POSTGRES_USER=godaikin
POSTGRES_PASSWORD=<secret>
DATABASE_URL=postgresql://godaikin:<secret>@postgres:5432/godaikin_fleet   # internal container port

# Redis
REDIS_URL=redis://redis:6379   # internal container port

# Admin user (seeded on first startup if users table empty)
ADMIN_USERNAME=admin
ADMIN_PASSWORD=<secret>

# Auth
JWT_SECRET=<secret>
CREDENTIAL_ENCRYPTION_KEY=<32-byte-hex>

# Email alerts
SMTP_HOST=
SMTP_PORT=587
SMTP_USER=
SMTP_PASSWORD=
SMTP_FROM=
ALERT_EMAIL_TO=

# Data retention (days, 0 = forever)
STATE_HISTORY_RETENTION_DAYS=0
```

---

## Project Structure

```
godaikin-fleet/
├── docker-compose.yml
├── .env.example
├── godaikin_client/          # shared — copied from HA integration
│   ├── api.py
│   ├── auth.py
│   └── types.py
├── worker/
│   ├── Dockerfile
│   ├── main.py               # poll loop + error detection
│   └── requirements.txt
├── api/
│   ├── Dockerfile
│   ├── main.py               # FastAPI app
│   ├── routers/
│   │   ├── auth.py
│   │   ├── accounts.py
│   │   ├── units.py
│   │   └── settings.py
│   ├── db.py                 # SQLAlchemy async
│   ├── models.py             # SQLAlchemy models
│   ├── redis_client.py
│   └── requirements.txt
└── frontend/
    ├── Dockerfile
    ├── nginx.conf
    ├── src/
    │   ├── App.tsx
    │   ├── views/
    │   │   ├── FleetGrid.tsx
    │   │   ├── UnitDetail.tsx
    │   │   └── Settings.tsx
    │   ├── components/
    │   │   ├── UnitCard.tsx
    │   │   ├── SensorPanel.tsx
    │   │   ├── ControlPanel.tsx
    │   │   └── TempChart.tsx
    │   └── hooks/
    │       ├── useFleetSocket.ts
    │       └── useUnitHistory.ts
    └── package.json
```

---

## Out of Scope (this iteration)

- Multi-user dashboard (more than one admin)
- Mold-proof automation (defer — port from HA integration later)
- Energy chart (defer — `getacgraphdata` API unreliable per existing code notes)
- Mobile app
- HTTPS / TLS termination (assume reverse proxy handles it)
