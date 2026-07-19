# ChamaFácil — Real-Time Delivery Dispatch Platform

> **Case study** — Architecture, design decisions and technical challenges.  
> Live platform: [chamafacil.com.br](https://chamafacil.com.br)

---

## What it is

ChamaFácil is a real-time delivery dispatch platform built from scratch for a regional delivery operation in Brazil. It coordinates stores, delivery drivers (motoboys) and an operations admin through three synchronized apps over WebSocket.

---

## System Overview

```
┌──────────────────┐    HTTPS/WSS    ┌─────────────────────────────┐
│  Flutter App     │ ──────────────► │  Fastify API (TypeScript)   │
│  (Motoboy/Driver)│ ◄── FCM push ── │  Cloudflare Workers         │
└──────────────────┘                 │  PostgreSQL 16 + Redis 7    │
                                     └──────────┬──────────────────┘
┌──────────────────┐    HTTPS/WSS              │
│  React Store     │ ─────────────────────────►│
│  Panel           │ ◄── order updates ────────┘
└──────────────────┘
┌──────────────────┐    HTTPS/WSS
│  React Admin     │ ─────────────────────────►│
│  Panel           │ ◄── live driver map ───────┘
└──────────────────┘
```

### Components

| Component | Stack | Role |
|---|---|---|
| Motoboy App | Flutter + Dart | Driver app: accept jobs, GPS tracking, earnings |
| Store Panel | React 18 + Vite | Store app: create orders, track status |
| Admin Panel | React 18 + Vite | Operations: live map, driver management, billing |
| API | Fastify 4 + TypeScript | REST + WebSocket hub, business logic |
| Database | PostgreSQL 16 | Orders, users, transactions, audit log |
| Cache/Presence | Redis 7 | Driver GPS positions (TTL 10s), online presence |
| Push | Firebase Cloud Messaging | New-order alerts to drivers |
| Hosting | Cloudflare Workers + Pages | Edge deployment, zero cold-start |

---

## Key Technical Decisions

### 1. WebSocket over polling for real-time state

Driver location updates arrive at 1–2 Hz from every active driver. Polling would have amplified this into O(drivers × stores_watching) requests per second. Instead, the API maintains persistent WebSocket connections and broadcasts targeted channel events:

```
Channel: admin_map        → motoboy.location_updated, order.critical_alert
Channel: store:{store_id} → order.status_changed, order.motoboy_assigned
```

The admin map receives up to 50 location updates/second at peak with no noticeable lag.

### 2. Redis for ephemeral GPS state, PostgreSQL for durable data

Driver positions expire in 10 seconds (`motoboy:{uuid}:location`, TTL 10s) and presence flags expire in 15s (`motoboy:{uuid}:online`). This avoids polluting the relational DB with high-frequency writes while still giving the admin map sub-second freshness. Positions are flushed to `motoboy_locations` periodically for route history.

### 3. JWT split: short-lived access + httpOnly refresh

| Token | Expiry | Storage |
|---|---|---|
| access_token | 1 hour | React state / Flutter SecureStorage |
| refresh_token | 7 days | httpOnly cookie (web) / SecureStorage (mobile) |

The Flutter app stores both tokens in `flutter_secure_storage`, refreshing silently on 401. Web panels use httpOnly cookies for the refresh token to prevent XSS theft.

### 4. Financial ledger as append-only transactions table

Driver earnings are never mutated in-place. Every job completion, tip, or withdrawal creates a new row in `transactions` with a `type` column (`credit`, `debit`, `withdrawal_pending`, `withdrawal_done`). The current balance is always `SUM(amount)` over the ledger. This gives a full audit trail at zero extra cost and makes disputes easy to resolve.

### 5. Cloudflare Workers for zero-ops hosting

The API runs on Cloudflare Workers (Node.js compat mode) with `wrangler` for deploy. No servers to manage, no cold-start penalty at the edge, and global CDN for the static React panels.

---

## Data Model (simplified)

```sql
users           -- unified login for all roles (store / motoboy / admin)
stores          -- store profile, linked to users
motoboys        -- driver profile + balance view
orders          -- central order entity (status machine)
order_status_log -- immutable audit trail of every status transition
tariffs         -- single active pricing config
transactions    -- append-only financial ledger
motoboy_locations -- GPS history (flushed from Redis)
withdrawal_requests -- driver payout requests
```

---

## Rate Limits

| Endpoint | Limit |
|---|---|
| POST /auth/login | 10 req/min |
| POST /tracking/location | 30 req/min |
| Everything else | 300 req/min |

---

## Challenges & Lessons

**Offline-first on mobile** — The Flutter app must handle intermittent connectivity (rural areas). Orders accepted but not confirmed are queued locally and retried with idempotency keys to prevent double-assignment.

**WebSocket reconnection** — React panels reconnect with exponential backoff; the server re-sends the current state on reconnect so the UI converges without a page reload.

**Single active tariff invariant** — Only one `tariffs` row may have `is_active = true`. Enforced at the DB layer with a partial unique index to prevent billing inconsistencies.

---

## Author

**Diego Emanuel** — [diegoemanuel.dev](https://diegoemanuel.dev)  
Senior Flutter Engineer & Fullstack Developer  
Open to remote roles · diegoabox@gmail.com
