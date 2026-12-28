# 03 — Domain Lifecycle and Invariants

This document describes the retained domain rules, proposed state dimensions and open definitions. A lifecycle stage named here is descriptive unless a specific state identifier is given. Where the retained source does not contain a complete state or trigger definition, the gap is stated explicitly and is not invented.

## Purchase-Intent Lifecycle

**Status:** constraints are `PROPOSED` design baseline unless marked `CONFIRMED`; confirmation-time offered-terms validation is required, while expiry duration and exact re-quotation details are `OWNER DECISION REQUIRED` (F-07).

The retained source does not preserve an approved purchase-intent state enum. The lifecycle is constrained by these transitions:

| Step/event | Expected behavior | Constraints |
|---|---|---|
| Intent creation | Server generates `purchase_intent_id` for a deliberate purchase flow. | No order is created yet. |
| Awaiting confirmation | The system binds the intent to a scoped `purchase_confirmation_id`, challenge and immutable offered-terms snapshot. | Confirmation must be scoped to the intent and that exact terms snapshot (product/catalogue version, price, applicable margin/override version and availability/cost basis). |
| Confirmation processing | Validate the offered-terms snapshot at confirmation time, consume the intent atomically, then create at most one order with the same `purchase_intent_id`. | `orders.purchase_intent_id` is unique; `[PROPOSED]`. |
| Stale/expired terms | No order is created. Re-quotation and a new confirmation challenge are required when applicable. | **F-07:** A price, margin, override, catalogue availability or supplier-cost change must not silently create an order under stale terms. Expiry duration and exact re-quotation policy remain `OWNER DECISION REQUIRED`. |
| Repeat/duplicate confirmation | No second order is created. | Atomic consumption and uniqueness are the safeguard, not exactly-once webhook delivery. |
| Repeat purchase | Requires a new explicit purchase flow and a new `purchase_intent_id`. | `[PROPOSED]` |
| Unclear/ambiguous free text | Creates no order and routes conservatively. | Applies after consumption and when multiple awaiting intents are ambiguous. |

**Confirmed constraints carried into the lifecycle:**

- No supplier order is created from an intent or confirmation alone. `[CONFIRMED]`
- Repeated free text cannot be used as an implicit repeat purchase. `[PROPOSED]`
- The lifecycle must not treat customer-provided identifiers or screenshots as purchase proof. `[CONFIRMED]`
- Confirmation-time offered-terms validation is required, and no order may be created under stale or expired terms. `[PROPOSED]` rule; never invent a default expiry duration. `[OWNER DECISION REQUIRED]` for the duration.

**Open source gap:** Whether an intent has explicit states such as open, expired, cancelled or consumed is not fixed in retained source; only the atomic-consumption effect and the no-stale-terms rule are established. The expiry duration and exact re-quotation policy remain F-07/OD-04.

## Order Lifecycle

**Status:** the append-only order-lifecycle event model and derived customer-status projection are `PROPOSED`; exact internal lifecycle stages, mapping to `In progress`, the `Refused` trigger and the authoritative `Delivered` evidence standard remain `OWNER DECISION REQUIRED` (F-05).

**Append-only event model and projection (F-05):**

- Order lifecycle changes are represented by append-only `order_lifecycle_events` (or equivalent immutable event records), each with a scoped `event_seq`, order reference, event type/payload, actor/command reference, evidence reference(s) and recorded timestamp. Events are never updated or deleted; corrections append new events. `[PROPOSED]`
- The customer-visible status is a derived projection stored on `orders` as customer-status projection fields (`customer_status`, `status_projection_event_seq`, `status_projection_version`, `status_projection_hash`, `status_projection_integrity_state`) with exactly `Refused`, `In progress` or `Delivered`. It has deterministic `ProjectionIntegrityState = CURRENT | DRIFT` and must be rebuildable only from immutable `order_lifecycle_events` and linked evidence. `[PROPOSED]` (F-12)
- While the order customer-status projection is `DRIFT`, any order-status projection advancement/transition, customer-status notification or other action relying on projected status is blocked until an audited `REBUILD_ORDER_STATUS_PROJECTION` command restores `CURRENT`. The rebuild replays immutable order-lifecycle events and linked evidence in order, appends an audit record with scope/actor/before-after versions and hashes, preserves prior decisions/events, makes no external calls and does not fabricate evidence or invent a `Refused` trigger or delivery evidence policy. `[PROPOSED]` (F-12)
- An order may be projected as `Delivered` only when an **authorized verification command** (for example a proposed `VERIFY_ORDER_DELIVERY` command) references recorded authoritative delivery evidence. The command's authorization/payload, evidence reference and resulting event are immutable/append-only audit data; any mutable execution receipt/status column must not rewrite them. Supplier acceptance/receipt/processing alone is never sufficient. Underlying rule that delivery requires authoritative evidence `[CONFIRMED]`; command mechanics `[PROPOSED]`; delivery-evidence standard and authorized roles `OWNER DECISION REQUIRED`.
- Late contradictory delivery evidence after an order was projected `Delivered` must be recorded as new append-only correction/review history with references to the earlier evidence and decision. Prior events/evidence are preserved, not overwritten. It must not initiate an automatic Mobile Money refund; resulting status changes/incident handling require an explicit approved rule (OD-02/OD-03). `[PROPOSED]` / `[CONFIRMED]` no automatic refund.
- Payment status is separate from the customer order status and must not be substituted for it. `[CONFIRMED]`

The following constraints are established:

- An order can exist only after a consumed purchase intent with validated offered terms. `[PROPOSED]`
- A supplier order can exist only after payment confirmation. `[CONFIRMED]`
- The customer-visible status labels are exactly `Refused`, `In progress` and `Delivered`. `[CONFIRMED]`
- Payment status is separate from the customer order status. `[CONFIRMED]`
- Supplier acceptance/receipt never proves customer delivery. `[CONFIRMED]`
- `Delivered` requires authoritative delivery evidence referenced by an authorized verification command. Underlying authoritative-evidence rule `[CONFIRMED]`; command mechanism `[PROPOSED]`; evidence standard and authorized roles `OWNER DECISION REQUIRED`.
- No automatic Mobile Money refund is triggered by order refusal, payment failure, ambiguity or contradictory late delivery evidence. `[CONFIRMED]`

**Unresolved definition (F-05):**

1. The complete internal order lifecycle stages and legal transitions are not fixed.
2. The trigger that makes an order customer-visibly `Refused` is not defined. Payment rejection, supplier rejection, review refusal or late contradictory evidence are not automatically equivalent to `Refused`.
3. The exact mapping from internal order stages and payment states to `In progress` is not defined.
4. The exact authoritative evidence required for `Delivered` and the roles authorized to issue the verification command are owner policy decisions.

This draft does not invent those triggers or evidence standards. Implementation is blocked on F-05/OD-02/OD-03 for any order transition that projects a customer-visible status.

## Payment-Attempt and Instruction-Cycle Lifecycle

**Status:** `PROPOSED`; exact status enums are a source gap; confirmation policy is `CONFIRMED` (`HUMAN_ONLY`).

The logical progression is:

| Stage | Expected behavior | Constraints / gaps |
|---|---|---|
| Payment attempt creation | An attempt is associated with an order and payment context. | Exact allowed multiplicity and state names are not fixed in retained source. |
| Instruction cycle preparation | Payment instructions/receiving wallet context are prepared for the attempt and sent through a logical Meta send intent. | Exact fields, reference format, expiry and cycle reuse policy are not fixed. The cycle becomes active only after the successful Meta API response is persisted; exact fields remain open. `[PROPOSED]` |
| Instruction activation and timestamp boundary | Persist `send_attempted_at_utc`, `meta_api_response_received_at_utc` and `meta_message_id` on the outbound attempt; activate the instruction cycle only after successful API response persistence. Inbound Meta evidence separately preserves optional platform event timestamps `delivered_at_utc`/`read_at_utc` and backend webhook receipt timestamp `meta_webhook_received_at_utc`. | `send_attempted_at_utc` is the backend send-attempt time; `meta_api_response_received_at_utc` is backend-observed API response receipt, not Meta internal acceptance and not proof of customer presentation/viewing. Inbound event timestamps have distinct provenance from backend webhook receipt time; webhook arrival order is not assumed identical to platform event occurrence order, and no unconditional ordering between API-response receipt and delivery/read webhook receipt is imposed without authoritative Meta documentation. Missing, ambiguous or contradictory timestamps preserve evidence, do not prove presentation/viewing or top-up delivery and route decisions conservatively. Transaction evidence whose interval begins before, overlaps or is ambiguously timed relative to activation requires manual review. `[PROPOSED]` / Meta semantics and event ordering `[EXTERNAL VERIFICATION BLOCKER]` |
| Payer declaration | Declared payer numbers are appended for the attempt. | Attempt-scoped and append-only; declaration alone is never proof; late declaration cannot retroactively qualify. `[CONFIRMED]` |
| Evidence association | SMS evidence may become evidence for the attempt/candidate. | Evidence is not payment proof by itself. Ambiguous/unverified evidence requires review; timing overlap/before activation requires manual review. |
| Review | Human reviews candidates under `HUMAN_ONLY`. | No automatic confirmation. Candidate evaluation cannot confirm payment. Candidate projection must be `CURRENT`; `DRIFT` blocks dependent actions. |
| Confirmation | A human confirms only when the confirmation rules are met; one canonical operator transaction identity must be `VERIFIED` and `NOT_ALREADY_CONSUMED` and is consumed atomically. | **F-02** is `PROPOSED`; `CANONICAL_TRANSACTION_ALREADY_CONSUMED` protects against duplicate consumption. |
| Rejection/ambiguity | Routes to manual review or stays unconfirmed. | No automatic Mobile Money refund. |
| Attempt closure | Exact closure/late-evidence behavior is not fully defined in retained source. | Must preserve evidence and not retroactively qualify a late declaration. |

The canonical lock order contains `payments`, `payment_attempts` and `instruction_cycles`, but the existence of those logical records does not fix their exact state enums. The owner must approve the final lifecycle before implementation.

## SMS Evidence and Candidate Lifecycle

**Status:** identity/no-loss/declaration rules include `CONFIRMED` constraints; pipeline and evaluation mechanisms are `PROPOSED`; operator semantics are `EXTERNAL VERIFICATION BLOCKER`.

### Evidence Identities

| Identity | Meaning | Rule |
|---|---|---|
| `sms_ingestion_event_id` | Local identity for one raw inbound SMS delivery. | Required when no verified stable provider/device event ID exists; all deliveries preserved. |
| `parsed_transaction_evidence_id` | Identity for a deterministic parse result derived from an ingestion event. | One ingestion event may produce zero or more evidence records; evidence is not itself proof of payment. |
| Possible operator transaction identity | Extracted transaction reference/candidate identity based on normalized reference. | Match hint only: `(receiving_wallet_id, operator, normalized_reference, normalization_algorithm_version)`. |
| Canonical `operator_transaction_identity` | An operator transaction identity verified as authoritative within its uniqueness scope. | Must be established using verified per-scope uniqueness/non-reuse rules; missing/ambiguous/conflicting/unverified references remain non-canonical and require review. |

### Evidence Lifecycle

1. **Ingest:** persist every raw delivery; do not use a content digest as a deduplication key. A fingerprint can only flag `POSSIBLE_DUPLICATE_CONTENT`. `[CONFIRMED]` no-loss/suspicion-only principle.
2. **Parse:** deterministic parser extracts candidate reference, amount, timestamp and payer information as supported by verified operator formats. Unsupported or malformed messages produce no valid payment conclusion. `[PROPOSED]`
3. **Canonical verification:** authoritative operator scope semantics determine whether a transaction identity can be treated as canonical. Until verified, references remain non-canonical. `[EXTERNAL VERIFICATION BLOCKER]`
4. **Candidate matching:** evidence may be linked to a payment attempt/order as a candidate. Candidate creation is not confirmation and does not create a supplier order. `[CONFIRMED]` for no confirmation/no supplier order.
5. **Evaluation:** candidate evaluation is performed through deterministic, append-only evaluations (see below). Evaluation never confirms payment or creates a supplier order. `[PROPOSED]`
6. **Decision/consumption:** only a human confirmation under `HUMAN_ONLY` may confirm payment; under F-02 it consumes one verified canonical operator transaction identity. Consumed evidence blocks new confirmable candidates. `[PROPOSED]` for F-02; `[CONFIRMED]` for `HUMAN_ONLY`.
7. **Append-only history:** prior evidence, evaluations and human decisions are never rewritten or deleted. Components that stop being confirmable remain in history with their original state.

### Payer-Declaration Rules

- Matching by exact payer E.164 is eligible only for declared-payer candidates. `[CONFIRMED]`
- Third-party payer numbers are allowed. `[CONFIRMED]`
- A declaration alone is never payment proof. `[CONFIRMED]`
- Declarations are scoped to the payment attempt and are append-only. `[CONFIRMED]`
- A late declaration cannot retroactively qualify an earlier attempt or an earlier receipt. `[CONFIRMED]`
- Customer messages, screenshots or external claims are not payment proof. `[CONFIRMED]`

### Candidate Evaluation Model (F-13)

**Status:** `PROPOSED`.

- A `candidate_evaluation_command_id` identifies one requested evaluation operation. It is separate from the deterministic `candidate_evaluation_id`.
- The material input snapshot for `input_snapshot_digest` includes at least:
  - parsed evidence version;
  - payment-attempt version;
  - payer-declaration version;
  - parser version;
  - matching-policy and rule-set versions;
  - material scope configuration;
  - canonical transaction verification ID, version and status.
  `[PROPOSED]`
- `candidate_evaluation_id` is derived deterministically from the immutable `input_snapshot_digest` plus policy/rule versions.
- Any change to a material snapshot field, including a canonical verification ID/version/status change, produces a new append-only evaluation; previous evaluations remain immutable.
- Same command and identical payload: no-op/replay of the existing evaluation; no duplicate evaluation is appended.
- Same command with changed payload: reject with `CANDIDATE_EVALUATION_COMMAND_CONFLICT`; do not overwrite.
- New command with an unchanged material snapshot: reuse the deterministic evaluation identity rather than creating a duplicate evaluation.
- Only an undecided candidate may be superseded. A human decision and previous evaluations are immutable.
- **Blocked evaluation:** an evaluation that cannot produce a valid outcome (for example, canonical verification is missing/`REVOKED`, the identity is consumed, or timing is ambiguous) must be recorded as blocked where applicable and must not silently supersede an undecided candidate, consume evidence or make the candidate confirmable. Any subsequent valid evaluation or decision is a separate append-only operation.
- Consumed canonical identities/evidence block creation of a new confirmable candidate. `[PROPOSED]`

### Candidate Projection Integrity (F-12)

**Status:** `PROPOSED`.

- `CandidateProjection` (current candidate qualification/confirmability state) is derived from immutable evidence, canonical verification state/events, evaluation history and policy versions. It records `ProjectionIntegrityState = CURRENT | DRIFT` and the last applied version/event sequence. `[PROPOSED]`
- Drift detection recomputes the deterministic projection from immutable legal history and compares the result with the stored projection version/hash. A mismatch sets `ProjectionIntegrityState = DRIFT` and records a drift finding. `[PROPOSED]`
- `DRIFT` blocks dependent candidate approval/rejection, payment confirmation, candidate supersession or any action relying on candidate confirmability until resolved. `[PROPOSED]` (F-12)
- The audited `REBUILD_CANDIDATE_PROJECTION` command replays immutable legal history in order, appends a rebuild audit record (scope, actor/system, before/after versions/hashes), and never fabricates evidence or overwrites prior evidence/events. Rebuild is local-only and produces no supplier/Meta side effect. `[PROPOSED]`

### Verification-Revocation Policy

What happens operationally after a previously verified canonical identity is later found to be revoked, reused or contradicted is an `OWNER DECISION REQUIRED` policy question (OD-07). The specification requires that:

- canonical transaction verification ID, version and status are captured in candidate snapshots (F-13);
- a `REVOKED` or non-`VERIFIED` identity cannot support a new confirmation, and consumption requires `VERIFIED` plus `NOT_ALREADY_CONSUMED`;
- prior decisions, evaluations and evidence history remain immutable and visible for review;
- revocation blocks new confirmation under the revoked state and appends new evaluation/review history rather than rewriting prior decisions.

No automatic reversal, refund or destructive correction is authorized by this draft.

## Payment Confirmation Rules

| Rule | Status |
|---|---|
| Only a human operator may confirm payment; automatic confirmation is not allowed under current policy. | `CONFIRMED` |
| SMS, parsed evidence, candidate match, candidate evaluation or customer claim never automatically confirms payment. | `CONFIRMED` |
| Exact payer E.164 matching applies only to declared-payer candidates and is not proof by itself. | `CONFIRMED` |
| Ambiguous, missing, conflicting or unverified references require manual review; they cannot create a confirmable candidate. | `CONFIRMED` for conservative review / `PROPOSED` for candidate mechanics |
| Confirmation must verify the canonical `operator_transaction_identity` is `VERIFIED` and `NOT_ALREADY_CONSUMED`; supporting SMS evidence rows never independently authorize multiple confirmations. | `PROPOSED` (F-02) |
| A second confirmation against the same consumed canonical identity must be rejected with `CANONICAL_TRANSACTION_ALREADY_CONSUMED`. | `PROPOSED` (F-02) |
| Candidate projection drift or supplier projection drift blocks the dependent candidate/payment/supplier action, and order customer-status projection drift blocks projection advancement, projection-dependent notifications and actions relying on projected status, until audited rebuild/review. | `PROPOSED` (F-12) |
| Confirmed payment status is separate from customer order status. | `CONFIRMED` |
| No supplier order exists before payment confirmation. | `CONFIRMED` |
| No automatic Mobile Money refund is created by rejection, duplicate suspicion or manual review. | `CONFIRMED` |
| Human decisions are immutable and must be auditable. | `PROPOSED` mechanism / `CONFIRMED` audit principle |

## Supplier Submission and Dispatch Lifecycle

**Status:** all state identifiers and transitions below are `PROPOSED`; Shop2Topup behavior is `EXTERNAL VERIFICATION BLOCKER`.

### Immutable Submission Request Identity

A supplier submission is represented by one immutable request identity. **One `SupplierSubmission` exists per confirmed order.** The proposed identity fields are:

- `supplier_submission_id`
- `supplier_idempotency_key`
- `client_order_reference`
- canonical request body
- `request_digest`

Rules:

- One `SupplierSubmission` exists per confirmed order; separate deterministic outbox jobs represent distinct business operations (for example dispatch, lookup or reconciliation) rather than one mutable job acting as a retry container. `[PROPOSED]` (F-09)
- **F-09 retry/job distinction:** re-execution of the same outbox business operation reuses its original job ID and operation identity. A newly authorized supplier dispatch attempt is a distinct business operation with its own deterministic operation identity and outbox job. Both remain linked to this single immutable `SupplierSubmission` and stable request identity; a retry never changes the supplier key, client reference, canonical request body or digest, and job-handler retries never independently authorize a new supplier transmission. A new dispatch attempt is permitted only when supplier dispatch and reconciliation rules (including F-01 gates) explicitly allow it. `[PROPOSED]` (F-09)
- Retries of the same submission must reuse the identical key, client order reference, canonical body and digest. A mismatch is rejected before transmission. `[PROPOSED]`
- Each dispatch attempt has its own unique `supplier_dispatch_attempt_id`, `attempt_no` and `dispatch_token`. `[PROPOSED]`
- The immutable request identity is separate from attempt resolution, external-order existence, duplicate-risk state and the primary submission projection/selection. `[PROPOSED]`

### Send-Boundary States

| State | Meaning / boundary | Cancellation and redispatch |
|---|---|---|
| `RESERVED_NOT_AUTHORIZED` | Attempt is reserved but has not been authorized to transmit. | May transition to a cancelled-before-send state; no external request may have been authorized. |
| `SEND_AUTHORIZED_TRANSMISSION_UNPROVEN` | Send has been authorized, but transmission is not proven by stored evidence. | Not cancellable as never-sent; must be treated conservatively. |
| `TRANSMISSION_COMMITTED_OR_POTENTIALLY_ISSUED` | External transmission may have occurred; outcome may be unknown. | Never treat as cancelled by local action; requires evidence/reconciliation. |
| `SUPPLIER_RECEIPT_CONFIRMED` | An attempt has a confirmed supplier response/receipt; does not imply customer delivery. | Resolution may still be partial; duplicate-risk window may remain open. |
| `CANCELLED_BEFORE_SEND` | Attempt was cancelled while never authorized to transmit. | Terminal for that attempt; no external request. |

`REDISPATCH_CANCELLED_BEFORE_SEND` is strictly limited to attempts that were never authorized to transmit. `[PROPOSED]` (F-10)

#### Pre-Dispatch Cancellation at Attempt and Submission/Order Level (F-10)

- Attempt-level cancellation may transition a never-authorized attempt from `RESERVED_NOT_AUTHORIZED` to `CANCELLED_BEFORE_SEND`. `[PROPOSED]`
- Submission/order-level cancellation is an explicit authorized command that atomically cancels the queued supplier-dispatch outbox job and all never-authorized attempts only before **any** attempt for the submission has reached send authorization. It records actor, reason and immutable audit evidence, and appends capture of the cancellation event. `[PROPOSED]`
- Cancellation and dispatch authorization compete under the approved transaction/locking rules; exactly one transition wins. If cancellation wins, no attempt may transmit. If send authorization wins, cancellation is rejected/recorded as too late and the case routes to conservative reconciliation/manual handling because local cancellation cannot prove non-transmission. `[PROPOSED]`
- After send authorization, local cancellation cannot prove non-transmission, does not become `CANCELLED_BEFORE_SEND`, and never triggers an automatic Mobile Money refund. `[CONFIRMED]` principle / `[PROPOSED]` routing.

A local lease, lock, crash, cancellation marker or worker pause cannot revoke an authorized request or prove non-transmission. `[CONFIRMED]` principle.

### Independent Outcome Dimensions

Do not collapse supplier state into one enum. The dimensions are:

1. **External-order existence** — for example `RECONCILED_EXISTS` or `RECONCILED_ABSENT`, established only through authoritative evidence/lookup. `[PROPOSED]`
2. **Per-attempt resolution** — `UNRESOLVED`, `UNRESOLVED_MISSING_EXTERNAL_ORDER_ID`, `ACCEPTED_EXTERNAL_ORDER(EXT-ID)`, `REJECTED_DEFINITIVE`, `CANCELLED_BEFORE_SEND`, `INCIDENT_FLAGGED`. `[PROPOSED]`
3. **Duplicate-risk window** — `OPEN` or `CLOSED`, independent of the other dimensions. `[PROPOSED]`
4. **Primary submission projection/selection** — `PROVISIONAL` or an approved terminal selection derived deterministically from the complete attempt set and immutable evidence, never from one attempt alone. `[PROPOSED]`

Projection rules:

- The primary submission state is a derived projection over the **complete attempt set and immutable evidence**, not a per-attempt result. `[PROPOSED]` (F-03)
- `RECONCILED_EXISTS` does not imply every dispatch attempt is resolved. `[PROPOSED]`
- A primary submission state must not become terminal/projected final while any attempt is authorized or unresolved, while another attempt may still be transmitted, while the late-response/supplier-processing window is open, or while idempotency/retention coverage is not safely satisfied. The primary remains `PROVISIONAL`. A per-attempt acceptance or rejection must not make the whole submission terminal in that situation. `[PROPOSED]` (F-03)
- Per-attempt results, external-order existence, duplicate-risk window and primary selection remain separate dimensions/records. `[PROPOSED]`
- A late distinct external order reopens duplicate risk and disputes the prior final selection without deleting history. `[PROPOSED]`
- Closure of the duplicate-risk window is not defined in retained source and requires an explicit policy/manual rule (`OWNER DECISION REQUIRED`). No automatic closure may be assumed from elapsed time alone.

### Path A / Path B Decision

**Path A (automatic recovery under verified idempotency):** requires strong same-key supplier idempotency for the exact account/environment, identical key/reference/body/digest, verified concurrent-request semantics, and retention covering the union of every previously authorized unresolved attempt using that key and the proposed attempt. `[PROPOSED]`

**F-01 retention rule (PROPOSED):**

- Define `t_last_possible_receipt` for a same-key submission as the latest time at which any attempt in the union of previously authorized unresolved attempts using that supplier idempotency key and the proposed new attempt could possibly be received/processed by the supplier. If any attempt has no verified finite worker, network, proxy or hosting lifetime bound, the value is unbounded; no lifetime bound is assumed.
- **RET-RETRY-GATE-1:** a new same-key retry is prohibited if any previously authorized unresolved attempt has an unbounded `t_last_possible_receipt`.
- **RET-RETRY-GATE-2:** a resolved earlier attempt and a fully covered new attempt may proceed only if all other Path A requirements hold and retention covers the union, satisfying `t_ret_expiry > t_last_possible_receipt + P_max` unless indefinite/complete-lifetime retention or a verified supplier late-request rejection mechanism exists.
- A transmission occurring before `t_ret_expiry` with supplier receipt/processing occurring after `t_ret_expiry` is not covered by retention; Path A is unavailable and no same-key retry is authorized.
- If supplier receipt and processing were validly covered but the HTTP response arrives after `t_ret_expiry` within the approved late-response window, the late response is recorded and routed deterministically under the approved late-response/Path A rules without dropping evidence, making unsafe automatic assumptions or authorizing a blind retry.
- With no verified finite worker/request lifetime bound, `t_last_possible_receipt` remains unbounded and Path A is unavailable for unresolved authorized attempts.

**Path B (conservative fallback):** when Path A is unavailable or unverified, later/uncertain supplier evidence follows:

`LATE_RESPONSE_EVIDENCE_RECORDED → DUPLICATE_RISK_ESCALATED → MANUAL_RESOLUTION_REQUIRED`

with no further dispatch while risk is unresolved. `[PROPOSED]`

### Authoritative Supplier Events and Deterministic Routing

The proposed authoritative event vocabulary includes:

- `IDEMPOTENT_ACCEPTANCE_RECONCILED`
- `REJECTED_BY_SUPPLIER`
- `RECONCILIATION_LOOKUP_RECORDED`
- `MANUAL_ESCALATED`
- `CONTRADICTORY_SUPPLIER_EVIDENCE`
- `REJECTION_NOT_DEFINITIVE`
- `DUPLICATE_RISK_ESCALATED`
- `LATE_RESPONSE_EVIDENCE_RECORDED`
- `MANUAL_RESOLUTION_REQUIRED`
- `CONTRADICTORY_ACCEPTANCE_CONFIRMED`
- `RECONCILIATION_FOUND`

`CONTRADICTORY_SUPPLIER_EVIDENCE` and `REJECTION_NOT_DEFINITIVE` are also manual-escalation reasons for `MANUAL_ESCALATED`; `MANUAL_RESOLUTION_REQUIRED` is the resulting manual-resolution state.

Rules:

- A verified Path A acceptance covering the same order does not create an automatic duplicate incident. `[PROPOSED]`
- A distinct external order or a contradicted idempotency guarantee escalates to a duplicate incident/manual resolution. `[PROPOSED]`
- `REJECTED_BY_SUPPLIER` may permit an evidence-only `RECONCILIATION_LOOKUP_RECORDED`. `[PROPOSED]`
- A contradictory `FOUND` lookup after a definitive rejection appends `MANUAL_ESCALATED` with reasons `CONTRADICTORY_SUPPLIER_EVIDENCE` and `REJECTION_NOT_DEFINITIVE`, retains the original rejection as `CONTRADICTED`, and routes to `MANUAL_RESOLUTION_REQUIRED`. `[PROPOSED]`
- `DUPLICATE_RISK_ESCALATED` requires another dispatch attempt that may have been transmitted. `[PROPOSED]`
- **F-04:** an accepted or duplicate response without an external order ID remains unresolved as `UNRESOLVED_MISSING_EXTERNAL_ORDER_ID`. Never infer an external ID from that response alone. An authoritative lookup may resolve a specific attempt only when it identifies the attempt/key and supplies a non-null external order ID under valid applicable Path A conditions. Lookup absence/inconclusiveness remains unresolved; multiple or contradictory lookup results preserve evidence and route to manual/incident handling without guessing a selection. `[PROPOSED]`
- **F-06:** routing from `RECONCILED_ABSENT` is deterministic and preserves the earlier absence evidence. A late supplier response indicating acceptance records the contradiction (`CONTRADICTORY_ACCEPTANCE_CONFIRMED`); an authoritative lookup that finds the order records the contradiction (`RECONCILIATION_FOUND`). Such a transition is prohibited when another attempt could still be transmitted unless verified Path A conditions cover it; otherwise evidence is preserved and the case escalates/remains unresolved. `[PROPOSED]`
- **F-12:** supplier primary state is a derived projection over the complete attempt set and immutable evidence with `ProjectionIntegrityState = CURRENT | DRIFT`. Drift detection and audited rebuild are required; `DRIFT` blocks dependent dispatch authorization/resolution actions. Rebuild replays immutable legal history, appends an audit record, never fabricates/overwrites evidence and never transmits supplier requests or erases history. `[PROPOSED]`

## Customer-Visible Statuses

| Customer-visible status | Meaning and constraints | Trigger definition | Status |
|---|---|---|---|
| `Refused` | The customer is told the request is refused. The trigger is not defined in retained source. | **F-05:** `OWNER DECISION REQUIRED` | `CONFIRMED` label / `OWNER DECISION REQUIRED` trigger |
| `In progress` | The request is being handled. Exact internal stages mapped to it are not fixed. | Mapping requires F-05 and owner decision. | `CONFIRMED` label / mapping open |
| `Delivered` | The top-up is shown as delivered only when an authorized verification command references recorded authoritative delivery evidence. Supplier acceptance is insufficient. | Authoritative-evidence rule `CONFIRMED`; append-only event + authorized command reference `PROPOSED`; evidence standard and authorized command roles `OWNER DECISION REQUIRED`. | `CONFIRMED` label/rule / `PROPOSED` command mechanics / evidence standard open |

Additional rules:

- These are the only customer-facing status labels. `[CONFIRMED]`
- Payment status is separate and must not be substituted for the customer status. `[CONFIRMED]`
- Supplier acceptance/receipt/processing is not delivery evidence. `[CONFIRMED]`
- A message-send acceptance, API-response receipt, backend webhook receipt, optional platform `delivered_at_utc`/`read_at_utc` or read/display receipt from Meta does not prove customer presentation/viewing or top-up delivery; missing, ambiguous or contradictory timestamps/events are not inferred and route conservatively. `[CONFIRMED]` logically; Meta receipt semantics and event ordering `[EXTERNAL VERIFICATION BLOCKER]`.
- Customer notifications must not use `Delivered` before the delivery rule and authorized verification command are satisfied. Authoritative-evidence rule `[CONFIRMED]`; command mechanism `[PROPOSED]`.
- Late contradictory delivery evidence after `Delivered` appends correction/review history rather than erasing prior records; no automatic Mobile Money refund is initiated. `[PROPOSED]` / `[CONFIRMED]` no automatic refund.
- The order customer-status projection integrity state is deterministic `CURRENT | DRIFT`; while `DRIFT`, projection advancement and projection-dependent customer-status notifications/actions are blocked until audited `REBUILD_ORDER_STATUS_PROJECTION` restores `CURRENT` from immutable order-lifecycle events and linked evidence without inventing policy. `[PROPOSED]` (F-12)

## Immutable Evidence and Audit Requirements

**Status:** audit/immutability principles are `CONFIRMED` design constraints; storage mechanics are `PROPOSED`.

The following must be append-only and must not be overwritten or silently deleted:

- Raw Messenger inbound deliveries and raw SMS ingestion events, including duplicates.
- Meta outbound attempts and inbound delivery/read evidence, preserving distinct `send_attempted_at_utc`, `meta_api_response_received_at_utc`, `delivered_at_utc`/`read_at_utc` and `meta_webhook_received_at_utc` fields plus raw inbound payloads.
- Parsed transaction evidence and its original parse context.
- Payer declarations, including late declarations and their recorded receipt context.
- Candidate evaluations, including blocked evaluations, with immutable input snapshot digests and policy/rule versions.
- Candidate projection drift/rebuild audit records and before/after versions/hashes.
- Human payment decisions and their actor/time/reason metadata as applicable.
- Append-only order-lifecycle events, authorized delivery verification command audit/reference records, delivery evidence references and contradiction/correction records.
- Supplier submissions, immutable request identity, every dispatch attempt and all send-boundary transitions.
- Submission/order-level cancellation commands and immutable actor/reason/audit records.
- Supplier evidence/events, observations, duplicate incidents, verification records, late responses, lookup evidence, contradictions and manual escalations.
- Outbox job history and execution/error metadata sufficient to investigate failures without resending blindly.
- Projection rebuild audit records, drift reports and before/after projection versions/hashes.
- Admin/operator command records and catalogue/margin version audit where applicable.

Corrections are recorded as new events/records. Examples:

- A prior `REJECTED_BY_SUPPLIER` outcome contradicted by a later lookup is retained with state `CONTRADICTED`; the new evidence triggers manual resolution.
- A prior final supplier selection reopened by a late distinct external order is disputed in history, not deleted.
- A superseded candidate remains viewable; only undecided candidates may be superseded.
- A late payer declaration is visible but does not retroactively qualify the earlier attempt.

Audit records must not contain credentials, tokens or unnecessary personal data. The retained source does not define data-retention durations or masking policy; those remain `OWNER DECISION REQUIRED`.

## Business Invariants

| ID | Invariant | Status |
|---|---|---|
| INV-01 | The system serves one client and one Facebook Page; the customer interface is Messenger-only with no customer accounts or public frontend. | `CONFIRMED` |
| INV-02 | Payment confirmation is `HUMAN_ONLY`; no automatic confirmation exists under current policy. | `CONFIRMED` |
| INV-03 | SMS evidence, parsed evidence and candidate evaluation are never automatic payment proof. | `CONFIRMED` |
| INV-04 | No supplier order or supplier dispatch exists before payment confirmation. | `CONFIRMED` |
| INV-05 | Ambiguous, missing, conflicting or unverified payment evidence routes to manual review. | `CONFIRMED` |
| INV-06 | No automatic Mobile Money refund is issued on rejection, ambiguity or duplicate suspicion. | `CONFIRMED` |
| INV-07 | Customer screenshots, claims or free-text messages are not payment proof. | `CONFIRMED` |
| INV-08 | Customer-visible statuses are exactly `Refused`, `In progress` and `Delivered`; payment status is separate. | `CONFIRMED` |
| INV-09 | Supplier acceptance/receipt is not customer delivery; `Delivered` requires authoritative delivery evidence. | `CONFIRMED` |
| INV-10 | Exact payer E.164 matching applies only to declared-payer candidates; declaration alone is never proof; third-party payers are allowed; declarations are attempt-scoped, append-only and non-retroactive. | `CONFIRMED` |
| INV-11 | A purchase intent is consumed atomically; `orders.purchase_intent_id` is unique; repeat purchase requires a new flow/intent; repeated free text after consumption is conservative. | `PROPOSED` |
| INV-12 | No exactly-once claim is made for webhooks/supplier operations; inbound events are preserved when no verified stable ID exists; content digest is suspicion only. | `CONFIRMED` |
| INV-13 | No blind retry of uncertain external operations; local leases/fencing/cancellation cannot revoke an authorized request. | `CONFIRMED` |
| INV-14 | Payment confirmation verifies the canonical `operator_transaction_identity` is `VERIFIED` and `NOT_ALREADY_CONSUMED`; supporting SMS evidence rows cannot independently authorize multiple confirmations; duplicate consumption is rejected with `CANONICAL_TRANSACTION_ALREADY_CONSUMED`. | `PROPOSED` (F-02) |
| INV-15 | Supplier request identity is immutable; retries reuse identical key/reference/body/digest; mismatches are rejected before send; one `SupplierSubmission` exists per confirmed order. Re-execution of the same outbox business operation reuses its job ID/operation identity; a newly authorized dispatch attempt is a distinct business operation with its own deterministic operation identity and outbox job linked to the same immutable submission/request identity; job-handler retries never independently authorize a new transmission, and a new dispatch attempt requires explicit dispatch/reconciliation permission. | `PROPOSED` (F-09) |
| INV-16 | Path A requires verified complete-lifetime retention covering the union of all previously authorized unresolved same-key attempts and the proposed attempt using `t_last_possible_receipt` and `P_max`; an unbounded prior attempt prohibits a new retry; otherwise Path B/manual resolution applies. | `PROPOSED` (F-01) |
| INV-17 | Supplier external-order existence, per-attempt resolution, duplicate-risk window and primary submission selection are independent; the primary projection derives from the complete attempt set and stays `PROVISIONAL` while any risk/unresolved condition remains. | `PROPOSED` (F-03) |
| INV-18 | Only never-authorized attempts may be cancelled before send or cancelled for redispatch; submission/order-level cancellation atomically cancels queued dispatch work only before any attempt reaches send authorization, with exactly one winner in the cancellation/authorization race; authorized/possibly-issued attempts remain unresolved and no automatic refund occurs. | `PROPOSED` (F-10) |
| INV-19 | Candidate evaluations are deterministic and append-only; material snapshot includes canonical verification ID/version/status and all listed versions; only undecided candidates may be superseded; blocked evaluation cannot supersede; human decisions are immutable; consumed canonical identities block new confirmable candidates. | `PROPOSED` (F-13) |
| INV-20 | No external HTTP request occurs while holding domain locks. | `PROPOSED` |
| INV-21 | Durable outbox jobs are written atomically with their triggering domain state and processed by idempotent at-least-once handlers; separate deterministic jobs represent distinct business operations, not one per order or one mutable retry container. | `PROPOSED` (F-09) |
| INV-22 | Every mutable aggregate root has an explicit canonical lock-order position or append-only/insert-only classification; per-aggregate event sequences are serialized under the aggregate lock or equivalent strictly ordered mechanism. | `PROPOSED` (F-08) |
| INV-23 | Candidate, supplier primary and order customer-status projections are derived and rebuildable with `CURRENT \| DRIFT` integrity state and an audit trail; drift blocks dependent actions/notifications and never silently rewrites history; `REBUILD_ORDER_STATUS_PROJECTION` rebuilds only from immutable lifecycle events and linked evidence without inventing policy. | `PROPOSED` (F-12) |
| INV-24 | Meta outbound uses a stable logical `send_intent_id`; rendered revision changes cannot bypass an unresolved send outcome; new sends require explicit authorization rules; pre-send version/cancel boundary, `send_attempted_at_utc`, backend-observed `meta_api_response_received_at_utc`, optional inbound platform timestamps `delivered_at_utc`/`read_at_utc`, backend webhook receipt timestamp and instruction activation timing are distinct and explicit; no unconditional cross-channel ordering or delivery/read inference is made without Meta documentation. | `PROPOSED` (F-14) |
| INV-25 | No quantity restriction, currency/rounding default, expiry, retention, budget, Android choice, Meta notification strategy or real-money test is silently imposed; established catalogue/cache/margin/override/cost-check design is preserved and open parameters remain explicit. | `CONFIRMED` constraint; each open policy `OWNER DECISION REQUIRED` |
| INV-26 | No Staoky/Fondeo dependency and no LLM. | `CONFIRMED` |
| INV-27 | Purchase-intent confirmation validates offered terms; stale/expired terms cannot create an order and require re-quotation/new challenge where applicable, without an invented expiry duration. | `PROPOSED` (F-07) / expiry/requotation details `OWNER DECISION REQUIRED` |
| INV-28 | Append-only order-lifecycle events project to exact customer statuses; `Delivered` requires an authorized verification command referencing recorded authoritative delivery evidence; `Refused` trigger and delivery evidence standard remain owner decisions; late contradictory delivery evidence is appended for review with no automatic refund. | `PROPOSED` (F-05) / `OWNER DECISION REQUIRED` parameters |

## DEMO / PRODUCTION, Bridge Provenance and Handover Invariants

The following are proposed cross-cutting invariants for the reviewed two-mode architecture:

- APP_MODE is selected once at startup; domain records, outbox jobs, adapters and workers remain confined to that environment.
- DEMO synthetic payment evidence is marked demo_synthetic by the composed source adapter. A caller-supplied marker is not trusted. Production accepts only authenticated enrolled Bridge devices and never composes the synthetic source.
- DEMO and PRODUCTION use separate databases, credentials, provider bindings and worker sets. No DEMO event/credential/record can confirm a production payment or initiate a production supplier submission.
- Bridge event_id identifies one locally persisted observation. Retries preserve the exact event ID and payload bytes. Backend uniqueness is scoped to environment + authenticated device ID + Bridge event ID; raw-body digest detects event-ID payload conflicts.
- Provider row IDs are optional and may be reused; they are hints for local polling reconciliation, not permanent global SMS identities. Content fingerprints are non-unique suspicion signals only.
- HMAC authentication proves possession of an enrolled Bridge key, not the authenticity of the originating SMS or payment.
- Raw SMS evidence remains immutable and does not auto-confirm payment. HUMAN_ONLY remains mandatory in both modes.
- Disabled live ingestion blocks new production business-ingestion records but permits security nonce/audit metadata. Previously accepted identical event replays return their original durable receipt.
- Temporary policy/network failures do not discard Bridge events; local outbox retries reuse the same identity and payload. Permanent invalid payloads remain quarantined.
- AMBIGUOUS supplier/Meta outcomes prevent blind retry but do not prove that an old worker has terminated.
- A new worker generation cannot begin external side effects until old workers are proven unable to initiate new requests; unproven termination keeps the environment blocked.
- Supplier acceptance is not customer delivery; existing delivery evidence and customer-status invariants remain unchanged.

These invariants supplement, and do not weaken, F-01–F-14, canonical transaction identity rules, candidate lifecycle rules, append-only evidence and audited order-status projections.

## Related Documents

- Flows: [02-architecture-and-flows.md](02-architecture-and-flows.md)
- Data constraints, locking and recovery: [04-data-model-and-concurrency.md](04-data-model-and-concurrency.md)
- External blockers: [05-integrations-and-external-blockers.md](05-integrations-and-external-blockers.md)
- Owner decisions and proposed corrections: [06-decisions-and-roadmap.md](06-decisions-and-roadmap.md)
