# Epic 1 — Rewards Engine

**Epic ID:** EPIC-01
**Status:** 🟢 In progress (Story 1.1 delivered; 1.2–1.6 in the backlog)
**Parent PRD section:** §6.2 (Rewards engine), §7.2 (Earning Points), §7.3 (Redemption)
**Owner:** Veronica Danu (BA) · Assigned to Team Helios
**ADO Epic:** `HELIOS-2381` · **Area path:** `Helios\BrewPoints`

---

## Epic goal

Build the core rewards engine: the ability for a customer's purchase to reliably earn points, and for those points to be redeemed for a free drink, with no extra effort required from the barista.

## Why this matters (business value)

This is the heartbeat of the entire product. Without a trustworthy earn-and-redeem loop, nothing else (dashboards, notifications, tiers) is worth building. Every other epic depends on this one being rock-solid.

## Scope of this epic

**Included:**
- Awarding points when a QR code is scanned at checkout (backed by idempotent `/v1/pos/events` ingestion)
- Preventing duplicate awards for the same `transaction_id`
- Allowing customers to view their balance (`/v1/me/balance`)
- Allowing customers to redeem 100 points for a free drink (reward token lifecycle)
- Offline queue-and-sync behaviour for intermittent POS connectivity
- Append-only ledger pattern in `points_ledger` — balance is always derived, never stored

**Not included:**
- Tiered memberships (separate epic in Phase 2)
- Push notifications infrastructure (separate epic — reuses existing NotificationService)
- Manager dashboard visuals → **Epic 2**

## Candidate stories

The SM (Scrum Master) agent generates detailed stories from the list below. Each story is independently deliverable and testable.

| # | Story title | Size | Status |
|---|---|---|---|
| 1.1 | Earn points when QR is scanned at checkout | M | ✅ Done |
| 1.2 | View points balance in customer app | S | 🟡 In progress |
| 1.3 | Redeem 100 points for a free drink | M | ⬜ Backlog |
| 1.4 | Prevent duplicate point accrual for the same transaction | S | ⬜ Backlog |
| 1.5 | Queue point transactions offline and sync on reconnect | L | ⬜ Backlog |
| 1.6 | View redemption history in customer app | S | ⬜ Backlog |

## Acceptance criteria (epic-level)

- [ ] Customer with a valid account can earn points end-to-end without barista intervention
- [ ] Duplicate scans of the same `transaction_id` never double-award (validated via idempotency test with 3 concurrent duplicate webhooks)
- [ ] Redemption completes in under 3 seconds on a 4G connection (P95)
- [ ] Offline purchases sync correctly once the app reconnects, preserving the original `client_timestamp`
- [ ] All point movements are logged in `points_ledger` and exportable via the GDPR data-export endpoint

## Technical anchors

- **Ingestion endpoint:** `POST /v1/pos/events` with HMAC-signed payload per FR-6.2
- **Idempotency key:** Square `transaction_id` — stored in the ledger, unique index prevents duplicates
- **Balance computation:** `SUM(points)` over `points_ledger` for `customer_id`, filtered by `deleted_at IS NULL`
- **Reward token:** 32-char base62 string, 10-minute TTL, single-use (see §10.1 state machine)

## Dependencies

- Architecture decisions for offline sync locked before Story 1.5 (resolved — see `docs/architecture.md` §POS Connector)
- Legal confirmation on the 100-points = 1-drink ratio (confirmed in PRD §6)
- Square webhook subscription configured on all pilot-phase terminals (ops task — tracked separately)

## Risks

- Square POS event delivery can be flaky at locations with weak Wi-Fi (mitigation: offline queue per FR-4.1)
- Customers may attempt to share QR codes between accounts (mitigation: rate-limiting + QR rotation per FR-1.4; also covered in the fraud-prevention epic)

---

> 📝 *This epic was sharded from `prd.md` §6.2 and §7.2–7.3 by the PO agent. Stories are drafted by the SM agent one at a time, on demand. Story 1.1 is the reference example — see `docs/stories/story-1-1-earn-points.md`.*
