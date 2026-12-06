# GO DAIKIN API — Reverse Engineering Notes

Hasil intercept traffic app GO DAIKIN (iOS, v299) via mitmproxy, Juni 2026.

---

## Auth Flow

### Step 1 — Login

```
POST https://qr5sjbuvhd.execute-api.ap-southeast-1.amazonaws.com/prod/universallogin
Content-Type: application/json

{
  "requestData": {
    "username": "user@email.com",
    "password": "password"
  }
}
```

Response:
```json
{
  "AccessToken": "<jwt>",
  "IdToken": "<jwt>",
  "RefreshToken": "<jwt>",
  "ExpiresIn": 28800,
  "TokenType": "Bearer"
}
```

- `ExpiresIn`: 28800 detik (8 jam)
- **Token yang dipakai untuk API calls**: `AccessToken` (bukan IdToken)
- Authorization header: raw token tanpa prefix `Bearer`

### Token Info (dari JWT decode)

| Field | Value |
|-------|-------|
| Cognito User Pool | `ap-southeast-1_80ZU2sJIC` |
| Cognito Client ID | `6r1jalkto11ppdiom096pr0dnt` |
| `token_use` | `access` |
| `sub` | UUID user (dipakai sebagai `userID` di API calls) |

### Step 2 — Cognito Identity (dipakai app, belum diimplementasi di integrasi)

App juga memanggil Cognito Identity Pool untuk mendapat AWS credentials — kemungkinan untuk fitur tertentu. Belum diketahui apakah ini wajib untuk fungsi dasar.

| Field | Value |
|-------|-------|
| Identity Pool ID | `ap-southeast-1:4dbd7915-691f-4fed-9857-6113f5a2ef4c` |
| GetId → IdentityId | `ap-southeast-1:28ca42e1-31d0-c49d-e80d-cbe3df60fa25` |

### Step 3 — Daikin OAuth2 (dipakai app, belum diimplementasi)

```
POST https://proddit.ditdeneb.com/dsiot/oauth2/token
Content-Type: application/json

{
  "client_id": "6i2kekgiejrmag9mv0p8mmvakh",
  "client_secret": "16esabot3rkfv7v46lkpqv9fg8tt5sbq2e4p302ef67ffn1smm9v",
  "uuid": "<device-uuid>",
  "grant_type": "x_daikin_id_token",
  "id_token": "<IdToken dari universallogin>"
}
```

Belum diketahui apakah ini wajib untuk API calls utama.

---

## API Endpoints

Base URL baru: `https://jm41kogy2b.execute-api.ap-southeast-1.amazonaws.com/prod/`

> Base URL lama (sudah tidak valid): `https://c7zkf7l933.execute-api.ap-southeast-1.amazonaws.com/prod/`

Authorization header semua endpoint:
```
authorization: <AccessToken>
```

### Get Homepage (list semua AC)

```
POST /gethomepage

{
  "requestData": {
    "type": 1,
    "userID": "<sub dari JWT AccessToken>"
  }
}
```

Response:
```json
{
  "data": [ /* array of Aircond objects */ ],
  "message": "success",
  "isAlexaLinked": 0,
  "isGoogleSmartHomeLinked": 0,
  "subscriptionUpdate": null,
  "ms_message": "Berjaya",
  "id_message": "Sukses"
}
```

> Endpoint lama: `gethomepageinfowithsubscription` dengan `"value": "<email>"`

### Publish Device State (kontrol AC)

Endpoint `publishdevicestate` — **belum dikonfirmasi** apakah masih aktif di base URL baru atau sudah pindah. Perlu diverifikasi saat unit AC sudah terdaftar.

```
POST /publishdevicestate

# Read state (type 1)
{
  "requestData": {
    "type": 1,
    "username": "<email>",
    "thingName": "<ThingName>",
    "key": "<shadowState.key>"
  }
}

# Write desired state (type 3)
{
  "requestData": {
    "type": 3,
    "username": "<email>",
    "thingName": "<ThingName>",
    "key": "<shadowState.key>",
    "payload": {
      "state": {
        "desired": {
          "Set_OnOff": 1,
          ...
        }
      }
    }
  }
}
```

> **TODO**: Verifikasi apakah `username` field di `publishdevicestate` masih pakai email atau sudah ganti ke `userID` (UUID).

---

## GraphQL (ditemukan di traffic, belum diimplementasi)

App menggunakan GraphQL untuk sebagian fitur (timer, dll). Authorization header sama dengan REST.

Contoh query yang terdeteksi:
```graphql
query ListUserTimer($userId: String!) {
  listUserTimer(userId: $userId) {
    ACGroup
    ACName
    Logo
    qx
    thingName
    timers {
      DayofWeek
      Enable
      TimerId
      TimerName
      IoTSetting {
        Set_Fan
        Set_Icoolx
        Set_MoSupp
        Set_Mode
        Set_OnOff
        Set_Silent
        Set_Temp
        countDown
      }
      Time
    }
  }
}
```

GraphQL endpoint URL: **belum berhasil dicapture** — perlu intercept ulang.

---

## Todo / Belum Dikonfirmasi

- [ ] URL GraphQL endpoint
- [ ] Apakah `publishdevicestate` masih di base URL baru atau endpoint berbeda
- [ ] Apakah field `username` di `publishdevicestate` masih email atau UUID
- [ ] Apakah Daikin OAuth2 (`proddit.ditdeneb.com`) wajib untuk fungsi dasar
- [ ] Auto-discovery AC baru tanpa restart HA
- [ ] `getacgraphdata` endpoint equivalen di API baru (energy data)

---

## User Agent App

```
DaikinMalaysia/299 CFNetwork/3886.100.1 Darwin/27.0.0
```
