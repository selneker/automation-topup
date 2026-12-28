# 05 — Integrations and External Blockers

## Evidence Status Overview

No external service capability is verified by this documentation draft. `[EXTERNAL VERIFICATION BLOCKER]` applies to every capability listed below until authoritative evidence is obtained and recorded. No credentials, tokens or external systems were accessed to produce this document.

| Integration | Role in proposed system | Verified capabilities | Current blocker status |
|---|---|---|---|
| Shop2Topup | Supplier submission and possible lookup/reconciliation | None verified | `EXTERNAL VERIFICATION BLOCKER` |
| Meta Messenger | Inbound Page webhooks and outbound customer messages | None verified | `EXTERNAL VERIFICATION BLOCKER` |
| Mobile Money operators | Source of transaction SMS evidence; no direct API integration is assumed | None verified | `EXTERNAL VERIFICATION BLOCKER` |
| Android SMS ingestion | Forward inbound Mobile Money SMS to backend | None verified | `OWNER DECISION REQUIRED` / `EXTERNAL VERIFICATION BLOCKER` |
| Render | Proposed application/worker hosting target | None verified | `EXTERNAL VERIFICATION BLOCKER` |
| Neon PostgreSQL | Proposed managed PostgreSQL target and system of record | None verified for Neon-specific operations | `EXTERNAL VERIFICATION BLOCKER` |
| cron-job.org | Proposed external scheduler | None verified | `EXTERNAL VERIFICATION BLOCKER` |
| Network path / HTTP clients / proxies | Transport for external calls | No non-transmission or lifetime guarantee verified | `EXTERNAL VERIFICATION BLOCKER` |

A historical read-only inspection of a KDE Connect SMS corpus informed scenario coverage and parser-risk discovery only. Its findings are technical observations about the inspected samples, not official operator guarantees; see [Inspected SMS Corpus — Technical Findings](#inspected-sms-corpus--technical-findings-not-operator-guarantees). It does not verify production Android ingestion behavior, KDE Connect/MacroDroid guarantees, operator semantics or delivery reliability.

## Shop2Topup

**Role:** external supplier for top-up order execution and, only if verified, authoritative lookup/reconciliation. `[PROPOSED]` role; capabilities `[EXTERNAL VERIFICATION BLOCKER]`.

### Current Project Constraints

- No supplier order exists before payment confirmation. `[CONFIRMED]`
- Supplier acceptance/receipt is not proof of customer delivery. `[CONFIRMED]`
- No blind retry of an uncertain supplier call. `[CONFIRMED]`
- Proposed immutable request identity and dispatch-attempt rules are in [03-domain-lifecycle-and-invariants.md](03-domain-lifecycle-and-invariants.md).
- One `SupplierSubmission` exists per confirmed order; re-execution of the same outbox business operation reuses its job ID/operation identity, while a newly authorized dispatch attempt or other distinct business operation gets its own deterministic operation identity and outbox job linked to the same immutable submission/request identity. `[PROPOSED]` (F-09)
- Path A requires verified strong same-key idempotency with retention covering the union of all previously authorized unresolved same-key attempts and the proposed attempt, using `t_last_possible_receipt` and `P_max`; otherwise Path B/manual resolution applies. `[PROPOSED]` (F-01)
- An accepted/duplicate response without an external order ID remains `UNRESOLVED_MISSING_EXTERNAL_ORDER_ID`; only an authoritative lookup identifying the specific attempt/key and supplying a non-null external order ID may resolve it under valid applicable Path A conditions. Never infer an external ID from receipt alone. `[PROPOSED]` (F-04)
- Routing from `RECONCILED_ABSENT` is deterministic and preserves earlier absence evidence; unsafe transitions are prohibited when another attempt could still be transmitted unless verified Path A conditions cover it. `[PROPOSED]` (F-06)

### Unknown Capabilities and Required Verification

The following must not be assumed:

1. **Idempotency presence and scope.** Whether an idempotency key is supported; which fields/headers carry it; whether scope is per account, environment, endpoint, client order reference or key; whether scope covers all attempts.
2. **Concurrent-request semantics.** What happens if two identical-key requests arrive concurrently or overlap: one creation, an error, duplicate creation, or undefined behavior.
3. **Retention start and expiry.** When the key's retention clock starts, how long idempotency protection lasts, whether retention is extended by retries, and what happens after expiry.
4. **Request expiry mechanism.** Whether the supplier rejects stale/expired requests or late duplicates and how that is reported.
5. **Maximum processing time and late responses.** Any authoritative maximum time from request receipt to supplier decision/processing (`P_max`); whether processing can continue after client timeout; late-response behavior and any verified late-response window; whether the supplier has a verified late-request rejection mechanism. These determine `t_last_possible_receipt` coverage across the union of all previously authorized unresolved same-key attempts and the proposed attempt (F-01). No worker, network, proxy or hosting lifetime bound is assumed.
6. **Authoritative lookup/consistency.** Whether an order-lookup API exists, what key it accepts, whether it identifies the specific attempt/key and returns a non-null external order ID, its consistency/read-after-write semantics, pagination, rate limits, and whether "not found" means definitively absent versus not yet visible or inconclusive (F-04).
7. **Acceptance without external order ID.** Whether an accepted response can omit the external order ID; whether a duplicate response can omit it; how to resolve it authoritatively later without inferring the ID from receipt alone (F-04).
8. **Response and event semantics.** Exact definitions of accepted, pending, processing, rejected, definitive rejection, failed, cancelled, duplicate and manual-review states; whether a rejection can later change.
9. **Definitive rejection.** What makes a rejection final and whether a later lookup can reveal contradictory acceptance.
10. **Duplicate cancellation/refund behavior.** Whether the supplier cancels/refunds duplicates, how that is reported, whether multiple external orders can be created, and whether cancellation/refund is automatic or manual.
11. **Delivery evidence.** Whether the supplier provides any authoritative customer-topup delivery proof distinct from acceptance/processing; what fields and semantics it has; whether it can be corrected later.
12. **Authentication and transport.** Credential type, rotation, environment separation, TLS requirements, IP restrictions and error/auth-failure semantics. Credentials are not accessed or documented in this draft.
13. **Rate limits and retry behavior.** API quotas, throttling, timeout limits and supplier-side retry/replay behavior.
14. **Canonical request body.** Required fields, optional fields, serialization rules and whether semantically equal bodies must be byte/digest identical for idempotency.
15. **Cancellation/refund API.** Whether a pre-dispatch or post-submission cancellation is possible and its exact authoritative guarantees. No cancellation capability is assumed.

### Evidence Needed Before Relying on a Capability

- Authoritative official API documentation/contract for the exact account/environment, including idempotency, retention, concurrency, expiry, lookup consistency, rejection finality, duplicate/refund and delivery evidence semantics.
- Written provider confirmation for any behavior not documented or where documentation is ambiguous (especially retention, `P_max`, concurrent requests and late responses).
- Account-specific or sandbox evidence where behavior depends on account configuration or tier, without using real money or production credentials unless separately authorized.
- Explicit statement whether any lookup result is authoritative for `RECONCILED_ABSENT`, whether `FOUND` after rejection is possible, and how late acceptance or `FOUND` after `RECONCILED_ABSENT` must be routed without unsafe transitions when another attempt could still be transmitted (F-06).
- Authoritative evidence for any late-response window and for retention covering the union of all authorized same-key attempts, not only a single attempt (F-01).

Until such evidence is recorded, Path A must be treated as unavailable and supplier capabilities must be handled under Path B/manual escalation. No Shop2Topup idempotency, lookup existence or late-request rejection is assumed.

## Meta Messenger

**Role:** inbound Messenger Page webhooks and outbound customer messaging. `[EXTERNAL VERIFICATION BLOCKER]`

### Current Project Constraints

- Single Facebook Page, Messenger-only customer interface, no customer accounts/public frontend. `[CONFIRMED]`
- No LLM. `[CONFIRMED]`
- No exactly-once claim for inbound webhooks or outbound messages. `[CONFIRMED]`
- If no reliable stable platform event ID exists, preserve all inbound deliveries with local `ingest_event_id`; content fingerprint only flags `POSSIBLE_DUPLICATE_CONTENT`. `[PROPOSED]`
- Outbound messaging uses a stable logical `send_intent_id`; `client_message_key` is a rendered revision only; unresolved `SEND_OUTCOME_UNKNOWN` cannot be bypassed by version change (`SEND_INTENT_UNRESOLVED_VERSION_BYPASS`). `[PROPOSED]`
- A new send intent under human-authorization/linkage/audit/separate-send rules is the only explicitly authorized path; old attempts are preserved. `[PROPOSED]`
- Each outbound attempt records `send_attempted_at_utc` (backend time the send attempt began), `meta_api_response_received_at_utc` (backend-observed time the API response was received), and `meta_message_id` when provided. `meta_api_response_received_at_utc` is not Meta's internal acceptance time. `[PROPOSED]` / semantics `[EXTERNAL VERIFICATION BLOCKER]`.
- Inbound Meta evidence separately records optional platform event timestamps `delivered_at_utc` and `read_at_utc` (when supplied and attributable) and backend webhook receipt timestamp `meta_webhook_received_at_utc`. Platform event occurrence time and backend webhook receipt time are distinct; webhook arrival order is not assumed identical to platform event occurrence order. No unconditional ordering constraint is imposed between backend API-response receipt and delivery/read webhook receipt unless authoritative Meta documentation establishes it. `[PROPOSED]` / Meta event-ordering semantics `[EXTERNAL VERIFICATION BLOCKER]`.
- These timestamps have distinct provenance and must not be collapsed. None proves customer presentation/viewing or top-up delivery. Missing, ambiguous or contradictory timestamps preserve original evidence, do not infer customer presentation/viewing, and route affected decisions conservatively. `[PROPOSED]`
- A payment instruction cycle becomes active only after the successful API response for its instruction message is persisted. Transaction evidence whose time interval begins before, overlaps or is ambiguously related to that activation timestamp requires manual review. `[PROPOSED]`
- No assumption of Meta idempotency, lookup, delivery confirmation or read confirmation. Missing delivery/read events are not inferred as success or failure. `[CONFIRMED]` as a constraint.

### Unknown Capabilities and Required Verification

1. **Webhook authenticity.** Exact signature/verification mechanism, headers, app secret/role and failure behavior. No specific mechanism is claimed by this draft.
2. **Stable inbound event ID.** Whether every relevant webhook event has a stable, unique, reusable platform event ID; its scope and retention; whether redeliveries reuse it.
3. **Webhook retry/order semantics.** Retry policy, timeout expectations, duplicate and out-of-order delivery behavior, whether webhook arrival order can differ from platform event occurrence order, and whether response acknowledgment affects retries. No exactly-once processing or arrival-order-equals-occurrence-order assumption is made.
4. **Inbound event coverage.** Which message/postback/action/delivery/read events exist for the Page and their payload semantics; event ordering guarantees and whether any authoritative ordering constraint exists between API-response receipt and delivery/read webhook receipt.
5. **Outbound send semantics.** Meaning of API acceptance versus delivery; whether send requests are idempotent; duplicate prevention; whether a lookup API exists; timeout ambiguity when the client does not receive a response.
6. **Delivery/read evidence and timestamps.** Whether and when delivery/read events or statuses are provided; their reliability and latency; whether optional platform timestamps `delivered_at_utc`/`read_at_utc` are authoritative and what they mean; how to distinguish them from backend webhook receipt `meta_webhook_received_at_utc` and backend API-response receipt `meta_api_response_received_at_utc`. They must not be confused with Meta acceptance, customer presentation/viewing or customer top-up delivery; no delivery/read guarantee is inferred from API acceptance or missing/ambiguous/contradictory timestamps.
7. **Pre-send version/cancel boundary and response timing (F-14).** Whether an outbound message can be revised/cancelled before send and what platform boundary determines that; the distinction between backend-observed API response receipt, Meta internal acceptance and inbound platform event time; the system's own durable boundary and instruction-activation timing must be defined and approved regardless; webhook arrival order is not assumed identical to event occurrence order.
8. **Rate limits and messaging policy.** Page messaging windows, allowed message types/templates, rate limits and policy restrictions applicable to this use case. Not assessed.
9. **Page/token lifecycle.** Credential storage, rotation, permissions and revocation handling. Credentials not accessed.

### Evidence Needed

- Official Meta documentation for the exact API version/Page setup covering event IDs, retries, signature verification, outbound idempotency/lookup/delivery/read behavior and messaging policy.
- Account/Page-specific verification where applicable, without using production credentials unless explicitly authorized.
- Written agreement on internal send-boundary rules, timestamp semantics (including `delivered_at_utc`, `read_at_utc`, `meta_webhook_received_at_utc` and their distinction from API-response receipt) and instruction-cycle activation rules for F-14, plus authoritative evidence on Meta event-ordering semantics and whether any Meta retry/duplicate/delivery/read guarantee or cross-channel ordering constraint exists.

## Mobile Money Operators

**Role:** source of payment transaction SMS messages that may become evidence. No direct operator API integration is assumed or required by the current proposal. `[EXTERNAL VERIFICATION BLOCKER]`

### Inspected SMS Corpus — Technical Findings (Not Operator Guarantees)

The historical read-only inspection of a KDE Connect SMS corpus recorded **1,666 incoming SMS messages across 14 threads**. The following are historical inspection observations about **inspected samples only**; they must not be treated as official operator guarantees, exhaustive parser coverage or proof of production Android behavior. `[EXTERNAL VERIFICATION BLOCKER]` remains for authoritative operator semantics.

- **Corpus scope and composition:** 1,666 incoming SMS messages across 14 threads. The corpus includes incoming transfers/receipts, deposits, outgoing transactions, merchant payments, offer purchases, payment codes, failures, savings/loan messages and informational or marketing messages. Presence of a message type in the sample does not establish complete coverage or operator semantics.
- **Retrieval cap:** the MVola thread reached a **1,000-message retrieval cap**; earlier history may be missing. Absence of a format, reference or event in the sample does not prove it cannot occur.
- **No Airtel samples:** no Airtel samples were found in the inspected corpus. No Airtel parser behavior, format or reference semantics may be inferred from it.
- **Unresolved count discrepancy:** the detailed MVola category table recorded **205** receipt messages, while its narrative summary reported **207**. This remains an unresolved source discrepancy; neither count is silently selected and the category totals are not treated as authoritative.
- **Parser risks:** message formats vary in field order, wording, punctuation, spacing, masking and reference presentation; over-reliance on a single regex, keyword ordering or unvalidated numeric extraction risks misparsing or false matches. Phone-number and amount extraction can select the wrong field without context-aware classification. Unrecognized or malformed samples must preserve raw SMS and route to review rather than produce confident evidence.
- **Raw sender identity:** raw sender identity is not necessarily equivalent to the KDE Connect contact label; it may be absent, aliased, masked or not trustworthy. Mapping to E.164 for declared-payer matching cannot be assumed from the raw sender or the contact label. Exact matching remains limited to attempt-scoped declared numbers.
- **Ambiguous records and reference limits:** samples included messages that could be confused between deposit/payment, transfer/savings, fees, reversals or non-payment notifications, or whose fields were insufficient to decide confidently. References may be shortened/masked, missing or ambiguous; missing or ambiguous references cannot establish canonical transaction identity. Normalization and uniqueness scope cannot be established from samples; a candidate match key remains only a hint until canonical verification rules are approved and externally supported. Ambiguity requires manual review and no automatic payment conclusion.
- **Time semantics:** message occurrence time and Android receipt time must remain distinct; the corpus cannot fix official message timestamp meaning, timezone or two-digit-year policy, and no default is assumed.
- **Sample non-exhaustiveness:** the corpus is historical, device/app-specific and not a random or complete operator message population. It cannot fix supported operators, formats, field semantics, timestamp/timezone behavior or official wording. Those remain `OWNER DECISION REQUIRED` / `EXTERNAL VERIFICATION BLOCKER`.

### Unknown Capabilities and Required Verification

1. **Reference uniqueness and reuse.** Whether an operator transaction/reference number is unique per transaction, per wallet/account, per operator or globally; whether it can ever be reused; how long uniqueness holds.
2. **Normalization rules.** Exact normalization needed for matching references (case, whitespace, prefixes, punctuation, truncation) and how normalization affects uniqueness.
3. **Authoritative transaction identity verification.** What source or rule can establish a canonical operator transaction identity and its scope. The candidate match key `(receiving_wallet_id, operator, normalized_reference, normalization_algorithm_version)` is only a hint until this is verified. `[PROPOSED]`
4. **Timezone and date policy.** Operator message timestamps and business timezone; how timestamps are interpreted and stored; how two-digit years are resolved. No timezone or year-window default is assumed.
5. **Raw sender identity.** How sender/MSISDN identity appears in SMS, whether it is trustworthy, and how it maps to E.164 for declared-payer matching. Exact matching applies only to declared-payer candidates. `[CONFIRMED]` matching constraint; raw sender semantics unverified. Corpus findings do not establish sender trustworthiness.
6. **Receiving-wallet enrollment.** How wallets/accounts are enrolled, verified and associated with an operator; how wallet IDs are scoped; how wallet changes/retirement are handled.
7. **Message semantics.** Distinction between customer deposits, agent deposits, savings/transfer messages, missing-payer messages, reversals, fees, failed transactions and other non-payment SMS; supported languages/formats.
8. **Supported operators and formats.** Which operators are in scope and which SMS formats/versions are authoritative. The operator list and parser format catalogue are not fixed; the inspected corpus lacks Airtel samples and is not exhaustive.
9. **Status/finality.** Whether an SMS can later be corrected/reversed and whether operator-side statements/APIs exist for authoritative confirmation. No operator API is assumed.

### Evidence Needed

- Authoritative operator documentation or written confirmation for reference uniqueness/non-reuse, normalization, timezone/year policy, raw sender identity and message semantics for each supported operator and receiving wallet, including operators absent from the inspected corpus (for example Airtel).
- Approved parser format catalogue and negative cases for unsupported/ambiguous messages, informed by but not limited to the inspected corpus; account for parser risks, ambiguous records, sender-identity gaps, reference limits and retrieval-cap bias.
- Defined receiving-wallet enrollment and scope verification process.
- An expanded, authorized and representative sample set if needed, with explicit acknowledgment that the current sample is non-exhaustive and bounded by its retrieval cap.

## Android SMS Ingestion

**Selected MVP candidate:** independent Rust SMS Bridge running in Termux with Termux:API. Selection is PROPOSED; target-device reliability and production readiness are not verified. The Bridge is a separate reusable project; Messenger Top-up consumes its normalized API contract and does not depend on Termux/Android internals.

### Current Project Constraints

- A dedicated Android phone may remain powered and connected, but continuous power/network does not guarantee Android process survival, polling, provider retention, immediate detection or zero data loss.
- Termux + Termux:API performs periodic SMS Inbox polling, not a native lossless SMS event stream.
- The Termux SMS Inbox implementation requires READ_SMS and READ_CONTACTS; this broader permission surface is a privacy/security concern.
- SMS rows expose a local provider row ID where available, but it is not a globally permanent identity and may be reused. The API does not reliably bind a row to SIM slot/subscription metadata.
- The Bridge must preserve every observed row as a durable local observation/outbox record before network transmission. It must not deduplicate distinct messages by content.
- SMS evidence never automatically confirms payment. Backend confirmation remains HUMAN_ONLY.

### Proposed Bridge Architecture

1. Rust poller invokes fixed Termux:API SMS Inbox queries with bounded timeouts and overlap/pagination.
2. A durable local observation ledger records provider-row mapping, row fingerprint (comparison only), random event ID, exact normalized payload bytes/digest and outbox state in one local transaction.
3. Repeated scans of the same current provider row reuse the same local event and event ID. A changed fingerprint for a reused row ID creates a new observation. Missing provider IDs are quarantined as unidentifiable; no content-only fallback identity is allowed.
4. A single-instance lock prevents multiple pollers writing the same ledger concurrently.
5. HTTPS sender uses strict certificate/hostname validation, per-device HMAC authentication, fresh nonce/timestamp/signature per HTTP attempt and durable ACK handling. Retries preserve event ID and exact payload bytes.
6. Termux:Boot may schedule startup after boot configuration; battery settings, foreground operation, reboot and OEM process behavior require real-device tests. A permanently powered phone reduces some Doze exposure but does not prove continuous collection.
7. Heartbeat reports device/agent version, last successful poll/ACK, pending/blocked/quarantined counts, oldest pending age and error/permission/storage categories, without SMS bodies.

### Contract and Backend Semantics

- Versioned endpoint: POST /integration/sms/v1/events; heartbeat: POST /integration/sms/v1/heartbeat.
- Event identity: (environment, authenticated_device_id, event_id); raw-body SHA-256 digest detects payload conflict. Provider row ID is optional and non-unique.
- Backend authenticates raw body before JSON parsing, reserves a fresh nonce, performs minimal envelope parsing, checks event idempotency before full schema validation, then applies live-ingestion policy for new valid events.
- Identical accepted replay returns 200 replayed; same identity with different body digest returns 409 event_id_conflict; a new valid event while live ingestion is disabled returns 503 live_ingestion_disabled without a business-ingestion or financial-domain write.
- HMAC signs HTTP method/path, authenticated device/key IDs, timestamp, nonce and SHA-256 of exact body bytes. TLS validation is never disabled. Authenticated nonce/security audit writes are permitted while ingestion is disabled.
- Server success is returned only after raw event and durable receipt commit. It proves durable transport acceptance, not SMS truth or payment.

### Unknown Capabilities and Required Verification

1. Target phone model, Android version, OEM, SIM count, Termux source/signature and package versions.
2. Polling interval, SMS arrival latency, provider retention, pagination behavior and burst handling.
3. Provider ID reuse, missing/duplicate row IDs, identical-content rows, deletions and database reset behavior.
4. READ_SMS + READ_CONTACTS permission behavior and privacy/legal acceptability.
5. Termux process survival, wake locks, Doze, OEM battery management, force-stop, phantom process restrictions, boot scheduling and permission revocation.
6. Local SQLite durability, crash recovery, filesystem corruption, storage exhaustion, retention and backup/export policy.
7. SIM/subscription metadata availability and timestamp/timezone provenance.
8. HMAC key storage, provisioning, rotation, revocation and device-compromise threat model.

### Evidence Needed

- Read-only validation of exact target-device model/OS/OEM and approved Termux package source.
- Authorized device lab tests for polling, restart, force-stop, Doze/charging, reboot, permission loss, pagination, deletion, provider-ID reuse, duplicate content, local-store full/corruption and network outage.
- Contract tests for exact-body signature, nonce replay, concurrent idempotency, ACK-loss recovery and blocked-event replay.
- Owner approval of phone privacy, retention, key storage and residual loss risk.

**Readiness:** NOT READY for production. Polling-only collection, missing/reused provider identities, deletion before observation, local-store loss, Android process termination and broad permission requirements remain external/device blockers.

## Render

**Role:** proposed hosting target for the FastAPI application and possibly background processing. Initial consideration includes the Free tier. `[EXTERNAL VERIFICATION BLOCKER]`

### Unknown Capabilities and Required Verification

1. **Free-tier service behavior.** Spin-down/sleep after inactivity, cold-start latency, request timeout limits and behavior during deploy/restart.
2. **Background processing.** Whether web services, background workers or scheduled jobs are available on the intended plan; concurrency and process lifetime; how stopped/paused instances resume.
3. **Worker lifetime / non-transmission.** Whether a worker/process can be paused/resumed after arbitrary delay and whether any in-flight HTTP request can be guaranteed not to reach the supplier/Meta. No such guarantee is assumed; local leases cannot revoke an authorized request.
4. **Resource limits.** CPU, memory, disk, build time, outbound connections and request body limits; logging/retention.
5. **Deployment/recovery.** Rollbacks, zero-downtime behavior, crash restart, secret/env handling, TLS and runtime support for the Python/FastAPI version.
6. **Networking.** Static/egress IP availability, proxy behavior, outbound timeouts and if any outbound filtering affects supplier/Meta calls.
7. **Operational constraints of Free tier.** Whether Free-tier limits conflict with required durability/recovery/security.

### Evidence Needed

- Authoritative platform documentation and account/tier-specific confirmation for the exact deployment plan, including timeout, pause/resume/worker lifetime, logging and recovery behavior.
- Explicit evidence or acknowledgment that Render cannot establish a finite non-transmission guarantee for authorized external calls.

## Neon PostgreSQL

**Role:** proposed managed PostgreSQL target and system of record. `[CONFIRMED]` that PostgreSQL is the system of record; `[EXTERNAL VERIFICATION BLOCKER]` for Neon-specific operations.

### Unknown Capabilities and Required Verification

1. **PostgreSQL compatibility and limits.** Supported version, extensions, transaction/statement timeouts, connection limits and pooling behavior (including any serverless/proxy connection handling) that affect row locks, transactions and outbox workers.
2. **Compute/storage lifecycle.** Autosuspend/scale-to-zero, cold-start latency, compute hours, storage/IO limits and behavior when limits are exceeded.
3. **Durability and recovery.** Backup schedule/retention, point-in-time recovery, branching/restore, failover, maintenance windows and any recovery-time/recovery-point guarantees on the intended plan.
4. **Concurrency semantics under the managed endpoint.** Whether connection pooling/proxies preserve transaction/session semantics required by locks, advisory locks if used, and conditional updates. Exact lock/transaction behavior must be verified for the chosen connection method.
5. **Observability/operational access.** Metrics, slow query logs, connection exhaustion handling and alerting available on the plan.
6. **Free-tier restrictions.** Whether Free-tier limits or suspension policies risk data loss, connection refusal or unavailable recovery.

### Evidence Needed

- Authoritative Neon documentation and account/tier confirmation for PostgreSQL version/extensions, connection/pooling behavior, transactions, backups/PITR/restores, failover and Free-tier limits.
- A recovery/restore drill plan (not executed here) verifying that the system of record can meet the owner-approved retention/recovery policy.

## cron-job.org

**Role:** proposed external scheduler invoking periodic trigger endpoints. `[EXTERNAL VERIFICATION BLOCKER]`

### Unknown Capabilities and Required Verification

1. **Schedule granularity and limits.** Minimum interval, maximum jobs, execution time limits and timezone/DST handling.
2. **Trigger reliability.** Retry policy, timeouts, missed-run behavior, duplicate triggers, overlapping executions, concurrency and alerting on failures.
3. **Authenticity/security.** How requests authenticate to the backend, secret storage, IP allowlisting and TLS. Credentials not accessed.
4. **Delivery semantics.** Whether a triggered endpoint can be invoked more than once or not at all; no exactly-once trigger is assumed. Handlers must remain idempotent and correctness must not depend on scheduler reliability.
5. **Observability.** Logs, execution history/retention and failure notifications available on the plan.
6. **Free/plan constraints.** Any limits that affect reconciliation, outbox draining or health checks.

### Evidence Needed

- Authoritative platform documentation and account/plan configuration details for intervals, timeouts, retries, duplicate/missed triggers, overlap and alerting.
- Confirmation that critical work is durable in PostgreSQL/outbox and does not rely on a cron invocation succeeding exactly once.

## Network Path, HTTP Clients and Proxies

**Role:** transport for backend-to-Shop2Topup and backend-to-Meta requests. `[EXTERNAL VERIFICATION BLOCKER]`

Unknowns and constraints:

- A client timeout, connection reset or local cancellation does not prove the remote server did not receive/process the request.
- Proxies, HTTP libraries or intermediate infrastructure may retry requests invisibly, reuse connections or delay delivery. No such retry/idempotency behavior is verified.
- A worker can be paused, restarted or resumed after arbitrary delay by hosting/network conditions; no finite lifetime bound or non-transmission proof is verified.
- TLS/authentication, egress IP allowlisting and retry policies must be verified for each endpoint.
- Therefore, after an external send is authorized, the system treats the attempt as possibly issued and does not use local cancellation/lease expiry as proof of non-transmission. `[CONFIRMED]` principle / `[PROPOSED]` state handling.

## DEMO / PRODUCTION Integration Boundaries

- Automated tests use fake adapters only and make zero external network calls.
- Authorized DEMO smoke tests may use a dedicated Meta test Page/app restricted to an explicit tester allowlist on inbound and outbound paths. They use synthetic catalogue/payment/supplier behavior and never contact ordinary customers or issue supplier orders.
- PRODUCTION uses the client's real Page, real Shop2Topup adapter and authenticated Bridge events only after external verification, environment isolation checks and explicit release authorization.
- DEMO credentials, Page IDs, synthetic events and database access must not be accepted by PRODUCTION. PRODUCTION credentials and data must not be accessible from DEMO.
- A DEMO run does not clear Meta, Shop2Topup, Mobile Money, hosting, database, scheduler, network or Android verification blockers.

## Verification Register

| ID | Integration | Capability/claim to verify | Current classification | Evidence that would clear the blocker |
|---|---|---|---|---|
| EXT-01 | Shop2Topup | Idempotency key existence, exact scope, request identity rules | `EXTERNAL VERIFICATION BLOCKER` | Official contract + account/environment confirmation |
| EXT-02 | Shop2Topup | Concurrent same-key semantics | `EXTERNAL VERIFICATION BLOCKER` | Written provider confirmation + sandbox/non-production evidence |
| EXT-03 | Shop2Topup | Retention start/expiry, late-request rejection, `P_max`, processing finality | `EXTERNAL VERIFICATION BLOCKER` | Authoritative docs/written confirmation; account-specific if tier-dependent |
| EXT-04 | Shop2Topup | Authoritative lookup and consistency, including absent/found semantics | `EXTERNAL VERIFICATION BLOCKER` | Official API contract + consistency/read-after-write confirmation |
| EXT-05 | Shop2Topup | Definitive rejection, late acceptance, duplicate cancellation/refund | `EXTERNAL VERIFICATION BLOCKER` | Contract/written confirmation covering contradictions and duplicate handling |
| EXT-06 | Shop2Topup | Customer delivery evidence distinct from acceptance | `EXTERNAL VERIFICATION BLOCKER` | Authoritative delivery-status documentation or written statement |
| EXT-07 | Meta | Stable webhook event ID and redelivery/ordering behavior; whether webhook arrival order can differ from platform event occurrence order and whether any API-response vs delivery/read receipt ordering is guaranteed | `EXTERNAL VERIFICATION BLOCKER` | Official Meta documentation + Page/app setup evidence |
| EXT-08 | Meta | Webhook authenticity verification method | `EXTERNAL VERIFICATION BLOCKER` | Official Meta documentation for exact API version |
| EXT-09 | Meta | Outbound idempotency/lookup, acceptance vs delivery/read, timeout ambiguity, meaning/authority of optional `delivered_at_utc`/`read_at_utc` and distinction from backend response/webhook receipt timestamps | `EXTERNAL VERIFICATION BLOCKER` | Official Meta docs + written clarification if needed |
| EXT-10 | Meta | Pre-send revision/cancel boundary (F-14), timestamp provenance and notification policy | `EXTERNAL VERIFICATION BLOCKER` / `OWNER DECISION REQUIRED` | Meta docs + owner notification strategy |
| EXT-11 | Mobile Money | Operator reference uniqueness/non-reuse scope and normalization | `EXTERNAL VERIFICATION BLOCKER` | Operator documentation/written confirmation per wallet/operator |
| EXT-12 | Mobile Money | Timezone, two-digit year, raw sender, wallet enrollment and message semantics | `EXTERNAL VERIFICATION BLOCKER` | Operator documentation + approved parser/format catalogue |
| EXT-13 | Android SMS | Stable event ID, queue/retry/duplication/offline/reboot/delay behavior | `EXTERNAL VERIFICATION BLOCKER` / `OWNER DECISION REQUIRED` | Owner mechanism choice + documented/tested behavior + security review |
| EXT-14 | Render | Free-tier sleep/timeouts/workers, worker lifetime, resume, logs, deployment | `EXTERNAL VERIFICATION BLOCKER` | Plan/docs confirmation + test evidence; non-transmission assumption remains unproven unless explicitly guaranteed |
| EXT-15 | Neon | Connection/pooling/transaction semantics, backups/PITR/restore, limits/failover | `EXTERNAL VERIFICATION BLOCKER` | Official docs + plan confirmation + restore drill plan |
| EXT-16 | cron-job.org | Interval/timeout/retry/duplicate/missed triggers/alerting/auth | `EXTERNAL VERIFICATION BLOCKER` | Official docs + account/plan evidence |
| EXT-17 | Network/HTTP | No invisible retry, timeout ambiguity, stale worker non-transmission | `EXTERNAL VERIFICATION BLOCKER` | Endpoint/client contract evidence; otherwise treat all authorized attempts as possibly issued |
| EXT-18 | Shop2Topup | Union retention coverage across all authorized same-key attempts, late-response window, lookup resolution by specific attempt/key with non-null external ID, deterministic `RECONCILED_ABSENT` routing safeguards | `EXTERNAL VERIFICATION BLOCKER` | Authoritative contract/written confirmation covering union coverage and late outcomes (F-01/F-04/F-06) |
| EXT-19 | Mobile Money | Sample-set representativeness, 1,666 messages/14 threads/1,000-message MVola cap, missing Airtel samples, ambiguous records, sender/reference limits and unresolved 205 vs 207 MVola receipt-count discrepancy in inspected corpus | `EXTERNAL VERIFICATION BLOCKER` / `OWNER DECISION REQUIRED` | Authoritative operator docs + expanded authorized sample set + approved format catalogue; discrepancy reconciled or preserved as unresolved |

No verification item is cleared by this documentation task.

## Related Documents

- Flows depending on these integrations: [02-architecture-and-flows.md](02-architecture-and-flows.md)
- Supplier and Meta lifecycle rules: [03-domain-lifecycle-and-invariants.md](03-domain-lifecycle-and-invariants.md)
- Data/concurrency constraints: [04-data-model-and-concurrency.md](04-data-model-and-concurrency.md)
- Decision register and phases: [06-decisions-and-roadmap.md](06-decisions-and-roadmap.md)
