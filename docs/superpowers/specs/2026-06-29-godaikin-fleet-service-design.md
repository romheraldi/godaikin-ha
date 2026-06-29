# GO DAIKIN Fleet Service — Design

**Tanggal:** 2026-06-29
**Status:** Draft (menunggu review)

## 1. Ringkasan & Tujuan

Mengelola **1000 toko × 4 AC = 4000 unit AC** melalui cloud GO DAIKIN dari satu sistem terpusat, dengan kemampuan:

- **Monitor** — status terkini tiap AC (on/off, suhu target, suhu ruang, mode, fan, error, daya).
- **Kontrol** — nyalakan/matikan, set suhu/mode/fan/preset per AC dari pusat.
- **Otomasi/jadwal** — aksi terjadwal per toko/AC (mis. AC mati saat jam tutup, mode eco saat sepi).

### Kenapa bukan Home Assistant native

Integration HA saat ini (`custom_components/godaikin`) didesain untuk skala rumah: 1 akun, polling tiap 7 detik, semua state jadi entitas in-memory. Di skala 4000 AC:

- ~32.000 entitas dalam 1 proses → HA tumbang.
- Polling 7 detik × 4000 AC ≈ 57 req/detik → rate-limit / banned oleh cloud Daikin.
- 1 coordinator gagal (`UpdateFailed`) = semua akun ikut gagal (tanpa isolasi).

Maka dibangun **service terpisah** yang **memakai ulang logika API yang sudah di-reverse-engineer** (`auth.py` untuk AWS Cognito, `api.py` untuk endpoint REST), tapi dengan polling jarang, isolasi per-akun, dan penyimpanan berbasis DB (bukan entitas in-memory).

### Constraint utama

- 1 akun GO DAIKIN = maks 10 AC. Struktur dipilih: **1 akun per toko** (1000 akun, 4 AC/akun). Pemetaan akun=toko yang bersih.
- Kontrol AC **wajib lewat cloud** Daikin (tidak ada jalur lokal/Modbus di skenario ini). Maka tidak ada keuntungan menaruh compute di toko (edge) — compute **terpusat**.
- Tidak ada push real-time dari Daikin; API yang tersedia hanya **REST polling**.

## 2. Arsitektur

```
                    ┌─────────────────────────────────────┐
                    │         Fleet Service (1 VPS)        │
                    │                                      │
  GO DAIKIN Cloud   │  ┌────────────┐   ┌──────────────┐  │
  ┌──────────┐      │  │  Pollers   │   │  Scheduler   │  │
  │ 1000 akun│◄─────┼──┤ (N worker, │   │ (otomasi/    │  │
  │ 4000 AC  │─────►│  │  shard akun)│   │  jadwal)     │  │
  └──────────┘      │  └─────┬──────┘   └──────┬───────┘  │
       ▲            │        │                 │          │
       │ kontrol    │        ▼                 ▼          │
       └────────────┼──┐  ┌─────────────────────────┐    │
   (command_executor)  │  │   Postgres/TimescaleDB   │    │
                    │  │  │  (state, history, jadwal)│    │
                    │  └─►└────────────┬─────────────┘    │
                    │                  │                  │
                    │           ┌──────▼──────┐           │
                    │           │  API (HTTP) │◄──────────┼─── Grafana / Admin UI
                    │           └─────────────┘           │
                    └─────────────────────────────────────┘
```

### Komponen

Setiap komponen punya satu tujuan jelas, antarmuka terdefinisi, dan bisa dites independen.

| Komponen | Tugas | Bergantung pada |
|----------|-------|-----------------|
| `daikin_client` | Pakai ulang `auth.py` + `api.py`. Login Cognito, refresh token, get state, set state — per akun. | GO DAIKIN cloud |
| `token_store` | Cache JWT per akun, refresh sebelum expiry, semaphore per akun (cegah stampede). | DB/Redis |
| `poller` | Worker async memegang shard akun. Poll tiap interval (config) + jitter. Tulis state ke DB. | daikin_client, store |
| `scheduler` | Baca aturan jadwal dari DB, trigger aksi per toko/AC saat jatuh tempo (tiap menit). | store, command_executor |
| `command_executor` | Antrian + kirim perintah kontrol (manual & dari scheduler). Rate-limit + retry + dead-letter. | daikin_client, store |
| `store` (DB) | State terkini, history, aturan jadwal, antrian command, token. | — |
| `api` | HTTP REST untuk dashboard/admin: lihat status, override manual, kelola jadwal. | store, command_executor |
| `dashboard` | Grafana (baca DB) + panel admin tipis untuk jadwal/override. | api, store |

### Sharding

1000 akun dibagi ke `N` worker secara deterministik:

```
shard = hash(account_id) % N_worker
```

`N_worker` dari config. Tiap worker loop sendiri, memegang sub-himpunan akun. Untung:

- **Paralel** — `N` worker memakai `N` core (lewati batas GIL 1-proses).
- **Isolasi** — 1 worker crash hanya menunda akun di shard-nya.
- **Skala horizontal** — tambah akun → tambah worker / ubah `N`; worker bisa dipindah ke VPS lain bila perlu.

Untuk 4000 AC, **2–4 worker dalam 1 VPS** sudah berlebih. Sharding lintas VPS hanya bila cloud Daikin menerapkan rate-limit per-IP.

## 3. Data Flow

### A. Poll (baca status) — tiap interval

```
Worker → daikin_client.get_state(akun)
       → UPSERT device_state   (status terkini, 1 baris/AC)
       → INSERT state_history  (untuk grafik/tren/energi)
       → akumulasi energi       (watt antar-poll, mengikuti logika energy.py)
```

### B. Kontrol (manual / dari scheduler)

```
API/Scheduler → INSERT command (status: queued)
command_executor → ambil queued → daikin_client.set_state(...)
       → sukses: command=confirmed
                 + read-after-write: poll ulang AC tsb → update device_state
       → gagal:  retry (backoff); habis N kali → status=failed + dead-letter + alert
```

### C. Jadwal otomatis

```
Scheduler tick (tiap menit) → cari schedule jatuh tempo (sesuai zona waktu toko)
       → buat command (off/on/eco/set_temp) per AC/toko
       → masuk jalur B
```

## 4. Skema Database

| Tabel | Isi | Kunci |
|-------|-----|-------|
| `stores` | Toko: id, nama, lokasi, zona waktu | `store_id` |
| `accounts` | Akun Daikin: email, password (terenkripsi), shard, plan_expired, status | `account_id` |
| `devices` | AC: unique_id, thing_name, key, account_id, **store_id**, nama, kapabilitas (`Ena_*`) | `unique_id` |
| `device_state` | **Status terkini, 1 baris/AC** — on/off, mode, target_temp, room_temp, fan, swing, error_code, power_w, updated_at, last_seen, stale | `unique_id` |
| `state_history` | **TimescaleDB hypertable** — time, unique_id, on/off, target_temp, room_temp, power_w, error_code | `(time, unique_id)` |
| `schedules` | Aturan jadwal: scope (toko/AC/grup), waktu/cron, aksi, param, enabled | `schedule_id` |
| `commands` | Antrian + audit perintah: unique_id, aksi, param, status, attempts, created_at | `command_id` |
| `tokens` | JWT per akun + expires_at (atau di Redis) | `account_id` |

### Keputusan desain

- **Pisah `device_state` vs `state_history`** — `device_state` = "sekarang gimana" (dibaca dashboard, 4000 baris, cepat). `state_history` = "riwayat" (grafik/energi/tren; Timescale + kompresi). Tujuan & pola akses berbeda.
- **`commands` sebagai antrian + jejak audit** — sekaligus mencatat siapa mengubah AC mana kapan, plus mendukung retry & dead-letter.
- **`store_id` di `devices`** — inti pemetaan toko↔AC. Struktur fleksibel bila kelak 1 akun berisi jumlah AC berbeda.
- **Flag `stale` + `last_seen` di `device_state`** — poll gagal tidak menimpa state dengan kosong; ditandai basi.

### Estimasi volume

- `device_state`: 4000 baris (upsert).
- `state_history`: 4000 AC × (poll interval). Pada interval 5 menit = 4000 × 288/hari ≈ **1,15 juta baris/hari**. Dengan kompresi TimescaleDB ≈ **5–9 GB/tahun**.

## 5. Strategi Polling

Polling jarang menghemat biaya & menghindari rate-limit; kebaruan dijaga dengan teknik berikut (interval final diatur belakangan, semua di config):

- **Interval dasar** — target 2–5 menit (trade-off kebaruan vs beban). Pada 5 menit ≈ 3,3 req/detik.
- **Read-after-write (wajib)** — setelah perintah kontrol terkirim, poll ulang AC tersebut → dashboard update seketika untuk aksi sendiri.
- **Adaptive polling (opsional)** — AC nyala/baru diubah dipoll lebih cepat (30–60 dtk); AC mati/idle lebih lambat (5–10 mnt).
- **On-demand** — saat halaman toko dibuka, AC toko tersebut dipoll lebih sering selama halaman aktif.

Catatan: tidak ada push dari Daikin; semua berbasis polling. Setiap poll mengambil **state lengkap**, jadi yang dikorbankan hanya kebaruan (maks = interval), bukan kelengkapan data.

## 6. Error Handling

### Auth & token

- 1 token per akun, cache + `expires_at`; refresh sebelum expiry dengan jitter (hindari 1000 refresh serentak).
- Semaphore per akun mencegah login-stampede (mengikuti `auth.py`).
- Kredensial salah → `accounts.status=auth_error`, stop poll akun itu, alert. Tidak retry membabi buta (risiko lock akun).

### Langganan habis (`plan_expired`)

- Tiap poll cek `plan_expired_date`; lewat → tandai `subscription_expired`, hentikan kontrol, alert ops. Mencegah AC "hilang" diam-diam dari sistem.

### Rate-limit

- Token bucket global + batas konkurensi (mis. maks 50 request serentak).
- Jitter menyebar poll dalam window.
- Respons 429/5xx → backoff & pelankan rate otomatis.
- Bila sharding lintas IP/VPS → bucket per IP.

### Retry (pisahkan transient vs permanen)

| Jenis error | Aksi |
|-------------|------|
| Timeout, 5xx, 429 | Retry exponential backoff + jitter, maks N kali |
| 401 (token basi) | Refresh token sekali, ulang |
| Kredensial salah / 403 langganan habis | **Tidak** retry; tandai error + alert |
| 4xx lain | Log; tidak retry |

### Isolasi kegagalan

- **Per-akun try/except** — 1 akun error tidak menggagalkan poll akun lain (berbeda dari `UpdateFailed` HA saat ini).
- **Circuit breaker per akun** — akun gagal terus → sirkuit "terbuka", jeda poll beberapa menit sebelum mencoba lagi.

### Data basi

- Poll gagal → simpan `last_seen` + flag `stale`; jangan timpa state lama dengan kosong.
- Dashboard menampilkan "data jam X (basi)" + indikator, bukan blank atau data salah.

### Command gagal

- Retry di `command_executor` (backoff); habis N kali → `failed` + dead-letter + alert.
- Aksi kritis (mis. mati saat jam tutup) gagal → alert keras agar tidak ada AC menyala semalaman.

### Monitoring & alert

- Metrik: jumlah akun sehat/error, rasio sukses poll, latency cloud, panjang antrian command, jumlah AC stale.
- Alert: lonjakan error, banyak akun auth-error (indikasi Daikin mengubah API), command kritis gagal.

## 7. Testing

| Lapis | Cakupan | Cara |
|-------|---------|------|
| **Unit** | Parse respons `daikin_client`, refresh token, logika retry, perhitungan waktu scheduler, akumulasi energi | Mock HTTP |
| **Integration** | Poll → tulis DB; command → executor → DB; jadwal → command | Postgres ephemeral + cloud di-mock |
| **Contract** | Respons cloud sesuai ekspektasi | Rekam 1 respons asli → fixture; jebol duluan bila API berubah |
| **Load** | 4000 AC simulasi; rate-limit & konkurensi tidak meledak | Mock cloud, 1000 akun palsu |
| **Failure** | Auth-error, timeout, 429, langganan habis → isolasi & circuit breaker | Inject error di mock |

**Prinsip:** cloud Daikin **selalu di-mock** dalam tes (tidak menghit 1000 akun nyata di CI). Satu fixture respons asli menjadi acuan kontrak.

## 8. Deployment & Biaya

### Tier infra (host service yang sama; beda keandalan/ops/biaya)

| Tier | Spek | Cocok untuk | Biaya/bln (estimasi) |
|------|------|-------------|----------------------|
| **VPS hemat** (Docker all-in-one) | 4 vCPU / 8GB / 80GB | Mulai/uji; downtime singkat tidak fatal | ~Rp 250–450rb |
| **Managed DB** | App VM + managed Postgres | Tidak mau urus DB; data history kritis | ~Rp 600rb–1jt |
| **HA penuh** | 2 VM + DB replika + backup | Sistem tidak boleh mati; downtime = rugi | ~Rp 1,5–2,5jt |

Rekomendasi: **mulai VPS hemat**, naik ke HA penuh bila 1000 toko benar-benar bergantung pada otomasi.

### Biaya dominan (di luar kendali kita)

Kode mengandung `plan_expired_date` & `subscription_start_date` → GO DAIKIN memakai **langganan per device**. Pada 4000 AC, **biaya langganan cloud Daikin kemungkinan jauh melebihi biaya infra**. Perlu dikonfirmasi tarif resmi GO DAIKIN per unit. Infra di atas hanyalah fraksi kecil dari total biaya operasional.

## 9. Hal di Luar Cakupan (YAGNI)

- Jalur kontrol lokal/Modbus (skenario ini murni cloud).
- Edge compute per toko (tidak ada keuntungan karena kontrol via cloud).
- Push/real-time dari Daikin (tidak tersedia di API).
- UI Home Assistant (Opsi A tidak memakai HA; dashboard = Grafana + panel admin tipis).

## 10. Keputusan yang Tertunda

- Interval polling final (dasar, adaptive, on-demand) — diatur saat tuning.
- Pilihan tier infra final — tergantung toleransi downtime.
- Penyimpanan token: DB vs Redis.
- Tarif langganan GO DAIKIN per unit — perlu dikonfirmasi (memengaruhi keputusan skala/bisnis).
