# Product Requirements Document — BrewPoints

**Status:** Approved v2.0
**Owner:** Product Manager (PM Agent), reviewed by Veronica Danu (BA)
**Last updated:** April 2026

---

## 1. Goal

Launch a simple, delightful loyalty program that increases repeat-visit rate at participating coffee shops by **15% within six months of launch**, without requiring staff to change how they ring up orders.

## 2. Background

BrewPoints is a mid-sized independent coffee chain with 42 locations. Today, loyalty is handled with paper punch cards — easy to lose, impossible to analyse, and costing roughly €18,000/year in printing across the chain. The business wants a digital program that is:

- Effortless for the customer (scan, earn, redeem)
- Invisible to the barista (no extra taps at the till)
- Measurable for the owner (who redeems what, where, when)

This PRD covers the MVP. Phase 2 and Phase 3 features are explicitly out of scope and live in a separate roadmap document.

## 3. Product principles

Every disagreement that comes up during delivery will be resolved against these five principles — in order.

1. **Customer effort comes first.** If a feature adds friction for the customer, we cut the feature.
2. **Never slow the barista.** Any flow that would add even one second at the till must be redesigned.
3. **Offline is the default, not the exception.** 11 of our 42 locations have unreliable Wi-Fi. The app must work anyway.
4. **One source of truth for points.** No cached balance is authoritative. The backend ledger is.
5. **We can always audit.** Every point added or removed is traceable to a person, a device, and a timestamp.

## 4. Target users

| Persona | Needs | Pain today |
|---|---|---|
| **Daily Regular** (Sara, 34) | Points accumulate without thinking. Hates logging in. | Loses punch cards monthly |
| **Weekend Visitor** (Marcus, 52) | Only remembers loyalty when reminded at the till. Needs gentle nudges. | Forgets to bring card |
| **Shop Manager** (Elena, 41) | Dashboard showing redemption trends. Won't install anything technical. | Flies blind — no data on loyalty |
| **Barista** (Andrei, 22) | Zero extra work. Just scan and move on. | Asks every customer for a card |
| **Regional Owner** (Ion, 58) | Quarterly report on loyalty impact across locations. | Relies on gut feel |

## 5. User journeys (happy path)

### 5.1 First-time enrollment
1. Sara downloads the app and opens it.
2. She enters her email, receives a 6-digit code, enters it — no password.
3. The app displays her personal QR code on the home screen.
4. Enrollment is complete in under 60 seconds.

### 5.2 Earning points (the core loop)
1. Sara orders her usual. Total is €4.50.
2. She opens the app. The QR is already visible on the home screen.
3. Andrei scans the QR with his Square terminal.
4. The POS sends the scan event to our backend.
5. Within 2 seconds, Sara sees a toast notification: *"+4 points at Chisinau Centru ☕"*
6. Her new balance (87 points) is visible when she taps the app.

### 5.3 Redeeming a reward
1. Sara's balance reaches 100 points.
2. She taps "Redeem" on the home screen and gets a one-time-use reward QR (valid for 10 minutes).
3. At the till, she orders a drink and shows the reward QR.
4. Andrei scans it. The system validates the QR is valid, unused, and not expired.
5. Andrei sees "Reward accepted — free coffee" on his terminal.
6. Sara's balance drops to 0 points.

### 5.4 Manager reviewing daily performance
1. Elena logs into the web dashboard at 9 a.m. with her Microsoft account (SSO).
2. She sees yesterday's summary: points issued, rewards redeemed, top 5 customers by points.
3. She notices a redemption spike on Tuesday and exports a CSV for deeper analysis.

## 6. Scope — MVP

### In scope

1. **Customer mobile app** (iOS + Android)
   - Registration & email OTP authentication
   - Home screen with QR code and points balance
   - Transaction history (last 50 earns/redemptions)
   - Redemption flow with one-time-use QR
   - Offline support (queue points, sync on reconnect)

2. **Rewards engine** (backend)
   - Earn 1 point per €1 spent (rounded down)
   - 100 points = 1 free drink
   - Points ledger (append-only, never updated in place)
   - Idempotent earn/redeem using transaction ID

3. **Manager dashboard** (web)
   - Daily & weekly redemption summary
   - Top-earning members per location
   - CSV export for date ranges
   - Role-based access (manager vs regional owner)

4. **POS integration** (Square terminals)
   - Webhook subscription for customer scan events
   - Webhook subscription for order completion events
   - Barista-facing confirmation message on the terminal screen

### Out of scope (deferred)

- Tiered memberships (Bronze / Silver / Gold) → Phase 2
- Birthday rewards → Phase 2
- Referral bonuses → Phase 2
- Apple Wallet / Google Wallet passes → Phase 3
- Partnership rewards (third-party brands) → Phase 3
- In-app ordering → not planned

## 7. Functional requirements

Organised by feature area. Each requirement has an ID for traceability into ADO.

### 7.1 Customer Identity & Enrollment

- **FR-1.1** — Customer can register with email; system sends a 6-digit OTP valid for 10 minutes.
- **FR-1.2** — Customer is uniquely identified by a stable `customer_id` (UUID v4) assigned at enrollment.
- **FR-1.3** — Each customer has a unique, non-guessable `qr_token` (32-char base62) printed as a QR code in the app.
- **FR-1.4** — `qr_token` is rotated every 7 days; the app fetches the next one in the background.
- **FR-1.5** — Customer can request account deletion; all PII is anonymised within 30 days (GDPR Art. 17).

### 7.2 Earning Points

- **FR-2.1** — When the POS emits a `scan.completed` event, the backend awards `floor(total_eur)` points to the associated customer.
- **FR-2.2** — Earn requests are **idempotent** using the Square transaction ID as the key. Repeat events for the same transaction must not double-award.
- **FR-2.3** — If `qr_token` is unknown or expired, the scan is ignored silently; the barista sees a neutral "thanks" message, never an error.
- **FR-2.4** — Every earn creates a ledger entry: `(customer_id, transaction_id, location_id, amount_eur, points, created_at, source='pos')`.
- **FR-2.5** — Customer receives a silent push notification within 5 seconds of the earn: *"+N points at [Location]"*.
- **FR-2.6** — App balance refreshes via WebSocket when foregrounded, or on pull-to-refresh.

### 7.3 Redemption

- **FR-3.1** — Customer can request a reward only if `current_balance >= 100`.
- **FR-3.2** — A reward QR is a one-time-use token with a 10-minute TTL. Generating a new one invalidates the previous one.
- **FR-3.3** — At POS scan, the backend validates: token exists, not expired, not previously redeemed. Validation takes < 1 second.
- **FR-3.4** — On success, the ledger is appended with a `-100` entry and the reward is marked `redeemed_at = now()`.
- **FR-3.5** — On failure, the barista's terminal shows "Reward invalid — please use another." No silent failures.
- **FR-3.6** — Redemption is rate-limited to 1 per customer per 60 seconds to prevent accidental double-scans.

### 7.4 Offline & Sync Behaviour

- **FR-4.1** — If the POS loses connectivity, the connector queues scan events locally (SQLite on the terminal) and retries every 30 seconds.
- **FR-4.2** — Queued events include a `client_timestamp`; the server applies points at the original timestamp, not the arrival time, so "next-day" earns don't happen.
- **FR-4.3** — If the customer app loses connectivity, the QR code still displays (it's local); earn confirmation arrives when connectivity returns.
- **FR-4.4** — The app surfaces a subtle "offline" indicator so users aren't surprised by delays in balance updates.

### 7.5 Manager Dashboard

- **FR-5.1** — Managers authenticate via Microsoft Entra ID SSO; no passwords stored on our side.
- **FR-5.2** — Each manager is scoped to one or more `location_ids`; they see only their locations' data.
- **FR-5.3** — The default view is "yesterday at my location(s)": points issued, rewards redeemed, unique active customers.
- **FR-5.4** — A weekly trend chart shows points issued and redemptions for the prior 7 days.
- **FR-5.5** — A "top members" panel lists the 10 highest-earning members for the selected date range at the selected location.
- **FR-5.6** — Managers can export any filtered view to CSV (max 10,000 rows per export).
- **FR-5.7** — Regional Owners (elevated role) can see all locations; all other rules apply.
- **FR-5.8** — PII in exports is pseudonymised (customer ID only, no email or name) unless the manager has GDPR-approved role.

### 7.6 POS Integration

- **FR-6.1** — A lightweight connector runs on each Square terminal, subscribing to the terminal's `scan` and `order.completed` webhooks.
- **FR-6.2** — The connector signs each outbound request with an HMAC (shared secret per terminal) so the backend can verify authenticity.
- **FR-6.3** — If the terminal is offline, events are queued locally (see FR-4.1).
- **FR-6.4** — Per-terminal health heartbeat posted every 60 seconds so the backend knows which terminals are alive.

## 8. Data model (high level)

Just enough for a BA to write stories against — not a full schema.

| Entity | Key fields |
|---|---|
| `customer` | `customer_id`, `email`, `qr_token`, `created_at`, `deleted_at` |
| `location` | `location_id`, `name`, `address`, `timezone` |
| `transaction` | `transaction_id` (from Square), `customer_id`, `location_id`, `amount_eur`, `timestamp` |
| `points_ledger` | `entry_id`, `customer_id`, `points` (signed), `reason` (`earn` / `redeem` / `adjustment`), `source`, `created_at` |
| `reward` | `reward_id`, `customer_id`, `token`, `issued_at`, `expires_at`, `redeemed_at` |
| `manager` | `manager_id`, `email`, `role` (`manager` / `owner`), `location_ids[]` |

**Balance rule:** `balance = SUM(points_ledger.points WHERE customer_id = X AND deleted_at IS NULL)`. The ledger is append-only; balance is always derived, never stored.

## 9. API surface (high level)

The mobile app and manager dashboard talk to a single REST API at `api.brewpoints.app`. All endpoints return JSON, use bearer-token auth, and follow RFC 7807 for errors.

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/v1/enrol` | Start enrollment (email) |
| `POST` | `/v1/enrol/verify` | Complete enrollment (OTP) |
| `GET` | `/v1/me/balance` | Current balance |
| `GET` | `/v1/me/history?limit=50` | Recent ledger entries |
| `POST` | `/v1/me/redeem` | Issue a reward QR |
| `POST` | `/v1/pos/events` | Webhook receiver from POS connectors |
| `GET` | `/v1/dashboard/summary` | Manager: daily summary |
| `GET` | `/v1/dashboard/export.csv` | Manager: CSV export |

Typical response codes: `200 OK`, `201 Created`, `204 No Content`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict` (idempotency), `422 Unprocessable Entity`, `429 Too Many Requests`.

## 10. State machines

### 10.1 Reward lifecycle

```
[ISSUED] --scan valid-->   [REDEEMED]
   |
   +--10 min elapsed-->    [EXPIRED]
   |
   +--user regenerates-->  [INVALIDATED]
```

Once a reward leaves `ISSUED`, it never returns. No state has an "undo."

### 10.2 POS event lifecycle

```
[QUEUED_LOCAL] --connectivity--> [SENT] --ack--> [ACKNOWLEDGED]
                                     |
                                     +--5 retries fail--> [FAILED] (alerts ops)
```

## 11. Non-functional requirements

- **Performance:** POS scan-to-confirm P95 under 2 seconds. Dashboard load P95 under 1.5 seconds.
- **Availability:** 99.5% monthly for customer app; 99.0% for manager dashboard.
- **Scalability:** Support 500 concurrent POS events/sec chain-wide (current peak is ~45).
- **Compatibility:** iOS 15+, Android 11+, last 2 versions of Chrome/Edge/Safari for dashboard.
- **Accessibility:** WCAG 2.1 AA for the dashboard. Mobile app screens meet iOS/Android built-in accessibility guidelines.
- **Localisation:** English + Romanian for MVP. Framework must support adding more languages without code changes.

## 12. GDPR & compliance

- Customer can request a data export (JSON, all ledger entries + profile) within 48 hours.
- Customer can request account deletion; all PII anonymised within 30 days.
- Data retention: 24 months active ledger, then customer_id anonymised and aggregated for analytics.
- No data leaves EU borders (hosted in Azure North Europe region).
- POS terminals store no customer PII — only `qr_token` ↔ `transaction_id` mappings, purged weekly.

## 13. Rollout plan

| Phase | Locations | Goal |
|---|---|---|
| Pilot | 3 (Chisinau Centru, Riscani, Buiucani) | Validate POS integration; iron out barista UX |
| Wave 1 | 12 (all Chisinau) | Validate manager dashboard with real traffic |
| Wave 2 | 27 (all other cities) | Full rollout |

Each phase runs for 2 weeks before expanding. Rollback plan: feature-flagged per location; managers retain paper-card fallback during pilot.

## 14. Success metrics

- **Repeat-visit rate** up 15% in 6 months (baseline: 1.8 visits/month per loyalty member).
- **Scan-through rate** reaches 40% of all transactions within 3 months.
- **Dashboard adoption:** ≥ 30 of 42 locations use the dashboard weekly.
- **Point-correction rate** stays below 2% (indicator of system trust).
- **Customer NPS** ≥ +30 at 3 months post-launch.

## 15. Open questions

- Should expired points be forfeited, converted to a discount, or donated to charity? *Awaiting business input.*
- What happens to a customer's balance if they request account deletion but have > 100 points? *Legal is reviewing.*
- Do we need a way for managers to manually adjust points (e.g., customer complains)? If yes, it introduces an `adjustment` ledger source — and an audit trail requirement.
- Should we support refunds? If a customer returns a drink, do the points they earned reverse automatically?

---

> 📝 *This PRD was drafted collaboratively with the PM agent from a business brief, expanded with the Architect agent for technical shape, then reviewed by Veronica for business accuracy. It is the single source of truth for MVP scope.*
