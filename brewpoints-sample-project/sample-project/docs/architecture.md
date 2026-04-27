# Architecture Overview — BrewPoints

**Status:** Approved v1.2
**Owner:** Architect Agent, reviewed by Veronica Danu (BA)

---

## At a glance

BrewPoints is a **three-tier** application:

1. **Customer App** — React Native mobile app (iOS 15+ / Android 11+)
2. **Manager Dashboard** — React web app
3. **Backend API** — Node.js + Express, PostgreSQL, hosted on Azure (North Europe region)

A lightweight **POS connector** runs on each Square terminal and forwards scan/order events to the backend.

## System diagram

```
 ┌───────────────┐      ┌───────────────────┐      ┌────────────────────┐
 │ Customer App  │◄────►│                   │◄────►│    PostgreSQL      │
 │ (React Native)│ REST │   Backend API     │      │  customer          │
 │               │  WS  │   (Node.js)       │      │  points_ledger     │
 └───────────────┘      │   api.brewpoints  │      │  reward            │
                        │                   │      │  transaction       │
 ┌───────────────┐      │                   │      │  manager           │
 │Manager Dashbd │◄────►│                   │      │  location          │
 │    (React)    │ REST │                   │      └────────────────────┘
 └───────────────┘      │                   │
        ▲               │                   │
        │ Entra ID SSO  │                   │
                        └───────▲───────────┘
                                │ HMAC-signed webhooks
                        ┌───────┴───────┐
                        │ POS Connector │  (SQLite local queue)
                        │ (on Square)   │
                        └───────────────┘
```

## Why these choices (for the curious BA)

- **React Native** — one codebase, two platforms. Keeps MVP timeline achievable.
- **PostgreSQL** — reliable ledger semantics (append-only, SELECT SUM is fast with the right index).
- **Azure North Europe** — aligns with Amdaris delivery standards and keeps data inside EU borders for GDPR.
- **Square as-is** — the POS doesn't change; we just subscribe to its webhooks.
- **Entra ID SSO for managers** — no passwords to manage, ties into existing Amdaris IdP.
- **WebSocket for app balance** — so the customer sees the balance update the moment the barista scans.

## What a BA needs to know from this doc

- **Where data lives** (PostgreSQL, Azure North Europe) — relevant for GDPR stories
- **Which systems integrate** (Square POS webhooks, Entra ID SSO, push notifications) — relevant when writing integration acceptance criteria
- **Offline behaviour** (POS connector queues in SQLite, app caches last balance) — relevant for edge-case stories
- **Auth model** (customer = email OTP + bearer token; manager = Entra ID SSO) — relevant for access control stories
- **The ledger pattern** (append-only, balance is derived, never stored) — this is central to every story about points

## What a BA does *not* need to worry about here

- Specific npm packages, database migration tooling, auth library choices, or Azure resource names. Trust the dev agent on those — focus on business behaviour and user outcomes.

## Integration points (for story acceptance criteria)

| System | Direction | Mechanism | Notes |
|---|---|---|---|
| Square POS | In | HMAC-signed webhooks | `scan.completed`, `order.completed` |
| Entra ID | In | OAuth 2.0 / OIDC | Manager SSO |
| Azure Push (APNS/FCM) | Out | `NotificationService.sendSilent()` | Silent push for balance updates |
| App Insights | Out | SDK events | All FR-IDs logged for traceability |

---

> 📝 *The Architect agent produced the first draft. Veronica reviewed for business-impacting decisions (data residency, POS behaviour, offline support, GDPR posture).*
