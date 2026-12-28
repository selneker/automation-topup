# 08 — DEMO / PRODUCTION Architecture and Rust SMS Bridge

**Document status:** Reviewed architecture proposal. The architecture review is ready for documentation baseline closure; implementation, external integration, real-money testing and production release remain separately gated.

**Scope:** One Messenger Top-up application, two isolated runtime environments, one independent reusable Rust SMS Bridge, and an ordered delivery path: Messenger DEMO first, Bridge second, official PRODUCTION release only after Bridge integration and reliability validation.

## 1. Architectural Direction

The system is one production-capable application from the beginning. DEMO is not a throwaway mock and does not use a separate business implementation.

- One Python/FastAPI codebase and shared domain/application use cases.
- Two immutable runtime compositions: DEMO and PRODUCTION.
- Environment-specific adapters are selected at startup.
- Separate databases, credentials, Page bindings, secrets, backups, outbox workers and operator access.
- DEMO exercises real domain state transitions using synthetic catalogue, payment and supplier adapters.
- The official production release is blocked until the independent Rust SMS Bridge is complete, integrated and reliability-tested.

The reviewed design does not authorize code changes. Each implementation phase still requires a separate explicit authorization.

## 2. Environment Configuration and Isolation

### 2.1 Required mode

APP_MODE is required and has no default:

```env
APP_MODE=demo
```

The official production deployment uses:

```env
APP_MODE=production
```

The mode is read once at process startup and is immutable for the process lifetime. There is no runtime/admin switch, automatic fallback to DEMO, or selection of an adapter based on whichever credentials happen to exist.

### 2.2 Live-operation controls

| Setting | Default and rule |
|---|---|
| LIVE_PAYMENT_INGESTION_ENABLED | false; must be false in DEMO. |
| LIVE_SUPPLIER_ORDERS_ENABLED | false; must be false in DEMO. |
| Database URL/role | Separate environment-specific database and credentials; immutable guard must match APP_MODE. |
| Meta credentials | DEMO test Page/app credentials or production client Page credentials; never shared. |
| Shop2Topup credentials | Required only for production adapter composition; DEMO supplier adapter has no real supplier credentials/network client. |
| Bridge ingress | Production-only authenticated ingress with enrolled device/key records; DEMO uses an internal synthetic source, not a public synthetic endpoint. |

In DEMO, enabling either live financial flag is a startup error. In PRODUCTION, each flag is checked at startup and immediately before its respective side effect. A disabled policy blocks new operations before any external request.

A new production deployment is not an in-place promotion of the DEMO process/database. Production startup requires production resources, credentials, guard/provider bindings, Bridge configuration/enrollment, and an approved release gate. Partial production operation with one or both financial flags disabled is permitted only after release approval and explicit owner authorization (OD-21).

### 2.3 Fail-closed startup

- Missing/invalid APP_MODE, missing required credential groups, environment-guard mismatch or Page/provider-binding mismatch → startup refused.
- PRODUCTION never selects fake/simulated adapters and never falls back to DEMO.
- DEMO never initializes real supplier-order or live-payment adapters.
- Secret values never enter repository files, documentation, ordinary logs or database guard metadata.
- Mode/live-flag changes require controlled stop/drain, environment deployment and restart.

## 3. Shared Domain Logic and Adapter Matrix

| Concern | Shared domain/application logic | DEMO | PRODUCTION |
|---|---|---|---|
| Messenger | Deterministic routing, logical send intents and outbox | Dedicated Meta test Page + authorized-tester allowlist; automated tests use fake adapter | Client production Page and credentials after release gate |
| Catalogue | PostgreSQL sync/cache, margin, overrides and stale-terms checks | Synthetic catalogue adapter through the same sync/cache/pricing services; marked simulated | Real Shop2Topup catalogue adapter after verification |
| Supplier orders | Same submission identity, outbox and F-01/F-09/F-10 send/retry boundaries | Deterministic simulated success/failure/delay; zero supplier network calls | Real Shop2Topup adapter only after confirmed payment and LIVE_SUPPLIER_ORDERS_ENABLED=true |
| Payment evidence | Same raw-first ingestion, parser, candidates and evaluation | Internal synthetic normalized event source, explicitly marked synthetic | Authenticated HTTPS Rust SMS Bridge |
| Review/confirmation | Same HUMAN_ONLY rules | Human review of synthetic candidates in DEMO DB | Human review of real evidence in production DB |
| Notifications | Same send intents and unresolved-outcome guards | Dedicated Page/tester allowlist; fake adapter for automated tests | Production Page after release approval |
| Jobs/outbox | Same PostgreSQL outbox semantics | DEMO database/workers only | Production database/workers only |

Automated tests use fake adapters with zero external network calls. Authorized DEMO smoke tests use the dedicated test Page and tester allowlist on both inbound and outbound traffic. No ordinary customer may be processed or contacted in DEMO. DEMO catalogue/payment/supplier data is synthetic even when Messenger transport is a real test Page.

## 4. Independent Rust SMS Bridge

### 4.1 Responsibility boundary

The Bridge is a separate reusable project. It collects Android Inbox SMS, persists observations, authenticates and delivers normalized events, and reports device health. It contains no Messenger conversation, Mobile Money payment-confirmation or Shop2Topup business rules.

Messenger Top-up consumes the normalized event contract. It must not depend directly on Termux commands, Android APIs or a particular SMS collector implementation.

### 4.2 Proposed Android agent

- Rust daemon inside Termux.
- Termux:API fixed-argument SMS Inbox polling.
- Termux:Boot for boot-time scheduling after initial setup.
- One-writer local durable observation ledger/outbox (proposed SQLite).
- Strict HTTPS client, per-device HMAC, fresh nonce/timestamp/signature per request.
- Heartbeat and operator-visible poll/ACK/backlog/permission/storage health.

A powered, continuously connected phone improves availability but does not guarantee process survival, polling, provider retention, immediate detection or zero data loss.

### 4.3 Local observation identity

Primary matching key is the current (device_id, provider_row_id) mapping where the provider row ID exists. It is not a globally permanent identity.

- Same provider ID + same row fingerprint → same current observation and event ID.
- Same provider ID + changed fingerprint → preserve previous observation and create a new observation/event ID.
- Different provider IDs with identical content → preserve both; content fingerprint is only a possible-duplicate warning.
- Missing/duplicate provider IDs → unidentifiable/anomalous, operator-visible work; no content-only deduplication.
- Event ID is generated once in the local transaction that commits observation, exact payload bytes/digest and outbox row. No HTTP transmission occurs before commit.
- Retries/manual replay preserve event ID and exact payload bytes.
- Deletion after local commit does not remove the outbox event. Deletion before first polling is unrecoverable.
- Provider-ID reuse with an identical fingerprint cannot always be distinguished from the same row by this API.

### 4.4 Storage exhaustion

If the durable local store is full:

- Expose storage_exhausted, alert the operator and stop claiming successful collection.
- Do not advance any checkpoint/cursor/last-success marker past an SMS not durably persisted.
- Never delete, truncate or mutate pending/quarantined events to free space.
- After capacity restoration, resume overlapping scans from the last safe checkpoint.
- A message deleted/overwritten by Android while storage is exhausted may be permanently lost.

Retry uses exponential backoff with jitter and a maximum delay cap, not a finite retry count, for temporary errors. Acknowledged-message retention and deletion follow OD-22 only.

## 5. Normalized Bridge HTTP Contract

Proposed endpoints:

- POST /integration/sms/v1/events
- POST /integration/sms/v1/heartbeat

The event includes schema_version, immutable event_id, device_id, Bridge observation time, Bridge version, exact raw sender/body, optional opaque provider-row ID/raw provider timestamp/timezone and nullable SIM metadata. The backend records its own receipt time, environment, authenticated device provenance and raw-body digest.

Provider row ID/SIM/timezone fields are optional. Missing data is stored as unknown; no SIM slot, operator or transaction UTC time is inferred.

### 5.1 HMAC-SHA256

TLS certificate and hostname verification are mandatory and never disabled. V1 accepts POST with no query string and JSON body without request compression.

Required headers:

- X-Bridge-Device
- X-Bridge-Key-Id
- X-Bridge-Timestamp — unsigned UTC Unix epoch seconds
- X-Bridge-Nonce — at least 128 random bits, base64url without padding
- X-Bridge-Signature — v1=<lowercase-hex-hmac-sha256>

Canonical UTF-8 string (no trailing newline):

```text
v1
POST
/integration/sms/v1/events
<device_id>
<key_id>
<timestamp>
<nonce>
<sha256_hex_of_exact_body_bytes>
```

The digest is over exact transmitted body bytes before JSON parsing. HMAC is constant-time verified. The server validates active device/key status and timestamp skew (proposed ±300 seconds), then atomically reserves nonce under unique key (environment, device_id, key_id, nonce). A duplicate nonce returns 401 auth_nonce_replayed.

Nonce/security-audit writes are allowed even when live ingestion is disabled. They must not include SMS body, sender, secret, authorization header or full signature in ordinary logs. HMAC proves possession of enrolled device key, not SMS authenticity/payment truth. Device key storage in Termux remains an owner security decision.

### 5.2 Event-processing and idempotency order

1. Enforce TLS, body-size limit, required headers, active device/key, timestamp, exact raw-body digest and HMAC.
2. Atomically reserve fresh nonce.
3. Minimally parse UTF-8 JSON top-level object and extract exactly one valid top-level event_id; ambiguous/duplicate/missing ID → 400 invalid_envelope. Malformed JSON → 400 invalid_json.
4. Use authenticated X-Bridge-Device as authoritative device identity.
5. Look up (environment, authenticated_device_id, event_id).
6. Existing event + same raw-body digest → 200 replayed, even when ingestion is disabled.
7. Existing event + different digest → 409 event_id_conflict, regardless of changed body device ID or other schema defects.
8. For a new event only, perform full schema validation. Reject duplicate JSON object keys at any level and require a supplied body device ID to match authenticated header.
9. New valid event + live ingestion disabled → 503 live_ingestion_disabled; security-state writes may exist but no SMS business-ingestion or financial-domain row is created.
10. New valid event + live ingestion enabled → commit raw event and durable receipt before 201 accepted.

Concurrent insert races are resolved by a unique constraint and reread/digest comparison. Identical digest returns replay; different digest returns conflict. Never blindly suppress a uniqueness violation.

### 5.3 Response and retry semantics

| Response | Bridge action |
|---|---|
| 201 accepted | Mark acknowledged after durable server receipt. |
| 200 replayed | Mark acknowledged using original receipt. |
| 400/422 permanent payload/envelope/schema error | Quarantine original event and require operator action. |
| 401 auth failure/replayed nonce | Stop/quarantine or create fresh auth attempt only where clock correction is safe; never reuse nonce. |
| 403 revoked device/key | Stop sending; retain all events; require re-enrollment/rotation. |
| 409 event_id_conflict | Quarantine and alert; never overwrite original. |
| 413 too large | Quarantine original without truncation. |
| 429/temporary 5xx/timeout/network error | Retry with capped exponential backoff + jitter and same event ID/payload, fresh auth headers. |
| 503 live_ingestion_disabled | Keep event durably blocked; retry after controlled reactivation; no finite attempt cutoff or payload change. |

An already accepted identical replay returns its original receipt even while disabled. Re-enabling ingestion never auto-confirms payment or creates a supplier order.

## 6. Data, Concurrency and Worker Handover

### 6.1 Database impact

No fixed physical table count is introduced. F-11 remains authoritative for logical-to-physical placement. Proposed responsibilities include:

- immutable environment guard and environment-scoped provenance;
- Bridge device enrollment/key status;
- nonce reservations and redacted security audit;
- raw SMS ingestion event uniqueness/digest/provenance;
- heartbeat/health history;
- existing PostgreSQL outbox and immutable supplier/send-attempt records;
- durable runtime generation/draining state and side-effect authorization/in-flight records.

The Bridge local ledger is distinct from Messenger PostgreSQL. Each environment has separate database, roles, backups, credentials and workers.

### 6.2 Atomic side-effect authorization

Before an external supplier/Meta request, one database transaction must lock/conditionally update the durable runtime-generation record, check worker generation/environment/job lease, create durable dispatch/send-attempt authorization and in-flight state, and commit. Only after commit may the external adapter send.

### 6.3 Deployment handover

1. Coordinator acquires the generation barrier, marks the environment DRAINING and blocks new job claims and side-effect authorizations.
2. Old handlers drain; active authorized/in-flight attempts are tracked.
3. Supplier/Meta outcomes are terminal, reconciled or explicitly marked ambiguous under existing F-01/F-09/F-10 rules.
4. AMBIGUOUS is a business/accounting state only. It does not prove an old process stopped or cannot resume before HTTP.
5. Separately prove every old worker has terminated or completed a safe drain that makes new side effects impossible.
6. If proof is unavailable, remain DRAINING/BLOCKED; do not advance generation or start new workers.
7. After barrier clearance, advance generation durably and start the new worker set.

Lease expiry and database generation fencing alone do not cancel an HTTP request already sent and are not proof of process termination. An unresolved ambiguous supplier attempt remains non-retriable until reconciliation authorizes a new operation.

## 7. Acceptance Gates

### DEMO safety

- Full DEMO purchase → synthetic SMS → candidate → human confirmation → simulated supplier flow uses shared business logic and makes zero real Shop2Topup calls.
- DEMO startup refuses live financial flags, production DB guard, production credentials or mismatched Page bindings.
- Synthetic events cannot enter production and live Bridge events cannot be treated as DEMO synthetic events.
- Test Page inbound and outbound interactions are restricted to authorized testers.
- Every simulated event/result is visibly and immutably marked.

### PRODUCTION readiness

- Production credentials/resources, database guard, Bridge configuration/enrollment and provider bindings pass startup checks.
- No production traffic before explicit release approval.
- Live payment ingestion and supplier dispatch require independent flags and are checked before side effects.
- Bridge authentication/replay, heartbeat/stale-device, persistence/restart, storage exhaustion, idempotency and target-device tests pass.
- Human payment confirmation remains mandatory; ambiguous or missing evidence never confirms a payment.
- Supplier submission remains blocked before confirmed payment; delivery requires authoritative evidence.
- Worker handover cannot advance while an old worker may initiate an external side effect.
- Backup/restore, retention, privacy, secrets, monitoring and manual recovery are approved.

## 8. Delivery Roadmap

| Phase | Deliverable |
|---|---|
| 0 | Documentation baseline and owner-decision register. |
| 1 | Resolve affected owner decisions and verify external contracts/capabilities. |
| 2 | Implement shared production-capable Messenger foundations and immutable DEMO/PRODUCTION composition. |
| 3 | Complete Messenger Top-up DEMO with real domain logic and synthetic financial/supplier adapters; authorized test Page only. |
| 4 | Build independent Rust SMS Bridge and validate it on target Android device. |
| 5 | Integrate normalized Bridge contract with Messenger Top-up. |
| 6 | Execute end-to-end, failure, restart, retry, ambiguity, concurrency and worker-handover tests. |
| 7 | Complete security, privacy, retention, provider and operational readiness review. |
| 8 | Official production launch after explicit owner release approval. |

The application is developed as a real product in DEMO mode first. Rust SMS Bridge is developed as a separate reusable project after the Messenger DEMO milestone. The Bridge is mandatory before official PRODUCTION release. No date is a production guarantee.

## 9. Owner Decisions and External Blockers

OD-01–OD-16 remain as recorded in 06-decisions-and-roadmap.md. Additional unresolved decisions:

- OD-17: DEMO Page/app, authorized testers, synthetic-event permissions, reset and retention.
- OD-18: Bridge device enrollment/revocation, HMAC key storage/provisioning/rotation, heartbeat alerting and recovery roles.
- OD-19: Who may enable live flags, partial production operation and queued-work reactivation policy.
- OD-20: Synthetic catalogue/supplier outcomes and simulated authoritative delivery evidence.
- OD-21: Exact permitted production Page/catalogue/conversation effects while financial flags are disabled after release.
- OD-22: Local Bridge storage quota, acknowledged/pending/quarantined retention, deletion/export and manual replay authority.
- OD-23: Release/handover approvers, approval evidence and ambiguous-outcome acceptance authority.
- OD-24: Whether Termux provider identity/polling/deletion/local-store risks are acceptable for production or require another mechanism.
- OD-25: Acceptable proof that old workers cannot initiate external side effects on the selected hosting platform.

External blockers remain: target-device/Android/OEM behavior; Termux permissions and process survival; SMS provider retention/deletion/identity; Meta test Page and production App/Page permissions, event and outbound behavior; Shop2Topup catalogue/order/idempotency/lookup/delivery evidence; Mobile Money canonical references and sender formats; database backup/restore and isolation; hosting worker drain/termination semantics; cron/network reliability.

## 10. Approval Boundary

This document records the reviewed architecture and proposed acceptance contracts. It does not authorize implementation, migration, dependency installation, device setup, credential access, real-money testing, external integration, production traffic or deployment.

Documentation approval, implementation authorization, device/external verification authorization and production release approval are separate decisions.
