# API Reference

HTTP endpoints of the [Android SMS Gateway](https://github.com/capcom6/android-sms-gateway) server. All request/response bodies use **camelCase** JSON keys.

## Endpoints overview

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| `GET` | `/health` | none | Server health check |
| `POST` | `/api/3rdparty/v1/message` | Basic Auth or Bearer JWT | Send an SMS (3rd-party / ERPNext) |
| `POST` | `/api/3rdparty/v1/auth/token` | Basic Auth | Issue a scoped access token (JWT) |
| `POST` | `/api/3rdparty/v1/auth/token/refresh` | Bearer refresh token | Refresh a JWT |
| `DELETE` | `/api/3rdparty/v1/auth/token/{jti}` | Basic Auth | Revoke a JWT |
| `GET` | `/api/3rdparty/v1/webhooks` | Basic Auth / JWT | List webhook registrations |
| `POST` | `/api/3rdparty/v1/webhooks` | Basic Auth / JWT | Register a webhook |
| `DELETE` | `/api/3rdparty/v1/webhooks/{id}` | Basic Auth / JWT | Delete a webhook |
| `GET` | `/api/3rdparty/v1/inbox` | Basic Auth / JWT | List the device's stored inbox |
| `POST` | `/api/3rdparty/v1/inbox/refresh` | Basic Auth / JWT | Ask the device to rescan its inbox |
| `GET` | `/api/3rdparty/v1/messages/{id}` | Basic Auth / JWT | Get the current state of a message |
| `GET` | `/api/3rdparty/v1/logs` | Basic Auth / JWT | Recent server logs |
| `GET` / `PUT` | `/api/3rdparty/v1/settings` | Basic Auth / JWT | Read/update gateway settings |
| `GET` | `/api/3rdparty/v1/devices` | Basic Auth / JWT | List registered devices (used by **Check Device**) |
| `GET` | `/api/3rdparty/v1/devices/{id}` | Basic Auth / JWT | Single registered device |
| `POST` | `/api/mobile/v1/device` | Bearer `private_token` (private mode) or Basic Auth | Register the Android device |
| `GET` | `/api/mobile/v1/device` | Bearer device token | Get device info / status |
| `GET` | `/api/mobile/v1/message` | Bearer device token | Poll for queued messages |
| `GET` | `/api/mobile/v1/settings` | Bearer device token | Get device settings |
| `PUT` | `/api/mobile/v1/settings` | Bearer device token | Update device settings |
| `POST` | `/api/mobile/v1/message/{id}/status` | Bearer device token | Report delivery status |

SSE endpoints (server → phone push) live under `/api/mobile/v1/events` and wake the phone when a message is queued.

## Health check

```bash
curl http://SERVER_IP:3000/health
```

```json
{"status": "pass", "version": "1.45.2", ...}
```

## Send an SMS (3rd-party)

```
POST /api/3rdparty/v1/message
Authorization: Basic <base64(username:password)>
Content-Type: application/json
```

```json
{
  "phoneNumbers": ["+1234567890"],
  "textMessage": { "text": "Hello from SMS Gateway!" },
  "simNumber": 1,
  "withDeliveryReport": true
}
```

**Response:** HTTP **202 Accepted** — the message is queued:

```json
{
  "id": "01J...",
  "state": "Pending",
  "createdAt": "2026-08-01T09:00:00Z"
}
```

The credentials are the `login:password` shown by the Android app after it registers with the server.

### Request body fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Client-supplied unique id (idempotency key) |
| `phoneNumbers` | `string[]` | Recipients in E.164 format (`+CC` + number) |
| `textMessage.text` | `string` | Plain-text SMS body |
| `dataMessage.data` | `string` | Binary/SMS data payload (alternative to text) |
| `dataMessage.port` | `int` | Port for data SMS |
| `simNumber` | `int` | SIM slot (1 or 2) — optional |
| `deviceId` | `string` | Route to a specific device |
| `withDeliveryReport` | `bool` | Request a delivery report |
| `isEncrypted` | `bool` | Encrypt with the device's key |
| `ttl` | `int` | Time-to-live in seconds — **mutually exclusive with `validUntil`** |
| `validUntil` | `RFC3339` | Absolute message expiry — **mutually exclusive with `ttl`** |
| `scheduleAt` | `RFC3339` | Deferred send time (must be in the future) |
| `priority` | `int` | Higher values are sent first |

> Phone numbers are validated with libphonenumber — missing/invalid country codes are rejected.
>
> **Validation rules:** sending both `ttl` and `validUntil` throws a
> `fields conflict: ttl and validUntil` error; a `validUntil` or `scheduleAt`
> in the past is also rejected. SMS Relay computes one absolute `validUntil`
> from the configured TTL and omits `scheduleAt` once it is due.

## Device registration (mobile)

```
POST /api/mobile/v1/device
Authorization: Bearer <private_token>    (private mode)  or  Basic Auth
```

**Response:** the app receives its credentials:

```json
{ "login": "ABC123", "password": "xyz789...", "token": "<device token>", "id": "<device id>" }
```

## Device info (mobile)

```
GET /api/mobile/v1/device
Authorization: Bearer <device token>
```

Returns the registered device, e.g.:

```json
{
  "id": "<device id>",
  "name": "Main Device",
  "phone": "+1234567890",
  "model": "Pixel 6",
  "externalIp": "192.168.1.20",
  "batteryLevel": 87,
  "signalStrength": 22,
  "simInfo": { "sim1": { "operator": "Yemen Mobile", "number": "+1234567890" } }
}
```

> `batteryLevel` and `signalStrength` are reported by the server side; older client builds may not populate them. The SMS Relay app treats them as optional.

## Message DTO

Used when the phone polls or acknowledges messages. Key fields:

```json
{
  "id": "01J...",
  "textMessage": { "text": "Hello" },
  "dataMessage": { "data": "...", "port": 0 },
  "phoneNumbers": ["+1234567890"],
  "simNumber": 1,
  "withDeliveryReport": true,
  "isEncrypted": false,
  "validUntil": "2026-08-01T10:00:00Z",
  "scheduleAt": null,
  "priority": 10,
  "state": "Pending",
  "createdAt": "2026-08-01T09:00:00Z",
  "message": "raw gateway payload"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique message id (used for idempotency + delivery reports) |
| `textMessage` | `object?` | `{ text }` for text SMS |
| `dataMessage` | `object?` | `{ data, port }` for data SMS |
| `phoneNumbers` | `string[]` | Recipients |
| `simNumber` | `int?` | Preferred SIM slot |
| `withDeliveryReport` | `bool` | Whether a report is requested |
| `isEncrypted` | `bool` | Whether the payload is device-encrypted |
| `validUntil` | `time?` | Expiry |
| `scheduleAt` | `time?` | Deferred send |
| `priority` | `int` | Priority (higher first) |
| `state` | `string` | `Pending` / `Delivered` / `Failed` / `Cancelled` / ... |
| `createdAt` | `time` | Creation time |
| `message` | `string?` | Raw payload (optional) |

## JWT authentication (3rd-party)

SMS Relay can authenticate with scoped access tokens instead of Basic auth.
When **Use JWT Authentication** is enabled, it issues a token, caches it
per device, and refreshes it before expiry; a rejected token falls back to
Basic auth so a token failure never blocks sending.

```
POST /api/3rdparty/v1/auth/token
Authorization: Basic <base64(username:password)>
Content-Type: application/json
```

```json
{ "ttl": 3600, "scopes": ["messages:send", "messages:list", "webhooks:list", "webhooks:write", "inbox:list", "inbox:read", "logs:read", "settings:read"] }
```

**Response:**

```json
{
  "id": "jti-...",
  "token_type": "Bearer",
  "access_token": "eyJ...",
  "expires_at": "2026-08-01T10:00:00Z",
  "refresh_token": "rt-..."
}
```

Refresh with `POST /auth/token/refresh` (Bearer refresh token) or revoke with
`DELETE /auth/token/{jti}`. Supported scopes include `messages:send`,
`messages:list`, `messages:read`, `messages:export`, `devices:list`,
`devices:delete`, `webhooks:list`, `webhooks:write`, `settings:read`,
`settings:write`, `inbox:list`, `inbox:read`, `logs:read`.

## Device check (Check Device / hourly health)

SMS Relay's **Check Device** button and hourly `check_device_health` job probe the
device through the 3rd-party API. For each candidate URL below, it sends `GET`
with the device's Basic Auth and uses the **first `200` response**:

1. `{api_base}/devices` — 3rd-party list (e.g. `/api/3rdparty/v1/devices`)
2. `{server_url}/devices` — server root (Android local server)
3. `{api_base}/device` — 3rd-party singular path
4. `{server_url}/device` — local server singular path
5. `{server_url}/api/mobile/v1/device` — legacy app-facing path

The device is marked **Active** (`is_active = 1`) on success and **Inactive**
(`is_active = 0`) when every candidate fails. `GET {server_url}/health` (no auth)
is also queried to capture `battery:level`, `connection:status`, and `version`.

## Webhook self-registration (3rd-party)

SMS Relay registers every event automatically via the server API (used by
**Connect Device** / `register_device_webhooks`):

```
POST /api/3rdparty/v1/webhooks
Authorization: Basic <base64(username:password)>   (or Bearer JWT)
```

```json
{ "event": "sms:delivered", "url": "https://YOUR_FRAPPE_SITE/api/method/sms_relay.api.webhook_receiver.incoming_webhook", "deviceId": "device-id" }
```

(`deviceId` is included when the device has been registered; the server's
`WebHookDTO` expects the camelCase key.)

> **The URL must start with `https://`** — the server hard-rejects anything else
> with `400 url must start with https://` (there is no `allow_http` option).
> The app then POSTs each event **itself** to this URL (it fetches its webhook
> list from the server via `GET /api/mobile/v1/webhooks` and refreshes it every
> 24 h / on an FCM push), so the **phone** must be able to reach it and trust its
> certificate. On a private LAN, terminate TLS with nginx in front of Frappe and
> install your CA as a user CA on the phone — see
> [Webhook Delivery](Webhook-Delivery).

`GET /webhooks` lists existing registrations (matched by `event` + `url` so
provisioning is idempotent); `DELETE /webhooks/{id}` removes a registration.
A webhook registration response looks like:

```json
{ "id": "webhook-id", "deviceId": null, "url": "http://.../incoming_webhook", "event": "sms:delivered", "source": "api" }
```

## Inbox & message status (3rd-party)

- `GET /api/3rdparty/v1/inbox` — the device's stored inbox (messages that
  arrived while the site was offline). SMS Relay backfills these into
  **SMS Queue** (status `Received`), deduplicated by inbox message id.
  **Note:** the current server returns `501 Not Implemented` here, so webhooks
  are the only working path for incoming SMS.
- `POST /api/3rdparty/v1/inbox/refresh` — ask the device to rescan its inbox.
- `GET /api/3rdparty/v1/messages/{id}` — current `state` of a sent message
  (`Pending` / `Processed` / `Sent` / `Delivered` / `Failed` / `Cancelled` /
  `Cancelling`). SMS Relay's hourly `sync_delivery_status` job uses this as a
  fallback when a webhook report was never received.

## Delivery / inbound events

The server emits events consumed by the phone (SSE) and webhooks:

- `sms:sent` — phone sent the SMS (carries `partsCount`)
- `sms:delivered` — delivery report received
- `sms:failed` — send or delivery failed (carries `reason`)
- `sms:cancelled` — message cancelled
- `sms:received` — inbound SMS on the phone
- `sms:data-received` — inbound data SMS
- `mms:received` — MMS notification (`subject`, `size`)
- `mms:downloaded` — MMS downloaded (`body`, `attachments[]`)
- `app:started` — app booted (`simCards[]` → device heartbeat/SIM refresh)
- `system:ping` — keep-alive

The **app POSTs these events itself** to the registered webhook URL (the server
is not in the delivery path) using an envelope:

```json
{
    "id": "unique-webhook-event-id",
    "webhookId": "webhook-config-id",
    "event": "sms:received",
    "deviceId": "device-001",
    "payload": {
        "messageId": "gateway-message-id",
        "sender": "+1234567890",
        "message": "STOP",
        "simNumber": 1,
        "receivedAt": "2026-08-01T09:00:00Z"
    }
}
```

`event` / `deviceId` are on the envelope; all event fields (`sender`, `message`, `simNumber`, `reason`, `partsCount`, `simCards`, …) are nested inside `payload`. Delivery/cancel reports correlate via `payload.messageId` ↔ `SMS Log.gateway_message_id`. The SMS Relay app receives these via its webhook receiver at `sms_relay.api.webhook_receiver.incoming_webhook`.

**Webhook signatures.** The app signs every webhook by default with a random auto-generated key. To verify, set **Webhook HMAC Secret** in SMS Relay Settings to the app's signing key. If set, the receiver accepts either scheme:

1. **App scheme (recommended):** `X-Signature` = HMAC-SHA256(secret, `raw_body` + `X-Timestamp`) hex, `X-Timestamp` = unix seconds. Freshness window `now-900s .. now+60s` (keep device clocks in sync).
2. **Legacy:** `X-Webhook-Signature` = HMAC-SHA256(secret, `raw_body`) hex.

> **Multi-device:** the signing key is per-device. With multiple phones, set the same key on all of them, or leave `Webhook HMAC Secret` empty (verification skipped; idempotency still dedupes replays).

## Related

- [Private Server Setup](Private-Server-Setup)
- [Android App Setup](Android-App-Setup)
- [Testing](Test-and-Troubleshoot)
- [Webhook Delivery](Webhook-Delivery)
