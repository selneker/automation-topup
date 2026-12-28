# 02 — Architecture and Flows

All architecture and flow mechanisms in this document are `PROPOSED` unless a specific item is marked `CONFIRMED`. External capabilities are `EXTERNAL VERIFICATION BLOCKER` and must not be treated as available until evidence is recorded in [05-integrations-and-external-blockers.md](05-integrations-and-external-blockers.md).

## High-Level Component Architecture

```mermaid
flowchart LR
    Customer["Messenger customer"] --> Meta["Meta Messenger platform"]
    Meta -->|Inbound webhook| API["FastAPI application"]
    API --> Meta

    Bridge["Rust SMS Bridge on Android / Termux"] -->|Authenticated normalized SMS event| API
    API --> DB[("PostgreSQL system of record")]

    API --> Review["Internal HUMAN_ONLY review workflow"]
    Review --> DB

    API --> Outbox["PostgreSQL outbox_jobs"]
    Outbox --> Workers["Outbox workers"]

    Workers -->|Supplier dispatch / lookup| Supplier["Shop2Topup"]
    Workers -->|Outbound message request| Meta
    Workers --> DB

    Cron["cron-job.org scheduler"] -->|Scheduled trigger endpoints| API
    Supplier -->|Response / evidence| Workers
    Meta -->|Webhook events| API
```

### Component Responsibilities

| Component | Responsibility | Status |
|---|---|---|
| Messenger customer interface | Single-Page Messenger conversation using buttons and deterministic text. | `CONFIRMED` |
| FastAPI application | Deterministic inbound handling, purchase intent/order logic, SMS evidence processing, review commands, outbound orchestration and API endpoints. | `CONFIRMED` (technology direction) / `PROPOSED` (component boundaries) |
| PostgreSQL system of record | Durable domain state, immutable evidence, canonical identities, supplier attempts, outbox jobs and audit history. | `CONFIRMED` (system of record) / `PROPOSED` (mapping) |
| Internal review workflow | Human payment review and confirmation under `HUMAN_ONLY`. | `CONFIRMED` (human authority) / `PROPOSED` (workflow mechanics) |
| Outbox workers | Claim durable jobs and execute idempotent, at-least-once actions such as supplier dispatch, reconciliation and outbound message sending. | `PROPOSED` |
| Shop2Topup | External supplier for top-up execution and possibly lookup/reconciliation. | `EXTERNAL VERIFICATION BLOCKER` |
| Meta Messenger | Inbound webhook source and outbound customer messaging platform. | `EXTERNAL VERIFICATION BLOCKER` |
| Independent Rust SMS Bridge | Polls Android SMS through Termux:API, persists observations/outbox locally, and delivers normalized events over authenticated HTTPS. | `PROPOSED` / `EXTERNAL VERIFICATION BLOCKER` |
| cron-job.org | External scheduler for periodic triggers. | `EXTERNAL VERIFICATION BLOCKER` |

### Architectural Constraints Carried Forward

- No external HTTP request is made while holding domain locks. `[PROPOSED]`
- Domain mutations and creation of the corresponding outbox job occur in the same database transaction where required. `[PROPOSED]`
- Outbox claim is short and outbox-only; handlers are idempotent and at-least-once. `[PROPOSED]`
- No exactly-once delivery is claimed for Meta webhooks, outbound messages or supplier creation. `[CONFIRMED]`
- Local leases, locks or cancellation markers cannot revoke an external request that may already have been authorized/transmitted. `[CONFIRMED]`
- `HUMAN_ONLY` payment confirmation; SMS evidence never auto-confirms a payment. `[CONFIRMED]`

## DEMO / PRODUCTION Composition and Runtime Selection

**Status:** reviewed architecture proposal. The same application code and domain services are used in both modes; only the selected environment composition and external adapters differ.

### Runtime selection

- APP_MODE is mandatory and accepts only demo or production; no implicit default; immutable for the process lifetime.
- Each mode has a separate PostgreSQL database, role, credentials, Meta Page binding, supplier configuration, Bridge enrollment, backups and worker set.
- A database environment guard and non-secret provider bindings are checked at startup. A mismatch fails closed.
- Mode changes require a separate deployment/database, stop/drain of the previous worker generation, explicit release authorization and restart. No runtime/admin switch or adapter fallback.
- LIVE_PAYMENT_INGESTION_ENABLED and LIVE_SUPPLIER_ORDERS_ENABLED default to false and must be false in DEMO. Each is checked at startup and at its live side-effect boundary in PRODUCTION.

### Adapter composition

| Concern | Shared logic | DEMO | PRODUCTION |
|---|---|---|---|
| Messenger | Deterministic routing, logical send intents and outbox | Dedicated Meta test Page + authorized tester allowlist; automated tests use fake adapter | Client's production Page and credentials after release gate |
| Catalogue | PostgreSQL sync/cache, margin, overrides and stale-terms checks | Synthetic catalogue adapter through same sync/cache/pricing services; marked simulated | Real Shop2Topup catalogue adapter after verification |
| Supplier orders | Same submission identity, outbox and F-01/F-09/F-10 boundaries | Deterministic simulated outcomes; zero supplier network calls | Real adapter only after confirmed payment and live supplier flag |
| Payment evidence | Same raw-first ingestion, parser, candidate and evaluation pipeline | Internal synthetic normalized events, marked synthetic | Authenticated HTTPS Rust SMS Bridge |
| Review/confirmation | Same HUMAN_ONLY rules | Human review of synthetic candidates in DEMO DB | Human review of real candidates in production DB |
| Notifications | Same send intents and unresolved-outcome guards | Test Page allowlist only; fake adapter in automated tests | Production Page after release approval |
| Jobs/outbox | Same PostgreSQL outbox semantics | DEMO DB and workers only | Production DB and workers only |

DEMO Meta smoke tests are separate from automated fake-adapter tests. Both inbound and outbound interactions are restricted to the authorized tester allowlist. Non-allowlisted users are not processed or messaged. DEMO catalogue, payment and supplier behavior remains synthetic; the demo supplier adapter must make zero Shop2Topup HTTP calls.

### Rust SMS Bridge boundary

Messenger consumes a versioned normalized event contract and does not depend on Termux commands, Android provider APIs or Bridge implementation details. The Bridge is a separate project, with no Messenger, Mobile Money confirmation or Shop2Topup business rules.

The event carries Bridge device ID, immutable event ID, schema version, exact sender/body content, Bridge observation time, optional raw provider timestamp/timezone and optional SIM metadata. The backend records its own receipt time and authenticated provenance. Android row IDs are optional provider hints, not globally permanent identities.

The Bridge persists each observation and exact outbound payload locally before transmission. Retries reuse the same event ID and payload bytes; each HTTP attempt uses a fresh timestamp, nonce and HMAC signature. Successful ACK means durable event acceptance, not SMS/payment authenticity.

### Payment-ingestion order and safety

1. Verify strict TLS, request limits, headers, device/key status, timestamp, body digest and HMAC; atomically reserve the fresh nonce.
2. Minimally parse a top-level JSON object and extract exactly one valid top-level event_id.
3. Use authenticated device header as authoritative device identity.
4. Look up (environment, authenticated_device_id, event_id).
5. Same raw-body digest returns 200 replayed, including while ingestion is disabled. Different digest returns 409 event_id_conflict.
6. For a new event only, reject duplicate JSON object keys, validate full schema and require any body device ID to match authenticated header.
7. If live ingestion is disabled, return 503 live_ingestion_disabled with no business-ingestion or financial-domain write. Security nonce/audit writes remain permitted.
8. If enabled, commit raw event and durable receipt before success. Parsing/candidate evaluation uses the shared pipeline; payment confirmation remains HUMAN_ONLY.

No content fingerprint is a uniqueness key. Distinct provider rows with identical contents are preserved. Missing/reused provider IDs and deletion before polling remain data-loss risks.

### External side-effect deployment barrier

Workers obtain durable side-effect authorization atomically with checking current environment generation and valid job lease. Authorization is committed before an external request.

Deployment enters DRAINING, prevents new claims/authorizations, drains old handlers and resolves or records ambiguous external outcomes under F-01/F-09/F-10. AMBIGUOUS is not proof of worker termination. The new generation cannot start while an old worker may still initiate an external side effect. If termination/safe-drain cannot be proven, deployment stays blocked. See 08-demo-production-architecture.md for details.

## Messenger Webhook Flow

**Status:** `PROPOSED` mechanism, with `CONFIRMED` constraints on deduplication and no exactly-once claims; Meta details are `EXTERNAL VERIFICATION BLOCKER`.

1. Meta sends an inbound webhook delivery to the FastAPI endpoint.
2. The application authenticates the request using a mechanism that must be verified against Meta's current documentation. The exact verification method is `EXTERNAL VERIFICATION BLOCKER`.
3. The delivery is persisted before or as part of processing so that a transient handler failure does not erase the inbound event.
4. Deduplication uses the following rule:
   - If and only if Meta provides a **verified stable platform event ID**, that ID supports idempotent inbound deduplication. `[PROPOSED]`
   - If no reliable provider event ID exists, the system assigns a local `ingest_event_id`, preserves both/all deliveries and does not suppress a second delivery merely because its content matches. `[PROPOSED]`
   - A content digest/fingerprint may only flag `POSSIBLE_DUPLICATE_CONTENT`. It is suspicion, not proof of duplication and not a deduplication key. `[CONFIRMED]` / `[PROPOSED]`
   - The system makes no exactly-once claim for webhook effects. `[CONFIRMED]`
5. Deterministic conversation routing interprets supported button actions and deterministic text. No LLM is used. `[CONFIRMED]`
6. The route may:
   - create or resume a purchase intent under the purchase-intent rules;
   - request or consume a scoped purchase confirmation;
   - route an unrecognized, consumed or ambiguous free-text request conservatively without creating an order;
   - enqueue an outbound reply through a logical send intent.
7. Customer-visible effects are not acknowledged as completed until the corresponding durable domain state has been committed.
8. Any outbound Messenger message is sent asynchronously through the outbound send-intent mechanism described in [Delivery and Customer Notification Flow](#delivery-and-customer-notification-flow).

A repeated webhook delivery may repeat processing attempts. Downstream business-intent identities (purchase intent, confirmation consumption, order uniqueness, send intent) provide the safety boundary; they do not make webhook delivery exactly-once.

## Purchase-Intent and Order-Creation Flow

**Status:** `PROPOSED` baseline, with `CONFIRMED` prohibition on supplier orders before payment confirmation; confirmation-time offered-terms validation is required to resolve F-07, while the expiry duration and exact re-quotation policy remain `OWNER DECISION REQUIRED`.

1. When a customer deliberately starts a purchase, the server generates a `purchase_intent_id`. The intent is server-side state, not a customer-supplied identifier.
2. The customer selects the offer and provides the information required for the purchase under the product policy. Required fields are not fully specified; exact product/quantity details remain `OWNER DECISION REQUIRED`.
3. Before order creation, the system binds the purchase to a scoped confirmation: `purchase_confirmation_id`, an associated challenge and an immutable offered-terms snapshot. The snapshot records the material terms offered to the customer, including product/catalogue version, price, applicable margin/override version and availability/cost basis needed by the validation rule. The confirmation is valid only for that intent and that exact terms snapshot.
4. The customer's confirmation is processed atomically after **F-07 confirmation-time validation**:
   - validate the offered-terms snapshot against the current catalogue, price, margin/override, availability and supplier-cost data required by the approved rule;
   - if the intent is expired, or any material price, margin, override, catalogue availability or supplier-cost change makes the offered terms stale, create **no order** and require re-quotation and a new confirmation challenge when applicable;
   - never silently create an order under stale terms and never invent an expiry duration;
   - consume the intent once and create at most one order with that intent, with unique `orders.purchase_intent_id`;
   - commit any required initial durable work (for example, preparation of payment instructions) atomically with the order.
   `[PROPOSED]` validation mechanics; expiry duration and exact re-quotation details `OWNER DECISION REQUIRED`.
5. If two confirmations race for the same intent, the uniqueness/atomic-consumption rule allows only one order; the other attempt has no order-creating effect.
6. An intentional repeat purchase requires an explicit new purchase flow and a new `purchase_intent_id`. `[PROPOSED]`
7. Repeated free text after an intent has been consumed, or while multiple/ambiguous intents are awaiting confirmation, must create no order and must route conservatively. `[PROPOSED]`
8. **F-07 remaining open parameter:** the purchase-intent expiry duration and exact re-quotation/new-challenge policy are not defined. Stale or expired terms can never create an order. The implementation must not invent an expiry or stale-terms default.

No supplier submission is created at this stage. A supplier order can exist only after payment confirmation. `[CONFIRMED]` (business rule) / `[PROPOSED]` (workflow).

## Product Catalogue and Pricing Flow

**Status:** established design requirements are `CONFIRMED`: Shop2Topup catalogue synchronization with PostgreSQL caching; an editable global default margin; absolute per-product selling-price overrides; removing an override restores default-margin pricing; and checking current supplier cost and availability immediately before supplier submission. Technical synchronization mechanics are `PROPOSED`; Shop2Topup API details are `EXTERNAL VERIFICATION BLOCKER`; exact product scope, currency, rounding, quantity and formula details remain `OWNER DECISION REQUIRED`.

1. Synchronize the Shop2Topup catalogue into a PostgreSQL cache. Messenger handling reads the cached catalogue rather than depending on an unverified live supplier call. `[CONFIRMED]` design / `[PROPOSED]` mechanism / `[EXTERNAL VERIFICATION BLOCKER]` API contract.
2. Maintain an editable global default margin and absolute per-product selling-price overrides. Removing a product override restores default-margin pricing for that product. `[CONFIRMED]` design; exact margin/price formula, currency and rounding details remain `OWNER DECISION REQUIRED`.
3. The deterministic conversation presents available offers from the cache using buttons and text. No LLM generates offers or negotiates prices. `[CONFIRMED]` no LLM / `[PROPOSED]` presentation mechanism.
4. The customer selects an offer. The selection and its offered-terms snapshot are preserved with the purchase intent so later catalogue changes do not silently rewrite what was offered. Confirmation-time validation under F-07 rejects stale/expired terms and requires re-quotation/new challenge where applicable.
5. Immediately before supplier submission, the system checks current supplier cost and availability. A changed cost, unavailability or below-cost condition must not silently proceed under stale terms; the exact handling/re-quote/manual policy remains `OWNER DECISION REQUIRED`. `[CONFIRMED]` check requirement / `[PROPOSED]` mechanics / `[EXTERNAL VERIFICATION BLOCKER]` supplier data access.
6. Pricing and quantity rules must be explicit. No minimum, maximum, rounding, discount, currency conversion or stock limitation is silently imposed by this document. `[CONFIRMED]` constraint.

Exact product scope, product schema, currency, rounding, quantity restriction, price calculation formula details and the Shop2Topup API contract are not approved by this draft.

## Mobile Money and SMS Ingestion Flow

**Status:** `PROPOSED` pipeline; operator and Android details are `EXTERNAL VERIFICATION BLOCKER`; payer/de-duplication rules carry `CONFIRMED` constraints.

1. The Android SMS ingestion mechanism captures a Mobile Money transaction SMS from the device and forwards an inbound event to the FastAPI application.
2. The application authenticates/validates the ingestion request using a mechanism that must be defined with the chosen Android approach. The mechanism is not verified.
3. The raw inbound delivery is stored as an SMS ingestion event with `sms_ingestion_event_id`. No exactly-once delivery is claimed.
   - If a verified stable provider/device event identity exists, it may support idempotent ingestion deduplication for that scope. `[PROPOSED]`
   - Otherwise, preserve every delivery with a local ID. `[PROPOSED]` / `[CONFIRMED]` no-loss preservation principle.
   - A content fingerprint may flag `POSSIBLE_DUPLICATE_CONTENT` only; it must not delete or silently merge distinct deliveries. `[CONFIRMED]`
4. A deterministic parser produces zero or more `parsed_transaction_evidence_id` records. The parser must not treat an unsupported or malformed message as a valid payment.
5. A possible operator transaction identity may be extracted. Under the baseline proposal:
   - `(receiving_wallet_id, operator, normalized_reference, normalization_algorithm_version)` is **only a possible-match hint**. `[PROPOSED]`
   - A canonical `operator_transaction_identity` exists only after authoritative per-scope uniqueness/non-reuse verification. `[PROPOSED]`
   - Missing, ambiguous, conflicting or unverified references remain non-canonical and require review. `[PROPOSED]`
   - No global assumption is made about whether operator references are unique or reusable. `[EXTERNAL VERIFICATION BLOCKER]`
6. Payer qualification rules apply:
   - Candidate matching by exact payer E.164 applies only to declared-payer candidates. `[CONFIRMED]`
   - A payer declaration alone is never payment proof. `[CONFIRMED]`
   - Third-party payer numbers are allowed when declared under the declaration rules. `[CONFIRMED]`
   - Declarations are attempt-scoped and append-only. `[CONFIRMED]`
   - A late declaration cannot retroactively qualify an earlier attempt. `[CONFIRMED]`
7. Evidence may produce a payment-match candidate tied to the relevant order/payment context. Candidate creation does not confirm payment or create a supplier order. `[CONFIRMED]` for no auto-confirm/no supplier order; candidate mechanics `PROPOSED`.
8. Candidate evaluation is performed through the command/evaluation model described in [03-domain-lifecycle-and-invariants.md](03-domain-lifecycle-and-invariants.md). Evaluation is deterministic and append-only and never confirms payment.

The parser is expected to handle Mobile Money formats only after they are verified against supported operators and message variants. The retained source does not contain a complete approved parser specification.

## Payment Review and Confirmation Flow

**Status:** `HUMAN_ONLY` is `CONFIRMED`; candidate evaluation, canonical consumption, projection integrity and review mechanics are `PROPOSED`; exact payment/order status enums remain partly open.

### Payment Instruction Activation and Meta Timestamp Boundary

- An instruction cycle is activated only after a successful Meta API response for its instruction message is persisted in the database. `[PROPOSED]`
- The outbound attempt records `send_attempted_at_utc` (when the backend attempts the send) and `meta_api_response_received_at_utc` (the backend-observed time the API response was received), plus `meta_message_id` when provided. `meta_api_response_received_at_utc` is not Meta's internal acceptance time and does not prove customer presentation, viewing or read status. `[PROPOSED]` / Meta semantics `[EXTERNAL VERIFICATION BLOCKER]`.
- Inbound Meta evidence separately records optional platform event timestamps `delivered_at_utc` and `read_at_utc` (when supplied and attributable) and backend webhook receipt timestamp `meta_webhook_received_at_utc`; these have distinct provenance from `meta_api_response_received_at_utc` and must not be collapsed. Webhook arrival order is not assumed identical to platform event occurrence order, and no unconditional ordering between API-response receipt and delivery/read webhook receipt is imposed without authoritative Meta documentation. Missing, ambiguous or contradictory timestamps preserve original evidence, do not prove customer presentation/viewing or top-up delivery, and route affected decisions conservatively. No delivery/read guarantee is inferred. `[PROPOSED]` / Meta semantics and event ordering `[EXTERNAL VERIFICATION BLOCKER]`.
- Transaction evidence whose transaction-time interval begins before the instruction-cycle activation timestamp, overlaps that timestamp, or has ambiguous timing requires manual review rather than automatic candidate confirmation. An interval wholly after activation may proceed under the other matching rules. `[PROPOSED]`

### Review and Confirmation

1. A candidate is available for review only when the required evidence and declaration conditions are satisfied under the current rules and the candidate projection integrity state is `CURRENT`. A `DRIFT` candidate projection blocks confirmation and other dependent candidate actions until audited rebuild/review. `[PROPOSED]` (F-12)
2. A `candidate_evaluation_command_id` requests evaluation of a defined candidate/order input snapshot. The material snapshot and immutable `input_snapshot_digest` include parsed evidence version, payment-attempt version, payer-declaration version, parser version, matching-policy and rule-set versions, material scope configuration, and canonical transaction verification ID/version/status. The deterministic `candidate_evaluation_id` is derived from that digest plus policy/rule versions. `[PROPOSED]` (F-13)
3. Evaluation produces an append-only evaluation record and may change candidate confirmability under the proposed rules. It never confirms payment by itself. A blocked evaluation must not silently supersede an undecided candidate. `[PROPOSED]`
4. An internal human operator reviews candidates and evidence. The human review surface is not a customer interface.
5. A human confirmation is permitted only under `HUMAN_ONLY` rules and must be immutable once recorded. `[PROPOSED]` mechanisms; `[CONFIRMED]` human-only authority.
6. **F-02 rule:** payment confirmation consumes one canonical `operator_transaction_identity` only after verifying that identity is `VERIFIED` and `NOT_ALREADY_CONSUMED`. Supporting SMS evidence rows (`sms_ingestion_event_id`, `parsed_transaction_evidence_id`) never independently authorize multiple confirmations. A second confirmation attempt for an already-consumed canonical identity is rejected with `CANONICAL_TRANSACTION_ALREADY_CONSUMED`. `[PROPOSED]`
7. Confirmation is transactional:
   - lock/validate the candidate, evidence, canonical identity and payment under the canonical lock order;
   - verify the canonical identity is `VERIFIED` and `NOT_ALREADY_CONSUMED`;
   - append the immutable human decision;
   - record the canonical identity consumption and the payment confirmation;
   - enqueue at most the required durable follow-up work (including the one supplier submission operation for the confirmed order) in the same transaction.
8. No external supplier HTTP request occurs in the confirmation transaction. `[PROPOSED]`
9. Ambiguous payments, missing/unverified references, conflicts and cases not meeting confirmation rules route to manual review rather than automatic confirmation. `[CONFIRMED]`
10. No automatic Mobile Money refund is triggered by rejection, ambiguity or duplicate suspicion. `[CONFIRMED]`
11. Payment status is independent from customer order status. A confirmed payment does not by itself make the order `Delivered`. `[CONFIRMED]`

## Supplier Submission and Reconciliation Flow

**Status:** all mechanisms in this section are `PROPOSED` unless marked otherwise; Shop2Topup behavior is `EXTERNAL VERIFICATION BLOCKER`. The prohibition on supplier orders before payment confirmation is `CONFIRMED`.

### Submission and Dispatch

1. A confirmed payment makes its order eligible for supplier submission work. **One `SupplierSubmission` exists per confirmed order.** An outbox job is created in the confirmation transaction or by an equivalent atomic durable step for the distinct supplier-submission business operation. `[PROPOSED]` (F-09)
   - **F-09 outbox identity and retry distinction:** re-execution of the same outbox business operation reuses its original job ID and operation identity. A newly authorized supplier dispatch attempt is a distinct business operation with its own deterministic operation identity and outbox job. Both remain linked to the same immutable `SupplierSubmission` and stable supplier request identity. A retry must never change the supplier key, client reference, canonical request body or digest. Job-handler retries never independently authorize a new supplier transmission; a new dispatch attempt is allowed only when the supplier dispatch and reconciliation rules explicitly permit it. `[PROPOSED]` (F-09)
2. Before any external call, the system establishes an immutable supplier request identity containing at least:
   - `supplier_submission_id`;
   - `supplier_idempotency_key`;
   - `client_order_reference`;
   - canonical request body;
   - `request_digest`.
   `[PROPOSED]`
3. Every dispatch attempt receives its own unique `supplier_dispatch_attempt_id`, `attempt_no` and `dispatch_token`. A retry must reuse the identical idempotency key, client order reference, canonical body and request digest. A mismatch is rejected before any HTTP request. `[PROPOSED]`
4. The attempt send-boundary states are separate from business outcome and are proposed as:
   - `RESERVED_NOT_AUTHORIZED`
   - `SEND_AUTHORIZED_TRANSMISSION_UNPROVEN`
   - `TRANSMISSION_COMMITTED_OR_POTENTIALLY_ISSUED`
   - `SUPPLIER_RECEIPT_CONFIRMED`
   - `CANCELLED_BEFORE_SEND`
   `[PROPOSED]`
5. **Pre-dispatch cancellation (F-10):**
   - An attempt may transition to a cancelled-before-send state only if it was never authorized to transmit. `REDISPATCH_CANCELLED_BEFORE_SEND` is strictly limited to never-authorized attempts.
   - An authorized order/submission-level cancellation may atomically cancel the queued supplier-dispatch outbox job and all never-authorized attempts only before any attempt has reached send authorization. It records actor, reason and immutable audit evidence.
   - Cancellation and dispatch authorization race under the approved transaction/locking rules; exactly one transition wins. If authorization wins, local cancellation cannot prove non-transmission and routes to conservative reconciliation/manual handling with no automatic Mobile Money refund.
   `[PROPOSED]`
6. Once an attempt is authorized or may have been transmitted, local cancellation, lease expiry, crash or a stale worker cannot establish that the external request was not sent. The attempt must be treated conservatively as unresolved/possibly issued. `[CONFIRMED]` principle; state handling `[PROPOSED]`
7. External HTTP is executed outside domain locks. Durable state records the attempt before/around the send boundary so recovery does not blindly resend. `[PROPOSED]`
8. Retries are allowed only under the policy for that operation and only using the identical immutable request identity. Re-executing the same supplier-dispatch outbox job reuses its job ID and operation identity and never itself creates a new dispatch attempt or changes the immutable request identity; a new dispatch attempt requires the explicit dispatch/reconciliation authorization rules. No blind retry is permitted when the outcome is unknown. `[CONFIRMED]` no-blind-retry / `[PROPOSED]` mechanism.
9. **F-01 — Path A retention and retry gate:** same-key idempotency can be used for automatic recovery only when the supplier's idempotency guarantee is verified for the exact account/environment, identical key/reference/body/digest, concurrent-request semantics and retention covering the **union** of all previously authorized unresolved attempts using that key and the proposed attempt. Define `t_last_possible_receipt` as the latest possible supplier receipt/processing time across every attempt in that union. A new same-key retry is prohibited if any previously authorized unresolved attempt has an unbounded `t_last_possible_receipt`. No worker, network, proxy or hosting lifetime bound is assumed. `[PROPOSED]` (RET-RETRY-GATE-1 / RET-RETRY-GATE-2)

### Outcome Dimensions

Supplier state must not be collapsed into a single status. Per-attempt results, external-order existence, duplicate risk and the primary submission projection/selection remain separate.

| Dimension | Proposed values/examples | Meaning |
|---|---|---|
| External order existence | e.g. `RECONCILED_EXISTS`, `RECONCILED_ABSENT` | Whether authoritative evidence establishes an external order for the order/submission context. |
| Per-attempt resolution | `UNRESOLVED`, `UNRESOLVED_MISSING_EXTERNAL_ORDER_ID`, `ACCEPTED_EXTERNAL_ORDER(EXT-ID)`, `REJECTED_DEFINITIVE`, `CANCELLED_BEFORE_SEND`, `INCIDENT_FLAGGED` | Outcome resolution of each dispatch attempt. |
| Duplicate-risk window | `OPEN`, `CLOSED` | Whether the system must still consider a late response or duplicate risk. Independent from the other dimensions. |
| Primary submission projection/selection | `PROVISIONAL` or an approved terminal selection derived from the complete attempt set and immutable evidence | Never derived from only one attempt; kept `PROVISIONAL` while any attempt is authorized/unresolved, duplicate risk is open or coverage is unsafe. |

`[PROPOSED]`

- `RECONCILED_EXISTS` does not imply every dispatch attempt is resolved. `[PROPOSED]`
- The primary submission projection is a derived projection over the **complete attempt set and immutable evidence**, not a per-attempt result. A per-attempt acceptance or rejection must not make the submission terminal while another attempt is authorized/unresolved, the late-response/supplier-processing window is open, or idempotency/retention coverage is not safely satisfied. `[PROPOSED]` (F-03)
- A late response or lookup can reopen duplicate risk even when a previous final selection existed. History is retained; prior final state is disputed, not deleted. `[PROPOSED]`

### Path A, Path B and Late Responses

**Path A** is available only when strong same-key supplier idempotency is verified for the exact account/environment, with identical request identity and concurrent-request semantics, and retention covering every authorized attempt in the union of previously authorized unresolved attempts and the proposed attempt. `[PROPOSED]`

**F-01 retention conditions:** Path A requires `t_ret_expiry > t_last_possible_receipt + P_max` for the union, unless indefinite/complete-lifetime retention or a verified supplier late-request rejection mechanism exists. `t_last_possible_receipt` is unbounded if any relevant attempt lacks a verified finite worker/network/provider receipt bound. Therefore:

- **RET-RETRY-GATE-1:** if a previously authorized unresolved attempt has an unbounded possible receipt, a new same-key retry attempt cannot be authorized.
- **RET-RETRY-GATE-2:** if the earlier attempt is resolved and all Path A requirements are met for the union of earlier resolved attempt(s) and the proposed new attempt with full retention coverage, the new attempt may proceed.
- Transmission before `t_ret_expiry` is not sufficient if supplier receipt/processing occurs after `t_ret_expiry`: retention-boundary coverage fails and no Path A retry is permitted.
- A late HTTP response arriving after `t_ret_expiry` within the approved late-response window may be recorded and reconciled when supplier receipt/processing was validly covered; no unsafe automatic assumption or blind retry follows from the response timing alone.
`[PROPOSED]` / `P_max`, supplier retention and late-response window are `EXTERNAL VERIFICATION BLOCKER` or `OWNER DECISION REQUIRED` as applicable.

**Path B** is the conservative fallback when Path A is unavailable or not proven. A late or uncertain response is recorded as `LATE_RESPONSE_EVIDENCE_RECORDED`, which can escalate to `DUPLICATE_RISK_ESCALATED` and then `MANUAL_RESOLUTION_REQUIRED`. No further dispatch occurs while duplicate risk is unresolved. `[PROPOSED]`

Routing rules for supplier evidence:

- An authoritative supplier event set includes `IDEMPOTENT_ACCEPTANCE_RECONCILED`. `[PROPOSED]`
- A `REJECTED_BY_SUPPLIER` result may permit evidence-only `RECONCILIATION_LOOKUP_RECORDED`. `[PROPOSED]`
- If a lookup returns `FOUND` after a definitive rejection, the system appends `MANUAL_ESCALATED` with `CONTRADICTORY_SUPPLIER_EVIDENCE` and `REJECTION_NOT_DEFINITIVE` to `MANUAL_RESOLUTION_REQUIRED`, retaining the original rejection as `CONTRADICTED`. `[PROPOSED]`
- `DUPLICATE_RISK_ESCALATED` requires another dispatch attempt that may have been transmitted. `[PROPOSED]`
- A verified Path A that covers same-order acceptance does not automatically create a duplicate incident. A distinct external order or a contradicted idempotency guarantee escalates to duplicate incident/manual review. `[PROPOSED]`
- **F-04:** an accepted or duplicate response without an external order ID remains unresolved as `UNRESOLVED_MISSING_EXTERNAL_ORDER_ID`. Never infer an external ID from that response alone. An authoritative lookup may resolve a specific attempt only when it identifies the attempt/key and supplies a non-null external order ID under valid applicable Path A conditions. Lookup absence/inconclusiveness remains unresolved; multiple or contradictory lookup results preserve evidence and route to manual/incident handling rather than selection by guess. `[PROPOSED]`
- **F-06:** routing from `RECONCILED_ABSENT` is deterministic. Preserve the earlier absence evidence. A late supplier response indicating acceptance records the contradiction and routes to `CONTRADICTORY_ACCEPTANCE_CONFIRMED`; an authoritative lookup that finds the order records the contradiction and routes to `RECONCILIATION_FOUND`. Such a transition is prohibited when another attempt could still be transmitted unless verified Path A conditions cover it; the evidence is preserved and the case escalates/remains unresolved instead of making an unsafe transition. `[PROPOSED]`
- **F-12:** supplier primary state is a derived projection over the complete attempt set and immutable evidence with `ProjectionIntegrityState = CURRENT | DRIFT`. Drift blocks dependent dispatch authorization/resolution actions and is resolved only by audited rebuild from immutable legal history; rebuild must not send supplier requests, fabricate evidence or delete history. `[PROPOSED]`

## Delivery and Customer Notification Flow

**Status:** customer-status labels and delivery-authority rules are `CONFIRMED`; append-only order-lifecycle events and outbound messaging mechanics are `PROPOSED`; Meta capabilities are `EXTERNAL VERIFICATION BLOCKER`; the `Refused` trigger and `Delivered` evidence standard are `OWNER DECISION REQUIRED`.

1. Supplier acceptance, receipt or processing updates are supplier-side evidence only. They do not by themselves prove customer delivery. `[CONFIRMED]`
2. **Order lifecycle (F-05):** order lifecycle changes are recorded as append-only events (for example `order_lifecycle_events`) with immutable actor/command/evidence references. The customer-visible status is a derived projection with exact labels `Refused`, `In progress` and `Delivered`. Corrections append new events; prior events/evidence are never overwritten. `[PROPOSED]` mechanics; exact labels `[CONFIRMED]`. The order customer-status projection has deterministic `ProjectionIntegrityState = CURRENT | DRIFT` (F-12). While `DRIFT`, projection advancement, projection-dependent customer-status notifications and actions relying on the projected status are blocked until audited `REBUILD_ORDER_STATUS_PROJECTION` replays immutable order-lifecycle events and linked evidence, appends audit history and preserves prior events/decisions; rebuild never invents a `Refused` trigger or delivery-verification policy. `[PROPOSED]`
3. `Delivered` requires an authorized verification command referencing recorded authoritative delivery evidence. The command and its evidence reference form part of the append-only lifecycle history; evidence without the authorized command or supplier acceptance alone is insufficient. Underlying rule that `Delivered` requires authoritative delivery evidence `[CONFIRMED]`; command/history mechanics `[PROPOSED]`; delivery-evidence standard and authorization roles `OWNER DECISION REQUIRED`.
4. The customer-visible statuses are exactly `Refused`, `In progress` and `Delivered`. Payment status is stored and displayed/used separately. `[CONFIRMED]`
5. The `Refused` trigger and the exact mapping of internal stages to `In progress` remain undefined. **F-05** requires owner definition before implementation; this draft does not invent a `Refused` trigger. `[OWNER DECISION REQUIRED]`
6. Customer notifications are generated as logical `send_intent_id` records. The rendered `client_message_key` is a message revision key only, not the logical business identity. `[PROPOSED]`
7. If an outbound send has unresolved outcome (`SEND_OUTCOME_UNKNOWN`), changing the rendered message revision/client_message_key cannot bypass the unresolved send intent. Attempting to do so must be rejected as `SEND_INTENT_UNRESOLVED_VERSION_BYPASS`. The previous attempt is preserved. `[PROPOSED]`
8. A new send intent is created only when explicitly authorized under the rules in the retained decision register: human authorization where required, linkage to the original business operation, audit recording and compliance with separate-send rules. Meta idempotency/lookup/delivery/read guarantees are not assumed. `[PROPOSED]` / `[EXTERNAL VERIFICATION BLOCKER]`
9. **F-14 proposed local boundary and timestamps:** a send intent remains pending/pre-send until a durable send authorization is committed. Before that commit, the rendered revision/`client_message_key` may be changed or the pending send cancelled only under approved authorization/audit rules. After the durable authorization commit, or once transmission may have occurred, revision/cancellation is rejected and cannot bypass `SEND_OUTCOME_UNKNOWN`; the previous attempt is preserved. Each outbound attempt records `send_attempted_at_utc` (backend time the send attempt began), `meta_api_response_received_at_utc` (backend-observed API response receipt; not Meta internal acceptance time) and `meta_message_id` when provided. Inbound Meta evidence separately records optional platform event timestamps `delivered_at_utc` and `read_at_utc` (when supplied and attributable) and backend webhook receipt timestamp `meta_webhook_received_at_utc`; these have distinct provenance and must not be collapsed. Webhook arrival order is not assumed identical to platform event occurrence order, and no unconditional ordering constraint is imposed between backend API-response receipt and delivery/read webhook receipt unless authoritative Meta documentation establishes it. Missing, ambiguous or contradictory timestamps preserve original evidence, do not prove customer presentation/viewing or top-up delivery, and route affected decisions conservatively. A successful API response must be persisted before the corresponding instruction cycle becomes active. Transaction-time intervals beginning before, overlapping or ambiguously related to that activation timestamp require manual review. Whether Meta supports a matching edit/cancel boundary is `EXTERNAL VERIFICATION BLOCKER`; the internal boundary must be approved before implementation. `[PROPOSED]` / Meta event-ordering semantics `EXTERNAL VERIFICATION BLOCKER`.
10. Inbound Meta delivery/read events are processed with the same no-exactly-once and evidence-preservation principles as other webhooks. Missing delivery/read events are not inferred as success or failure. `[PROPOSED]` / Meta event semantics `[EXTERNAL VERIFICATION BLOCKER]`.

## Scheduled Operations and Health Checks

**Status:** `PROPOSED`; scheduling and runtime guarantees are `EXTERNAL VERIFICATION BLOCKER`.

Scheduled operations may include:

- triggering outbox draining/recovery when no continuous worker is verified;
- supplier reconciliation/lookup only where a verified authoritative lookup capability exists;
- checking unresolved dispatch attempts and duplicate-risk windows;
- projection drift checks and audited rebuild triggers;
- health/readiness checks and alerting.

Rules:

- A scheduler run is an idempotent trigger, not a source of exactly-once execution. `[PROPOSED]`
- Missing a scheduled run must not lose durable domain state or outbox jobs; correctness depends on persisted work, not scheduler reliability. `[PROPOSED]`
- Scheduler timeouts/retries may duplicate triggers; handlers must be idempotent within the limits of external operations. `[PROPOSED]`
- A stale or resumed worker cannot cancel an authorized supplier request or erase unresolved send outcomes. `[CONFIRMED]` principle.
- Health checks must not mutate business state or transmit external supplier requests. `[PROPOSED]`
- Reconciliation/cancellation/delivery checks are subject to the same proposal statuses and owner decisions as their primary flows.

## Related Documents

- Lifecycle rules, states and invariants: [03-domain-lifecycle-and-invariants.md](03-domain-lifecycle-and-invariants.md)
- Transaction, lock, outbox and projection rules: [04-data-model-and-concurrency.md](04-data-model-and-concurrency.md)
- Integrations, verification requirements and blockers: [05-integrations-and-external-blockers.md](05-integrations-and-external-blockers.md)
- Findings F-01–F-14 and decisions: [06-decisions-and-roadmap.md](06-decisions-and-roadmap.md)
