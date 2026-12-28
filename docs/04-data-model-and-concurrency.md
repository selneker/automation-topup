# 04 — Data Model and Concurrency

This document is a logical and proposed physical data-model draft. It is not a schema, migration plan or DDL approval. PostgreSQL is the system of record `[CONFIRMED]`; the mappings, constraints and mechanics below are `PROPOSED` unless marked otherwise.

## Source Gap and the Withdrawn 12-Table Count

The retained context records that an earlier draft described a 12-table model, but the complete original table list and DDL are not present in retained source. The model has since gained additional identities and evidence/attempt concepts (for example canonical operator transaction identity, candidate evaluations, Meta send intents, dispatch attempts, supplier evidence and outbox jobs).

Consequences:

- The old "12 tables" count is withdrawn and is not repeated as a requirement.
- The mapping below is a proposed logical-to-physical reconciliation for **F-11**; it is not a final table count.
- A conceptual entity does not automatically require its own table. Several append-only audit entities may share an event table or be embedded in an aggregate's append-only event stream if uniqueness, constraints, replay and audit requirements remain satisfied.
- Final physical consolidation and table count require review and approval together with the rest of the proposal.

## Modelling Principles

1. **PostgreSQL is authoritative.** Derived projections and UI/notification state never replace domain records or immutable evidence. `[PROPOSED]`
2. **Evidence and audit records are append-only.** Corrections append new records; prior evidence is not overwritten. `[PROPOSED]`
3. **Business identity is separate from delivery/attempt identity.** SMS event IDs, parsed evidence IDs, canonical operator transaction identities, purchase intent IDs, supplier submission IDs, dispatch attempt IDs, Meta send intents and rendered message keys have distinct roles. `[PROPOSED]`
4. **External side effects are not exactly-once.** Local uniqueness can prevent duplicate *database* records, not revoke an already-authorized external request. `[CONFIRMED]`
5. **Canonical uniqueness is scoped and verified.** Operator transaction identity uniqueness depends on externally verified per-wallet/operator scope and normalization rules. `[EXTERNAL VERIFICATION BLOCKER]`
6. **No unnecessary infrastructure.** The current proposal uses PostgreSQL-backed durable jobs and no Redis/Celery. `[PROPOSED]`

## Logical Entities and Relationships

| Logical entity | Purpose | Key relationships / notes |
|---|---|---|
| Messenger inbound event/delivery | Preserve Page webhook deliveries and local/platform event identity. | May trigger conversation/intent handling. No customer account entity. |
| Messenger customer/conversation reference | Associate a Page-scoped Messenger participant/thread with intents, orders and notifications. | Not a customer account; exact storage is not fixed. |
| Product/offer | Shop2Topup catalogue item cached in PostgreSQL and presented to the customer. | `CONFIRMED` design (sync/cache); exact product scope and API contract open/blocked. |
| Catalogue sync state and pricing/margin data | Sync/cache state, editable global default margin and absolute per-product selling-price overrides. | `CONFIRMED` design: override removal restores default-margin pricing. Exact currency/rounding/quantity/formula details open. |
| Receiving wallet | Mobile Money receiving destination/enrollment used for payment instructions and reference scopes. | Referenced by `receiving_wallet_id`; enrollment and operator coverage are `EXTERNAL VERIFICATION BLOCKER`. |
| Purchase intent | Server-side purchase flow state and confirmation binding. | At most one order may reference an intent (`orders.purchase_intent_id` unique). |
| Purchase confirmation/challenge | Scoped confirmation identity, challenge and offered-terms snapshot for an intent. | Bound to the intent and exact terms snapshot; stale/expired terms cannot create an order (F-07). |
| Order | The customer purchase and its internal/customer lifecycle. | Created only from a consumed, validated intent; supplier order only after payment confirmation. |
| Order lifecycle event | Append-only event capturing order state/status/verification decisions and evidence references. | Drives the rebuildable customer-status projection; corrections append. |
| Customer status projection | Derived customer-visible status (`Refused`, `In progress`, `Delivered`) from order lifecycle events. | Separate from payment status; `Delivered` requires authorized verification command + recorded evidence; deterministic `CURRENT \| DRIFT` integrity rebuilt only from immutable events/evidence via `REBUILD_ORDER_STATUS_PROJECTION`. |
| Payment | Payment record and status, separate from order/customer status. | Confirmed payment consumes one canonical operator transaction identity (F-02). |
| Payment attempt | One attempt to collect/qualify payment for an order. | Scoped payer declarations; evidence/candidates associate to payment context. |
| Instruction cycle | Payment instruction context/cycle for an attempt. | Exact fields and multiplicity are not fixed in retained source. |
| Payer declaration | Attempt-scoped declared payer E.164 entries. | Append-only; late entries non-retroactive; never proof alone. |
| SMS ingestion event | Raw inbound SMS delivery identity and content. | Local `sms_ingestion_event_id`; optional verified provider ID; never dedupe by content digest only. |
| Parsed transaction evidence | Deterministic parse output. | Derived from one ingestion event; not proof of payment by itself. |
| Operator transaction identity | Possible and verified canonical operator transaction identity with verification state/scope. | Canonical identity supports payment consumption; possible match key is only a hint. |
| Payment match candidate | Candidate association of evidence to payment context. | Never confirms payment or creates a supplier order; may be evaluated and decided by a human. |
| Candidate evaluation command | One requested candidate evaluation operation. | Identified by `candidate_evaluation_command_id`; payload conflict detection. |
| Candidate evaluation | Deterministic append-only evaluation result. | `candidate_evaluation_id` derived from immutable `input_snapshot_digest` plus policy/rule versions. |
| Human payment decision | Immutable human review/confirmation/rejection decision. | Under `HUMAN_ONLY`; auditable; never overwritten. |
| Supplier submission | Immutable supplier request identity for an order. | One per confirmed order; one immutable key/reference/body/digest; retries and any authorized new dispatch attempt reuse it. |
| Supplier dispatch attempt | One distinct attempt to transmit a supplier submission. | Unique attempt ID/no/token; send-boundary state; per-attempt resolution. |
| Supplier evidence event / observation | Supplier receipt, lookup result, late response, contradiction, escalation or manual event. | Append-only; drives separate outcome dimensions and projection. |
| Supplier duplicate incident | Tracks duplicate-risk escalation/closure for a submission. | Separate from per-attempt resolution and primary projection; history retained. |
| Supplier verification record | Capability/evidence record for idempotency, retention, lookup or other supplier behavior. | Append-only evidence; does not make unverified capability available. |
| Meta outbound send intent | Stable logical intent to send a Messenger message. | `send_intent_id`; rendered `client_message_key` is only a revision. |
| Meta send attempt/delivery evidence | Attempt(s), `send_attempted_at_utc`, `meta_api_response_received_at_utc`, `meta_message_id` and linked inbound platform evidence. | `send_attempted_at_utc` is backend send-attempt time; response timestamp is backend-observed API response receipt, not Meta internal acceptance; no delivery/read guarantee inferred. |
| Meta delivery/read evidence | Inbound platform evidence with optional platform event timestamps `delivered_at_utc`/`read_at_utc` and backend receipt timestamp `meta_webhook_received_at_utc`. | Append-only; platform event time distinct from backend webhook receipt time and from API-response receipt; missing/ambiguous/contradictory timestamps preserve evidence and do not prove presentation/viewing or top-up delivery. |
| Outbox job | Durable deterministic job for one distinct business operation. | Re-execution reuses original job ID/operation identity; not one mutable retry container; a newly authorized supplier dispatch attempt is a distinct operation with its own job; separate from other operations. |
| Admin/operator command record | Authorized administrative/operator command and immutable actor/reason/result audit. | Includes cancellation, delivery verification and audited projection rebuild commands (`REBUILD_CANDIDATE_PROJECTION`, supplier equivalent, `REBUILD_ORDER_STATUS_PROJECTION`). |
| Projection/rebuild audit event | Drift report and audited projection rebuild record for candidate, supplier and order customer-status projections. | Append-only; local rebuild only; no supplier/Meta side effects. |

### Relationship Rules and Cardinalities

The following are proposed logical cardinalities; exact foreign keys are part of the physical mapping review.

- `purchase_intents` 1 → 0..1 `orders`; enforced by unique `orders.purchase_intent_id`. `[PROPOSED]`
- One consumed intent creates at most one order; repeated confirmation has no order-creating effect. `[PROPOSED]`
- An order is associated with payment records/attempts; the lock order names `payments → payment_attempts → instruction_cycles`. Exact multiplicity of payments/attempts per order is not fully fixed in retained source and must be confirmed in the schema review. `[PROPOSED]`
- A payment attempt has zero or more instruction cycles over its lifetime; final cardinality is open. `[PROPOSED]`
- Payer declarations belong to one payment attempt and are append-only. `[PROPOSED]`
- A parsed evidence row belongs to one SMS ingestion event; an ingestion event may yield zero or more parsed evidence rows. `[PROPOSED]`
- Multiple parsed evidence/ingestion rows may refer to the same canonical operator transaction identity. Consumption uniqueness is on the canonical identity, not on the raw event/evidence ID. `[PROPOSED]` (F-02)
- A candidate links evidence to payment context; exact allowed number of candidates per evidence/attempt is not fixed in retained source. Multiple historical candidates/evaluations are preserved. `[PROPOSED]`
- Candidate evaluations are append-only children of a candidate/immutable input snapshot. `[PROPOSED]`
- Human decisions attach to a candidate and are immutable; superseded candidates remain. `[PROPOSED]`
- **One `SupplierSubmission` exists per confirmed order.** A submission has one or more dispatch attempts; the submission is not recreated or overwritten to represent later attempts. `[PROPOSED]` (F-09)
- A dispatch attempt has append-only supplier evidence events and exactly one current send-boundary state. `[PROPOSED]`
- A supplier submission has a derived primary projection over its complete attempt set; per-attempt results, external-order existence, duplicate risk and primary selection remain separate. Duplicate incidents are separately tracked records. `[PROPOSED]` (F-03/F-11)
- A Meta send intent has one or more send attempts/evidence events; rendered revisions do not create a new logical intent. `[PROPOSED]`
- Each distinct business operation (for example a newly authorized supplier dispatch attempt, a specific lookup, a specific reconciliation or a specific outbound notification) has its own deterministic outbox job keyed by operation identity. Re-execution of the same outbox business operation reuses its original job ID and operation identity; retries do not create a new business operation. A newly authorized supplier dispatch attempt is a distinct business operation with its own deterministic operation identity and outbox job; both remain linked to the same immutable `SupplierSubmission` and stable supplier request identity. A retry never changes key/reference/body/digest, and job-handler retries never independently authorize a new supplier transmission; a new dispatch attempt requires explicit permission under supplier dispatch/reconciliation rules. One mutable job is not reused as a retry container for different operations. `[PROPOSED]` (F-09)

## Proposed Logical-to-Physical Placement Map (F-11)

The map below is a **candidate placement proposal**, not an approved schema or a table count. Every named logical identity or record is assigned a placement type: `column`, `constrained link row`, `append-only event payload`, or `separate table`. Several append-only payloads may share one physical event store if identity, uniqueness, replay, audit and access constraints remain satisfied; no concept is forced into its own table merely for naming symmetry. Final consolidation requires approval.

| Logical identity / record | Placement type | Proposed physical anchor/representation | Notes |
|---|---|---|---|
| Admin/operator command record (`admin_command_id`, actor, reason, result) | `separate table` | `admin_command_records` (immutable command/request/audit fields; optional mutable processing receipt/status columns are non-audit and must not rewrite them) | Covers cancellation commands, delivery verification commands (`VERIFY_ORDER_DELIVERY` candidate) and audited rebuild commands (`REBUILD_CANDIDATE_PROJECTION`, supplier equivalent, `REBUILD_ORDER_STATUS_PROJECTION`). |
| Product/offer catalogue cache | `separate table` | `catalog_offers` | Synced from Shop2Topup and cached; exact fields/API pending external verification. |
| Catalogue synchronization state/version | `separate table` | `catalog_sync_state` | Tracks sync run/watermark/result; not a claim of verified supplier API. |
| Editable global default margin | `column` (configuration row) | `pricing_configuration.default_margin` + version | Mutable configuration root with audit/version; exact formula open. |
| Absolute per-product selling-price override | `constrained link row` | `product_price_overrides` (unique product/offer link + absolute override price/version) | Removing the override restores default-margin pricing. |
| Offered-terms snapshot and digest | `column` | `purchase_confirmation_challenges.offered_terms_snapshot` and `offered_terms_digest` | Includes material catalogue/price/margin/override/availability/cost terms; validated at confirmation (F-07). |
| Receiving wallet | `separate table` | `receiving_wallets` | Enrollment and operator semantics unverified. |
| Purchase intent | `separate table` | `purchase_intents` | Server-side identity, consumption state. |
| Purchase confirmation/challenge | `separate table` | `purchase_confirmation_challenges` | `purchase_confirmation_id`, challenge, terms snapshot, expiry policy fields pending F-07. |
| Order identity and internal state | `separate table` | `orders` | Unique `purchase_intent_id`; internal lifecycle fields pending F-05. |
| Order lifecycle event | `append-only event payload` | `order_lifecycle_events` (or shared append-only event store with stream type/event_seq) | Captures lifecycle/correction/verification commands and evidence references. |
| Customer-status projection | `column` | `orders.customer_status`, `status_projection_event_seq`, `status_projection_version`, `status_projection_hash`, `status_projection_integrity_state` | Derived from immutable order lifecycle events and linked evidence; deterministic `CURRENT \| DRIFT`; rebuilt via audited `REBUILD_ORDER_STATUS_PROJECTION`; exact labels `Refused`/`In progress`/`Delivered`; never payment status. |
| Payment identity/status | `separate table` | `payments` | Separate from order/customer status. |
| Payment attempt | `separate table` | `payment_attempts` | Attempt-scoped context and declarations. |
| Instruction cycle | `separate table` | `instruction_cycles` | Includes activation state/timestamp set only after persisted successful Meta response; exact fields open. |
| Payer declaration | `append-only event payload` | `payer_declarations` rows (or shared payment evidence event store) | Attempt-scoped; late declarations non-retroactive. |
| Messenger inbound event/delivery | `separate table` | `messenger_inbound_events` | Raw deliveries, local ID always; verified platform ID unique only when verified. |
| Messenger conversation/participant reference | `column` | `page_scoped_participant_ref` / `thread_ref` on relevant intent/order/outbound records | No customer-account table; platform-scoped reference only. |
| SMS ingestion event (`sms_ingestion_event_id`) | `separate table` | `sms_ingestion_events` | Raw inbound preservation; local ID; no content-only dedupe. |
| Android/provider event identity and delivery metadata | `column` | `sms_ingestion_events.provider_event_id`, `device_event_id`, receipt/transport metadata columns | Unique constraint only for verified IDs/scopes; transport metadata does not prove delivery guarantees. |
| Parsed transaction evidence (`parsed_transaction_evidence_id`) | `append-only event payload` | `parsed_transaction_evidence` rows (or shared evidence event store) | Deterministic parse output and parser version/context. |
| Possible operator transaction identity hint | `column` | `parsed_transaction_evidence.normalized_reference`, `normalization_algorithm_version`, `possible_scope` | Hint only; not canonical authority. |
| Canonical `operator_transaction_identity` | `separate table` | `operator_transaction_identities` | Verified scope/state/version, `VERIFIED`/`NOT_ALREADY_CONSUMED` check, consumption reference. |
| Operator transaction verification evidence/event | `append-only event payload` | `operator_transaction_verification_events` (or shared verification/audit event store) | Append-only verification/revocation/contradiction history; prior state preserved. |
| Payment match candidate | `separate table` | `payment_match_candidates` | Mutable candidate state/current projection plus history links. |
| Candidate evaluation command receipt | `column` | `candidate_evaluations.candidate_evaluation_command_id` (unique) + `command_payload_digest` | Unique receipt/conflict comparison without forcing a separate table; same payload replays, changed payload conflicts. |
| Candidate evaluation | `append-only event payload` | `candidate_evaluations` (or shared evaluation event store) | Deterministic, immutable `candidate_evaluation_id`, snapshot digest/version refs. |
| CandidateProjection / integrity state | `column` | `payment_match_candidates.confirmability_state`, `projection_version`, `projection_hash`, `projection_integrity_state` | `CURRENT \| DRIFT`; drift blocks dependent actions; rebuildable. |
| Human payment decision | `append-only event payload` | `human_payment_decisions` (or shared payment audit event store) | Immutable human actor/time/reason/evidence reference. |
| Supplier submission and immutable request identity | `separate table` | `supplier_submissions` | One per confirmed order; immutable key/reference/body/digest. |
| Supplier primary submission projection | `column` | `supplier_submissions.primary_projection_state`, `projection_version`, `projection_hash`, `projection_integrity_state` | Derived from complete attempt set/immutable evidence; `PROVISIONAL` while unresolved/risky; `CURRENT \| DRIFT`. |
| Supplier dispatch attempt | `separate table` | `supplier_dispatch_attempts` | Unique attempt ID/no/token; current send-boundary state and per-attempt resolution. |
| Supplier send-boundary transition event | `append-only event payload` | `supplier_send_boundary_events` (or shared supplier event store) | Append-only history of authorization/transmission/receipt/cancellation states. |
| Supplier observation/evidence event | `append-only event payload` | `supplier_evidence_events` with observation kind (receipt, lookup, late response, contradiction, escalation) | Includes supplier receipt, lookup results, late responses and manual notes; never overwritten. |
| Supplier duplicate incident | `separate table` | `supplier_duplicate_incidents` | Mutable incident/closure/owner status; incident history remains in append-only supplier events; no early terminal projection. |
| Supplier verification record/evidence | `append-only event payload` | `supplier_verification_records` / shared verification event store | Capability evidence, scope/environment, verification status/limits; unverified capabilities remain blockers. |
| Delivery evidence and authorized delivery verification command reference | `append-only event payload` | Authoritative delivery evidence stored in `order_lifecycle_events`/shared evidence store referenced by the authorized command record | Evidence standard pending OD-03; command actor/authorization in `admin_command_records`; contradiction appends review event. |
| Meta outbound send intent | `separate table` | `meta_send_intents` | Stable `send_intent_id`; rendered revision separate. |
| Meta send attempt | `separate table` | `meta_send_attempts` | Columns include `send_attempted_at_utc`, `meta_api_response_received_at_utc`, `meta_message_id`, boundary/outcome state. |
| Meta delivery/read evidence and optional timestamps | `append-only event payload` | `meta_delivery_evidence` rows (or shared inbound Meta evidence store) with optional `delivered_at_utc`/`read_at_utc`, `meta_webhook_received_at_utc`, raw inbound reference | Platform event timestamps distinct from backend webhook receipt and API-response receipt; missing/ambiguous/contradictory timestamps preserve raw evidence, no inferred presentation/viewing or top-up delivery guarantees. |
| Outbox job | `separate table` | `outbox_jobs` | One row per distinct deterministic business operation; no mutable retry container for unrelated operations. |
| Outbox execution/error history | `append-only event payload` | `outbox_job_executions` rows (or shared job audit event store) | Immutable attempt/error/outcome metadata; supports restart without blind resend. |
| Projection drift/rebuild audit event | `append-only event payload` | `projection_audit_events` (or shared audit event store) | Covers candidate, supplier and order customer-status projections, scope, actor, before/after versions/hashes, command reference. |
| Durable job/outbox metadata | `column` (on job row) | `outbox_jobs.claim_state`, lease/fence, timestamps, operation identity/type | Claim locks only outbox row; no long domain lock. |

### Entities Explicitly Not Turned Into Assumed Tables

- There is no customer-account table in the current scope; Messenger participants are platform-scoped references only. `[CONFIRMED]` no customer accounts.
- Candidate evaluation command receipts, customer-status projections, supplier primary projections and rebuild audit need not each become a mandatory separate table; the proposed placements above use columns or shared append-only payloads where constraints/replay remain clear.
- No fixed table count is asserted. The earlier 12-table count remains withdrawn until a complete original DDL/list is supplied and the mapping is approved. `[PROPOSED]` (F-11)
- There is no global deduplication service or external broker table in the current proposal. `[PROPOSED]`

## Required Uniqueness and Integrity Constraints

| ID | Constraint / rule | Proposed enforcement | Status |
|---|---|---|---|
| UC-01 | `orders.purchase_intent_id` is unique; an intent cannot create two orders. | Unique constraint/index + atomic conditional intent consumption in the same transaction. | `PROPOSED` |
| UC-02 | A purchase intent is consumed once; competing confirmations result in one committed order. | Conditional update/lock on intent; handle unique conflict without retry that creates another order. | `PROPOSED` |
| UC-03 | Each local SMS ingestion event has a unique `sms_ingestion_event_id`. | Primary key. | `PROPOSED` |
| UC-04 | A verified stable provider/device SMS event ID, if one exists, is unique within its verified scope. | Partial unique constraint only for verified IDs; do not apply to inferred/content IDs. | `PROPOSED` / scope `EXTERNAL VERIFICATION BLOCKER` |
| UC-05 | A content fingerprint is never a deduplication uniqueness key. | Non-unique index/flag `POSSIBLE_DUPLICATE_CONTENT` only. | `CONFIRMED` principle / `PROPOSED` schema |
| UC-06 | Each Messenger inbound event has local identity; verified stable platform event ID unique only when verified. | Local PK plus optional scoped unique constraint. | `PROPOSED` |
| UC-07 | A canonical operator transaction identity is unique only within the **verified** operator/wallet/scope key. | Partial unique constraint on canonical key where verification state is verified; exact key columns await external verification. Non-canonical references are not promoted by this constraint. | `PROPOSED` + `EXTERNAL VERIFICATION BLOCKER` |
| UC-08 | Confirmation requires the canonical transaction identity to be `VERIFIED` and `NOT_ALREADY_CONSUMED`; one canonical identity is consumed by at most one confirmed payment. | Row-level conditional consumption on canonical identity checking verification status `VERIFIED` and consumption status `NOT_ALREADY_CONSUMED`, plus unique constraint on the consumption reference; failure on consumed returns `CANONICAL_TRANSACTION_ALREADY_CONSUMED`; non-verification rejects/blocks confirmation. | `PROPOSED` (F-02) |
| UC-09 | Multiple raw events/evidence rows for the same transaction cannot independently authorize multiple confirmations. | Consumption uniqueness is on verified canonical identity (UC-08), never on `sms_ingestion_event_id` or `parsed_transaction_evidence_id`. | `PROPOSED` (F-02) |
| UC-10 | Payer declarations are append-only; late declarations remain recorded but non-retroactive. | Append-only permissions/logic; no update/delete path; attempt scope and recorded time. | `PROPOSED` |
| UC-11 | Candidate evaluations are immutable and deterministic. | Unique deterministic `candidate_evaluation_id`; unique `candidate_evaluation_command_id` with command payload digest conflict check; conflict returns `CANDIDATE_EVALUATION_COMMAND_CONFLICT`. Snapshot digest covers parsed evidence version, payment-attempt version, payer-declaration version, parser version, matching-policy/rule-set versions, material scope configuration and canonical transaction verification ID/version/status. | `PROPOSED` (F-13) |
| UC-12 | Only undecided candidates may be superseded; blocked evaluation cannot silently supersede. | Conditional candidate transition with expected state/version; append-only evaluations; blocked outcome recorded without supersession/consumption/confirmability. | `PROPOSED` (F-13) |
| UC-13 | Human payment decisions are immutable. | Append-only table/event; no update/delete; decision references immutable evaluation/evidence snapshot. | `PROPOSED` |
| UC-14 | Supplier submission request identity is immutable and there is one `SupplierSubmission` per confirmed order. | Primary key `supplier_submission_id`; unique confirmed-order link; unique immutable request identity scoped to supplier account/environment; protection against changing key/reference/body/digest. Exact idempotency-key scope awaits supplier verification. | `PROPOSED` (F-09) + `EXTERNAL VERIFICATION BLOCKER` |
| UC-15 | Each supplier dispatch attempt has unique identity. | PK `supplier_dispatch_attempt_id`; unique `(supplier_submission_id, attempt_no)`; unique `dispatch_token`. | `PROPOSED` |
| UC-16 | An attempt has one valid send-boundary state; attempt cancellation/redispatch-cancel only from never-authorized state. | Conditional state-transition updates with expected state; no transition from authorized/possibly-issued state to cancelled; append-only transition history. | `PROPOSED` (F-10) |
| UC-17 | Supplier external-order existence, per-attempt resolution, duplicate risk and primary selection are independent; primary projection derives from complete attempt set and stays `PROVISIONAL` while any attempt is authorized/unresolved, another could transmit, window is open or coverage is unsafe. | Separate columns/records; deterministic projection function over full attempt set/evidence; conditional state update; never derive terminal state from one attempt; recomputation/tests. | `PROPOSED` (F-03) |
| UC-18 | Outbox has a durable deterministic identity per distinct business operation; re-execution vs new authorized dispatch attempt is distinguished. | Unique business-operation identity (operation type + stable operation key); re-execution of same operation reuses original job ID/identity; a newly authorized supplier dispatch attempt is a distinct operation with its own deterministic identity/job linked to the same immutable `SupplierSubmission`/request identity; retries do not create a new operation or change key/reference/body/digest; job-handler retries never authorize new transmission; no single mutable job acts as a retry container for different operations. | `PROPOSED` (F-09) |
| UC-19 | Meta logical send intent identity is stable; rendered revisions do not create a bypass; instruction activation/timestamps are explicit. | PK `send_intent_id`; rendered `client_message_key` scoped to intent/version; unresolved-outcome guard rejects version bypass with `SEND_INTENT_UNRESOLVED_VERSION_BYPASS`; attempt timestamps stored; instruction cycle activation only after persisted successful response. | `PROPOSED` (F-14) |
| UC-20 | Authoritative event ordering is unique per stream. | Unique `(stream_type, stream_id, event_seq)`; monotonic allocation serialized under owning aggregate lock or equivalent strictly ordered mechanism; projections apply in order. | `PROPOSED` (F-08) |
| UC-21 | Duplicate-risk/projection state cannot be made final while any attempt is authorized/unresolved, another may transmit or window is open. | Conditional projection/state update; derived state recomputation; invariant checks/tests. | `PROPOSED` (F-03) |
| UC-22 | Candidate, supplier and order customer-status projection integrity states are deterministic `CURRENT \| DRIFT`, with audited rebuild. | Stored projection version/hash plus integrity state; drift check compares deterministic replay with stored values; drift blocks dependent actions; audited rebuild commands replay immutable history and append audit (`REBUILD_CANDIDATE_PROJECTION`, supplier equivalent and `REBUILD_ORDER_STATUS_PROJECTION`). | `PROPOSED` (F-12) |
| UC-23 | Submission/order-level pre-dispatch cancellation atomically cancels queued supplier-dispatch job and never-authorized attempts only before any attempt reaches send authorization; actor/reason/audit recorded. | Conditional transaction locking submission/attempts/job in canonical order; cancellation vs send-authorization race permits exactly one winner; if authorization wins, route conservative/manual, no automatic refund. | `PROPOSED` (F-10) |
| UC-24 | Offered-terms snapshot validation prevents an order under stale/expired terms. | Confirmation transaction validates snapshot against current catalogue/price/margin/override/availability/cost versions; stale/expired rejects order and requires re-quotation/new challenge where applicable; no invented expiry duration. | `PROPOSED` (F-07) |
| UC-25 | Order lifecycle history is append-only; customer status projection uses only exact labels; `Delivered` requires authorized verification command referencing recorded authoritative delivery evidence. | Append-only `order_lifecycle_events`; derived status columns; command record + evidence ref; correction/review appends on late contradiction; no automatic refund. | `PROPOSED` (F-05) |
| UC-26 | Meta timestamp semantics and instruction activation boundary are enforced. | `send_attempted_at_utc` and nullable backend-observed `meta_api_response_received_at_utc` stored/validated for same-attempt local ordering; instruction cycle activation only after successful response persistence; optional platform event timestamps `delivered_at_utc`/`read_at_utc` stored on inbound evidence separately from `meta_webhook_received_at_utc`; no unconditional cross-channel ordering or inferred presentation/viewing/delivery; missing/ambiguous/contradictory timestamps preserve evidence and route conservatively. | `PROPOSED` (F-14) |
| UC-27 | Catalogue synchronization never holds catalogue/margin locks while acquiring order/payment/supplier locks. | Separate short catalogue/margin sync transaction with isolated lock scope; ordering rule and instrumentation/no-nested-domain-lock check. | `PROPOSED` (F-08) |
| UC-28 | Order customer-status projection integrity is deterministic `CURRENT \| DRIFT`; audited `REBUILD_ORDER_STATUS_PROJECTION` rebuilds only from immutable lifecycle events and linked evidence. | Stored version/hash/integrity state on `orders`; replay comparison; while `DRIFT`, projection advancement, projection-dependent customer-status notifications and actions relying on projected status are blocked; rebuild appends audit record, preserves prior events/decisions, makes no external calls and invents no `Refused` trigger or delivery policy. | `PROPOSED` (F-12) |

Exact index names, column types, partial-index predicates and whether audit rows share tables are intentionally not specified; they belong to an approved schema implementation after F-11 and external verification.

## Transaction Boundaries

| Operation | Atomic writes / ordering | External I/O rule |
|---|---|---|
| Messenger inbound event | Persist inbound delivery and optional verified-ID dedupe state atomically; domain effects may follow via outbox/jobs. | No external call in the inbound transaction. |
| Catalogue synchronization and pricing/margin updates | Short transaction locks only catalogue/margin scope, applies sync/version/margin/override changes and commits; it must not acquire order/payment/supplier locks while holding catalogue locks. | Cache update is local; actual Shop2Topup API calls, if any, occur outside domain locks under verified contract. |
| Purchase intent creation | Persist intent, scoped confirmation challenge and immutable offered-terms snapshot/digest. | No supplier call. |
| Intent confirmation / order creation | Lock in canonical order; validate offered-terms snapshot (F-07) against current catalogue/price/margin/override/availability/cost; reject stale/expired with no order/re-quotation; lock/consume intent with expected state; insert at most one order using unique `purchase_intent_id`; append initial lifecycle event; create required durable initial records/outbox work atomically where applicable. | No supplier call. |
| Payment/instruction setup | Create/update attempt and instruction cycle under lock order; append declaration records separately. Instruction cycle activation is set only after successful Meta API response persistence in the separate outbound flow. | No external call in the database transaction. |
| SMS ingestion | Commit raw ingestion event before/independently of parsing so failure does not lose the delivery; parse/evidence/candidate steps are durable, idempotent follow-up work. | No external call. |
| Candidate evaluation | Append deterministic evaluation keyed by command/snapshot (including all F-13 material fields); update candidate projection only when `ProjectionIntegrityState = CURRENT` and valid transition; record blocked/conflict outcomes without overwriting history; drift blocks dependent actions. | No external call. |
| Human payment confirmation | Lock in canonical order (admin command if present → catalogue/margin if needed → purchase → challenge → order → payments → attempts → cycles → candidates → ... → canonical identity → outbox); verify canonical identity is `VERIFIED` and `NOT_ALREADY_CONSUMED`; require candidate projection `CURRENT` (and any existing supplier projection as applicable); append immutable decision; consume canonical identity; set payment confirmation; append order lifecycle event; enqueue one supplier submission operation outbox job atomically. | No supplier HTTP while locks held; dispatch occurs later outside transaction. |
| Supplier dispatch attempt reservation | Short transaction creates/uniquely identifies the attempt and durable state `RESERVED_NOT_AUTHORIZED` only when supplier dispatch/reconciliation rules permit a new attempt; the new attempt is a distinct operation with its own deterministic outbox job linked to the existing immutable `SupplierSubmission`; verifies supplier submission projection `CURRENT` and no cancellation; no HTTP. | No HTTP yet. |
| Pre-dispatch cancellation / authorization race | Cancellation transaction locks command/admin record, supplier submission, attempts and queued outbox job in canonical order; verifies no attempt reached send authorization; appends cancellation event/actor/reason; marks all never-authorized attempts `CANCELLED_BEFORE_SEND` and cancels queued job. Dispatch authorization competes for the same locks/conditional state; exactly one transition wins. | No external call; if authorization won, cancellation cannot prove non-transmission and routes conservative/manual with no automatic refund. |
| Supplier send authorization | Short transaction rechecks cancellation/projection and commits the boundary transition to authorized/unproven state before the worker may issue HTTP; releases domain locks. | External HTTP occurs after commit and outside domain locks. |
| Supplier response/evidence | Append supplier observation/evidence event (including late/contradictory result), update per-attempt resolution/duplicate incident/projection under canonical order and stream sequence; enqueue follow-up jobs atomically. | No external call in this transaction. |
| Supplier lookup/late reconciliation | Append lookup/evidence events, route deterministically (F-04/F-06) preserving earlier absence evidence and safety guards, update duplicate-risk/projection; enqueue manual/escalation work. | Lookup HTTP, if a verified capability exists, occurs outside locks before recording its result. |
| Meta send authorization | Commit logical send-intent/attempt pre-send boundary before network call; record `send_attempted_at_utc` when attempting send; no version bypass. | Meta HTTP occurs outside domain locks. |
| Meta successful response / instruction activation | Persist `meta_api_response_received_at_utc`, `meta_message_id` when provided and successful response outcome; activate instruction cycle only after this commit. Missing/failed/unknown response leaves outcome unresolved; no delivery/read inference. | No external call inside this persistence transaction. |
| Meta inbound delivery/receipt | Persist raw inbound event with backend receipt `meta_webhook_received_at_utc`; append delivery/read evidence with optional platform event timestamps `delivered_at_utc`/`read_at_utc` kept separate; update outbound projection/notification state only when rules are met; missing/ambiguous/contradictory timestamps route conservatively; never mark top-up `Delivered` from Meta evidence alone. | No external call in transaction. |
| Order lifecycle / delivery verification | Authorized verification command referencing recorded authoritative delivery evidence appends lifecycle event and updates customer-status projection only when projection integrity is `CURRENT`; late contradiction appends correction/review event, no refund. While order-status projection is `DRIFT`, projection advancement/notifications/actions relying on projected status are blocked pending audited rebuild. | No external call. |
| Outbox claim | Short transaction locks/claims only `outbox_jobs` (lease/fence), commits, then invokes handler. | Handler must not hold a long domain transaction while making HTTP calls. |
| Projection rebuild | Replays immutable events in `event_seq` order for candidate, supplier or order customer-status projection, verifies deterministic state, writes audit/drift records and updates derived columns in controlled batches; command requires `REBUILD_CANDIDATE_PROJECTION`, supplier equivalent or `REBUILD_ORDER_STATUS_PROJECTION` with actor/reason. Order-status rebuild uses only immutable order lifecycle events and linked evidence and preserves prior events/decisions. | No supplier or Meta side effect from rebuild; no fabricated/overwritten evidence; no invented `Refused` trigger or delivery policy. |

Transaction boundaries must be finalized with the approved schema and state models. The controlling rules are: no external I/O under domain locks, durable intent before send, immutable history, and no local action claiming to undo a possible external side effect.

## Canonical Lock Ordering (F-08)

Every mutable aggregate root has an explicit position in the following canonical order, or is explicitly classified as append-only/insert-only and therefore has no mutable row-lock ordering. The order preserves the relative order of the previously recorded entities.

**Canonical order for mutable aggregate roots/rows:**

`admin_command_records → catalogue/margin roots (catalog_offers, catalog_sync_state, pricing_configuration, product_price_overrides) → receiving_wallets → purchase_intents → purchase_confirmation_challenges → orders → payments → payment_attempts → instruction_cycles → payment_match_candidates → operator_transaction_identities → supplier_submissions → supplier_dispatch_attempts → supplier_duplicate_incidents → meta_send_intents → meta_send_attempts → outbox_jobs`

Notable placements:

- `purchase_confirmation_challenges` is separate from `purchase_intents` and ordered after it.
- Order lifecycle events are append-only; the customer-status projection lives in mutable columns on `orders`, so `orders` is its mutable root.
- Catalogue/margin roots are mutable configuration aggregates at the start of the order. `catalog_sync_state` and pricing/margin rows are locked only within this catalogue scope.
- `receiving_wallets` is a mutable reference/configuration root and has an explicit position.
- Candidate projection state is on `payment_match_candidates`; supplier primary projection state is on `supplier_submissions`. They do not require separate mutable roots unless a later approved schema splits them, in which case an explicit position is required.
- `supplier_duplicate_incidents` is a distinct mutable aggregate root ordered after supplier dispatch attempts.
- `admin_command_records` is first because an administrative command row may be created/locked before touching any domain aggregate; command payloads remain immutable audit data.
- `outbox_jobs` is last; outbox claim locks only the job row and commits before handler domain work.

**Append-only/insert-only records (no mutable row-lock ordering, but constraints/replay still apply):**

| Record/stream | Classification | Serialization/constraint rule |
|---|---|---|
| `order_lifecycle_events` | Append-only event payload | `event_seq` allocated under owning `orders` aggregate lock or equivalent strictly ordered mechanism; corrections append. |
| `payer_declarations` | Append-only/insert-only rows | No update/delete; insert association/attempt scope; no mutable row lock ordering. |
| `candidate_evaluations` (including evaluation command receipt columns) | Append-only event payload | Deterministic ID/command uniqueness; `event_seq` allocated under owning candidate lock or equivalent strictly ordered mechanism. |
| `human_payment_decisions` | Append-only event payload | Immutable insert under owning payment/order transaction; no rewrite/delete. |
| `supplier_send_boundary_events` | Append-only event payload | `event_seq` under owning attempt/submission lock or equivalent strictly ordered mechanism. |
| `supplier_evidence_events` (supplier observations/receipts/lookups/late responses) | Append-only event payload | Append-only; stream sequence under owning submission/attempt lock or equivalent strictly ordered mechanism. |
| `supplier_verification_records` | Append-only event payload | Insert-only capability evidence; no mutable lock ordering; active verification is read/derived conservatively. |
| `messenger_inbound_events` | Raw append-only delivery table | Insert-only delivery rows; local/platform uniqueness constraints only. |
| `sms_ingestion_events` (including Android/provider metadata columns) | Raw append-only delivery table | Insert-only delivery rows; verified-ID uniqueness only; content fingerprint non-unique. |
| `parsed_transaction_evidence` | Append-only event payload | Insert-only deterministic parse output; references ingestion event. |
| `operator_transaction_verification_events` | Append-only event payload | Insert-only verification/revocation history. |
| `meta_delivery_evidence` and inbound Meta delivery/read payloads | Append-only event payload | Insert-only evidence; optional delivered/read timestamps never overwrite prior evidence. |
| `outbox_job_executions` | Append-only event payload | Insert-only execution/error history; job claim row remains the mutable root. |
| `projection_audit_events` (drift/rebuild audit) | Append-only event payload | Insert-only audit records; never deletes/fabricates evidence. |

**Catalogue synchronization rule:** catalogue synchronization and pricing/margin update transactions lock only the catalogue/margin scope and commit/release those locks before any order/payment/supplier/outbox work. They must **not hold catalogue/margin locks while acquiring order, payment or supplier locks**. A confirmation-time validation transaction that needs both catalogue/margin data and domain locks acquires the catalogue/margin locks first in canonical order and then proceeds in order; it is not a catalogue-sync transaction. `[PROPOSED]` (F-08/F-07)

### Locking Rules

1. When a transaction must lock multiple domain rows/aggregates, acquire them in the canonical order above (or a consistent prefix of it for that transaction). `[PROPOSED]`
2. Do not acquire a lower-ranked lock after a higher-ranked lock in the same transaction. If a needed lock cannot be acquired consistently, retry the transaction from the start. `[PROPOSED]`
3. Use row-level locks/conditional updates for mutable state; do not hold a transaction open during network I/O. `[PROPOSED]`
4. Outbox workers claim jobs in a short outbox-only transaction; they must not hold domain locks during handler execution or external calls. `[PROPOSED]`
5. A local lease/fencing token protects local database writes against a stale worker; it does not revoke an already-authorized external request. `[CONFIRMED]` principle.
6. Deadlock/unique-conflict outcomes must not be handled by blind replay of an external operation. Retry only safe local transaction work; external operations follow their idempotency/send-boundary rules. `[PROPOSED]`
7. Per-aggregate event sequence allocation is serialized under the aggregate lock in the canonical order or an equivalent strictly ordered mechanism; a bare uncoordinated sequence is not sufficient. `[PROPOSED]`

## Outbox Processing

The durable outbox is a `PROPOSED` mechanism, not an exactly-once queue.

### Job Model

- A job is written in the same transaction as the domain change that requires it, when that change succeeds. If the transaction rolls back, the job is absent too. `[PROPOSED]`
- A job represents **one distinct business operation**, not one job per order, not one job bundling unrelated operations and not one mutable job reused as a retry container. The operation identity is deterministic (operation type + stable operation key such as the relevant submission/dispatch-attempt/outbound intent/lookup operation reference); an order may accumulate multiple distinct operations over time, and each gets its own deterministic job. `[PROPOSED]` (F-09)
- **F-09 re-execution vs new dispatch attempt:** re-execution of the same outbox business operation reuses its original job ID and operation identity. A newly authorized supplier dispatch attempt is a distinct business operation with its own deterministic operation identity and outbox job. Both remain linked to the same single immutable `SupplierSubmission` and stable supplier request identity. A retry never changes the supplier key, client reference, canonical request body or digest; job-handler retries never independently authorize a new supplier transmission, and a new dispatch attempt is allowed only when supplier dispatch and reconciliation rules explicitly permit it. `[PROPOSED]` (F-09)
- One `SupplierSubmission` exists per confirmed order; supplier dispatch attempts (when explicitly authorized), subsequent lookup and reconciliation operations each use separate deterministic outbox jobs and preserve the single submission/immutable request identity. `[PROPOSED]` (F-09)
- The job record stores at least: identity, operation type/business key, payload/reference to domain records, claim state, lease/fence, attempt metadata, error/outcome classification and timestamps. Exact fields are open. `[PROPOSED]`
- The job row's existence does not authorize an unsafe retry. The handler must evaluate the current domain state, projection integrity and the operation's retry policy. `[PROPOSED]`
- A pre-dispatch submission/order-level cancellation may atomically cancel the queued supplier-dispatch job only before any attempt reaches send authorization, as specified under F-10; cancellation records actor/reason/audit and never cancels work after possible transmission. `[PROPOSED]`

### Claim and Execution

1. A worker claims a pending job in a short transaction that locks/updates only the outbox job row, records a lease/fencing token and commits. `[PROPOSED]`
2. The handler loads domain state, validates preconditions (including projection `CURRENT` and cancellation state) and performs permitted local transitions in a separate transaction according to the canonical lock order. `[PROPOSED]`
3. Any external HTTP call (Shop2Topup, Meta) occurs outside domain locks. The durable send boundary/authorization state is committed before the call, as described in [03-domain-lifecycle-and-invariants.md](03-domain-lifecycle-and-invariants.md). `[PROPOSED]`
4. Results are persisted in a new short transaction and append-only execution/outcome history; the job is marked done/failed/needs-review accordingly. A failed job must not automatically trigger an unsafe external retry. `[PROPOSED]`
5. If a worker crashes or its lease expires, the job may be reclaimed only if the domain operation permits retry. Reclaiming/re-executing the same job reuses its original job ID/operation identity and never authorizes a new supplier dispatch attempt by itself; a newly authorized dispatch attempt requires its own deterministic operation identity/outbox job and explicit supplier dispatch/reconciliation permission. For supplier operations, the immutable submission identity must be reused only when F-01 Path A gates pass (union coverage and no unbounded prior attempt); for unknown outcomes, the attempt remains unresolved and must be reconciled/manual-reviewed rather than blindly resent. `[PROPOSED]`
6. Stuck jobs, repeated failures and unknown external outcomes must be visible for operator review. The retained source does not specify alert thresholds or escalation contacts; those are operational decisions.
7. Outbox job history is immutable/append-only for executions; do not overwrite prior attempt/error records when reclaiming or retrying. `[PROPOSED]`

### No Exactly-Once Claim

At-least-once job execution can cause a handler to run twice. Uniqueness constraints and domain state transitions protect against duplicate records and duplicate payment consumption, but they cannot guarantee that an external supplier or Meta operation occurred exactly once. `[CONFIRMED]` principle.

## Event Sequencing and Projection Integrity

### Event Sequencing (F-08)

- Authoritative domain changes are recorded as append-only events (or equivalent immutable records) with an `event_seq` scoped to an event stream (for example an order, candidate or supplier submission stream). `[PROPOSED]`
- `event_seq` is allocated monotonically per stream in the same transaction as the event, serialized under the owning aggregate's lock in the canonical lock order or an equivalent strictly ordered mechanism. A separate global sequence lock is avoided so unrelated streams do not serialize. `[PROPOSED]`
- A uniqueness constraint on `(stream_type, stream_id, event_seq)` prevents duplicate sequence numbers. `[PROPOSED]`
- `event_seq` is an internal ordering/projection mechanism, not an external idempotency key. `[PROPOSED]`
- Projections apply events in `event_seq` order. A gap or out-of-order event must block/suspend projection advancement and trigger reconciliation/rebuild; it must not be silently skipped. `[PROPOSED]`
- The exact stream taxonomy and which entities have streams require approval with the F-08 schema review; stream allocation must still obey the owning aggregate lock rule above.

### Projection Integrity (F-12)

**ProjectionIntegrityState = `CURRENT | DRIFT`** applies deterministically to **CandidateProjection**, **SupplierSubmission** and **OrderStatusProjection** (the order customer-status projection). Derived projections include candidate confirmability, supplier primary submission state/selection, attempt resolution summaries, customer status projection and duplicate-risk projection where stored. Rules:

- The authoritative immutable events/records are the source; projections are derived and rebuildable. `[PROPOSED]`
- Each projection records the last applied `event_seq`/version and a deterministic content hash so duplicate application is idempotent and lag is visible. `[PROPOSED]`
- A projection's integrity state is `CURRENT` only when deterministic recomputation from immutable legal history matches its stored version/hash. A mismatch records a drift finding and sets `DRIFT`. `[PROPOSED]`
- `DRIFT` blocks dependent approval, rejection, payment confirmation, candidate supersession, dispatch authorization or supplier resolution actions as applicable until an audited rebuild/review restores `CURRENT`. For the order customer-status projection, `DRIFT` blocks projection advancement/order-status mutation, projection-dependent customer-status notifications and any action relying on the projected status; immutable evidence/events may still be preserved/appended without advancing the projection. `[PROPOSED]`
- A primary supplier submission projection remains `PROVISIONAL` while any attempt is authorized/unresolved, another attempt could still be transmitted, the late-response/supplier-processing window is open, or idempotency/retention coverage is not safely satisfied. Terminal states must not project early; per-attempt results do not make the submission terminal. `[PROPOSED]` (F-03)
- `RECONCILED_EXISTS` does not imply every attempt is resolved; per-attempt resolution remains visible separately. `[PROPOSED]`
- A late distinct external order or contradiction reopens duplicate risk/manual review without deleting or rewriting prior projected history. `[PROPOSED]`
- **Audited rebuild commands:** `REBUILD_CANDIDATE_PROJECTION`, the equivalent supplier submission projection rebuild command (for example `REBUILD_SUPPLIER_SUBMISSION_PROJECTION`) and `REBUILD_ORDER_STATUS_PROJECTION` are explicit authorized/audited commands. Each replays immutable legal events in order, appends an audit record containing scope, command/actor, before/after versions/hashes and drift finding reference, and never fabricates evidence, overwrites evidence or deletes history. `REBUILD_ORDER_STATUS_PROJECTION` replays only immutable `order_lifecycle_events` and linked evidence, preserves previous decisions/events, and does not invent a `Refused` trigger or delivery-verification policy; if replay cannot resolve an undefined policy/evidence question it remains `DRIFT`/manual review. `[PROPOSED]`
- Rebuild is local-only and never transmits supplier or Meta requests. It must not make an unresolved/risky supplier state terminal merely because a replay formula was updated; policy/version changes require explicit review. `[PROPOSED]`

## Crash Recovery and Concurrency Safeguards

| Hazard | Required safeguard | Status |
|---|---|---|
| Domain commit succeeds but worker crashes before outbox processing | Durable outbox job remains; worker processes idempotently later. | `PROPOSED` |
| Worker crashes after external send authorization | Attempt remains authorized/possibly issued; recovery must not cancel/redispatch; reconcile under Path A/B rules. | `CONFIRMED` principle / `PROPOSED` states |
| Stale worker resumes after lease expiry | Lease/fencing may reject stale local writes, but external request may already be issued; treat attempt conservatively. | `CONFIRMED` principle |
| Supplier request sent, response lost/timeout | Outcome unknown; no blind retry; immutable request identity reused only when verified idempotency/retention permits; else Path B/manual. | `PROPOSED` + `EXTERNAL VERIFICATION BLOCKER` |
| Meta outbound outcome unknown | `SEND_OUTCOME_UNKNOWN`; rendered version/client_message_key change cannot bypass; previous attempt retained; new intent only under explicit rules; timestamps/instruction activation preserved. | `PROPOSED` (F-14) |
| Cancellation races with dispatch authorization | Same canonical locks/conditional transitions; exactly one wins; if authorization wins, cancellation cannot prove non-transmission and routes conservative/manual with no automatic refund. | `PROPOSED` (F-10) |
| Two confirmations consume same canonical transaction | Conditional canonical identity check (`VERIFIED` + `NOT_ALREADY_CONSUMED`), one success and one `CANONICAL_TRANSACTION_ALREADY_CONSUMED`; no second supplier order; supporting evidence rows do not create extra authority. | `PROPOSED` (F-02) |
| Two workers attempt same dispatch | Unique attempt/token plus conditional state transition; only one may authorize a send; stale worker cannot rewrite state to sent/cancelled. | `PROPOSED` |
| Deadlock from inconsistent lock order | Canonical lock order, retry transaction from start, no external side effects in retried local transaction. | `PROPOSED` |
| Projection update crashes mid-way or drift exists | Transactional projection update or deterministic rebuild from immutable events; `CURRENT \| DRIFT` integrity state for candidate, supplier and order customer-status projections; gap/drift detection blocks dependent actions/notifications; audited rebuild (`REBUILD_ORDER_STATUS_PROJECTION` for order status); no invented policy. | `PROPOSED` (F-12) |
| Candidate evaluation replay | Deterministic evaluation ID; same command/payload no-op; new snapshot appends; no mutation of prior decisions; blocked evaluation cannot supersede. | `PROPOSED` (F-13) |
| Outbox duplicate handler execution | Idempotent handler checks state/identity; at-least-once execution; no exactly-once claim. | `CONFIRMED` principle |

### Stale-Worker Lifetime Assumption

No verified finite lifetime bound exists for Render Free, cron-job.org, HTTP clients/proxies or paused/resumed workers. `[EXTERNAL VERIFICATION BLOCKER]` Therefore:

- An authorized-but-unresolved supplier attempt cannot rely on a local lease expiring to prove non-transmission. `[CONFIRMED]` principle.
- For F-01 Path A retention, `t_last_possible_receipt` covers the union of previously authorized unresolved same-key attempts and the proposed attempt and remains unbounded unless authoritative evidence establishes a finite bound. No worker, network, proxy or hosting lifetime bound is assumed. Path A is unavailable under that condition, and a new same-key retry is prohibited while any previously authorized unresolved attempt has an unbounded possible receipt (RET-RETRY-GATE-1). `[PROPOSED]`
- Even a resolved earlier attempt does not permit a new same-key retry unless all Path A requirements hold for the union and retention covers the proposed attempt (`t_ret_expiry > t_last_possible_receipt + P_max`) (RET-RETRY-GATE-2). `[PROPOSED]`

## Environment Isolation, Bridge Persistence and Deployment Fencing

**Status:** proposed logical additions only. They do not establish a final physical table count or override the F-11 placement map.

### Environment isolation

- DEMO and PRODUCTION use separate databases, roles, credentials, secrets, backup/restore procedures and worker sets.
- An immutable environment-guard record identifies the database environment and non-secret provider bindings. Startup refuses a mismatch with APP_MODE.
- Environment provenance is stored on top-level domain/side-effect records and outbox jobs where useful for defense in depth. Child records may inherit provenance through immutable parent relationships; avoid redundant columns without a concrete integrity/query need.
- No production data is copied into DEMO and no DEMO data is promoted into PRODUCTION.
- Alembic migrations use the same history but execute independently against each environment with environment-specific credentials.

### Bridge event and security records

Proposed logical responsibilities (physical mapping remains subject to F-11):

| Logical record | Required semantics |
|---|---|
| Bridge device enrollment | Environment-scoped device identity, status, key IDs and revocation history; secret material is not written to ordinary audit logs. |
| Bridge nonce reservation | Unique (environment, device_id, key_id, nonce) reservation; atomically inserted after successful raw-body HMAC verification and timestamp validation. |
| SMS ingestion event | Unique (environment, authenticated_device_id, event_id); exact raw payload digest, provenance, Bridge version, observation/receipt times and synthetic/live source kind. |
| Bridge heartbeat/health | Append-only or time-series health evidence without SMS body; backlog, blocked/quarantined counts, last poll/ACK and permission/health categories. |
| Security audit | Redacted authentication/replay/revocation outcomes; no SMS body, HMAC secret, authorization header or full signature. |

For an existing Bridge event, exact raw-body digest equality returns the original receipt. A different digest for the same identity returns conflict; original evidence is immutable. Security nonce/audit writes may occur while live ingestion is disabled, but no SMS business-ingestion or financial-domain record may be created.

### Local Bridge storage boundary

The Android Rust Bridge maintains its own durable local observation ledger and outbox (proposed SQLite with crash-safe transactions). This local store is not the Messenger system-of-record database. It persists observation, event ID and exact outbound payload before transmission. A single-writer lock prevents two daemon instances racing the same ledger.

Provider row IDs are preferred for matching the current polled row but are not permanent global identities. A changed fingerprint under a reused provider ID creates a new observation. Missing IDs are quarantined as unidentifiable; content-only deduplication is prohibited. Local-store loss, provider deletion before first observation and identical-content reuse with the same provider ID remain limitations.

### Concurrency and external side effects

- Live supplier/Meta side-effect authorization atomically verifies current runtime generation, environment state and owned job lease, and persists authorized/in-flight attempt in the same transaction.
- No external request is issued before that transaction commits.
- Deployment sets the environment to DRAINING under the same generation-control mechanism, blocks new job claims/authorizations and waits for old handlers/authorizations to drain.
- Every authorized attempt must be terminal, reconciled or explicitly recorded ambiguous under existing rules; ambiguity alone does not prove old worker stopped.
- The generation cannot advance or new workers start while an old process may still initiate an external request. Lease expiry is not proof of process termination.
- If termination/safe-drain cannot be proven, remain BLOCKED and require operator reconciliation. Database fencing cannot cancel an HTTP request already sent.

### Storage exhaustion and retry invariants

The Bridge uses exponential backoff with jitter and a maximum delay cap, not a finite retry count, for temporary failures. Pending/blocked/quarantined payloads are never automatically deleted, truncated or mutated to make room. When local storage is full, the collector stops claiming success, raises storage_exhausted, and does not advance any checkpoint past an SMS not durably stored. After capacity restoration it resumes from the last safe checkpoint with overlapping scans. Android provider deletion/retention can still make unpersisted messages unrecoverable.

OD-22 controls storage quota, retention and operator remediation; OD-23/OD-25 control handover approval and acceptable termination/safe-drain evidence.

## Related Documents

- Lifecycle/state rules and findings: [03-domain-lifecycle-and-invariants.md](03-domain-lifecycle-and-invariants.md)
- External verification requirements: [05-integrations-and-external-blockers.md](05-integrations-and-external-blockers.md)
- Decision and correction register: [06-decisions-and-roadmap.md](06-decisions-and-roadmap.md)
- Synthetic concurrency/outbox/lock tests: [07-synthetic-test-matrix.md](07-synthetic-test-matrix.md)
