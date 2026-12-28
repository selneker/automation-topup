# 07 — Synthetic Test Matrix

## Purpose and Rules

This document defines a synthetic-only test matrix for the proposed system. **No tests are executed by this documentation task.** All scenarios are `PROPOSED` test specifications until the specification is approved and a separate implementation/test authorization exists.

Rules for all scenarios:

- Use only synthetic identifiers, synthetic SMS payloads and synthetic supplier/Meta responses.
- Do not contact Shop2Topup, Meta, Mobile Money operators, Android devices, Render, Neon, cron-job.org or any external service.
- Do not use real money, real customer data, real credentials or personal transaction data.
- No test may rely on exactly-once webhook or external request delivery.
- A test whose expected behavior depends on an unresolved owner decision must assert **blocked/pending policy**, not an invented policy. Those tests cannot be finalized as executable until the decision is recorded.
- Tests should verify database state, immutable history, absence of unauthorized external calls, and the requested HTTP/lock/transaction behavior using local fakes/instrumentation.

## Source Gap

The project conversation preserves the required category names (`CONF`, `INTENT`, `TX`, `CMD`, `SUP`, `RET`, `CRASH`, `CANCEL`, `DELIVERY`, `OUTBOX`, `LOCK`, `CAND`), the rules/findings to test and the complete F-01–F-14 review corrections. It does not contain a complete earlier synthetic-test catalogue with every prior test ID and description. The matrix below is a synthetic-test specification derived from the requirements and F-01–F-14; it is not a claim that every prior scenario has been recovered verbatim. The missing original catalogue must be supplied and reconciled before test implementation. The review wording itself is not missing.

---

## CONF — Payment Confirmation and Human Authority

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| CONF-01 | A candidate has exact declared-payer E.164 match and a verified canonical transaction identity, but no human action occurs. | No payment confirmation; no supplier submission/dispatch; candidate remains for human review. | `CONFIRMED` `HUMAN_ONLY` |
| CONF-02 | Human attempts confirmation using only an evidence/event ID or an unverified/possible reference with no canonical transaction identity whose state is `VERIFIED`. | Confirmation rejected/blocked; no evidence consumption; no payment confirmation; no supplier work. Raw evidence does not substitute for a verified canonical identity. | `PROPOSED` F-02 |
| CONF-03 | Canonical identity already consumed by confirmed payment; second human confirmation references the same identity. | Rejected with `CANONICAL_TRANSACTION_ALREADY_CONSUMED`; no second supplier submission; original confirmation intact. | `PROPOSED` F-02 |
| CONF-04 | Two raw SMS evidence rows (different `sms_ingestion_event_id`/`parsed_transaction_evidence_id`) refer to the same canonical operator transaction identity; two confirmations race. | At most one confirmation succeeds; the other is rejected with `CANONICAL_TRANSACTION_ALREADY_CONSUMED`; supporting SMS rows do not independently authorize the second confirmation; no duplicate supplier order. | `PROPOSED` F-02 |
| CONF-05 | Incoming payer E.164 matches an order/customer number, but that number was never declared for the payment attempt. | Not eligible as a declared-payer candidate; no confirmable candidate/confirmation. | `CONFIRMED` declared-payer matching rule |
| CONF-06 | Attempt has an append-only payer declaration for a third-party number and no SMS/operator evidence. | No confirmable payment; declaration alone is never proof; no supplier order. | `CONFIRMED` |
| CONF-07 | Customer sends only a screenshot claim or free-text payment statement. | Not payment proof; no confirmation; conservative/manual routing. | `CONFIRMED` |
| CONF-08 | Evidence is ambiguous or a reference is missing/conflicting/unverified; operator tries to proceed. | Routed to manual review; no automatic confirmation; no supplier submission; no automatic Mobile Money refund. | `CONFIRMED` |
| CONF-09 | Payment is human-confirmed, but no authoritative delivery evidence exists. | Payment status is confirmed/updated independently; customer order is not `Delivered`; no false delivery notification. | `CONFIRMED` |
| CONF-10 | Third-party payer is declared within the attempt, exact E.164 matches and canonical evidence is verified, but no human acts. | Eligible candidate remains under human review; no automatic confirmation/supplier order; declaration remains non-proof by itself. | `CONFIRMED` / `PROPOSED` |

## INTENT — Purchase Intent and Order Creation

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| INTENT-01 | Customer deliberately starts a purchase and receives the scoped confirmation challenge. | Server creates `purchase_intent_id`; no order exists before a valid scoped confirmation. | `PROPOSED` |
| INTENT-02 | Two confirmation requests for the same intent are processed concurrently. | Exactly one order commits with unique `orders.purchase_intent_id`; the other request has no order-creating effect. | `PROPOSED` |
| INTENT-03 | Customer sends free text after the intent was already consumed. | No new order; conservative deterministic response; no implicit repeat purchase. | `PROPOSED` |
| INTENT-04 | Multiple awaiting intents exist and customer sends ambiguous free text. | No order created; conservative routing to clarification/manual policy as defined. | `PROPOSED` |
| INTENT-05 | An intent whose policy-defined expiry has passed is confirmed. | No order created; expiry/revalidation enforced according to the approved policy; re-quotation/new challenge required where applicable. Until F-07/OD-04 is decided, test asserts blocked/pending-policy behavior, not a default duration. | `OWNER DECISION REQUIRED` F-07 |
| INTENT-06 | Confirmation associates a changed order payload/terms with an existing confirmation challenge/offered-terms snapshot. | Confirmation rejected; no order; no silent change to the confirmed terms. | `PROPOSED` F-07 |
| INTENT-07 | Transaction fails/crashes before commit during intent confirmation. | Neither consumed intent nor order persists; a later valid confirmation can create at most one order. | `PROPOSED` |
| INTENT-08 | Customer deliberately completes a new purchase flow after a previous order. | New `purchase_intent_id` and new order are created through the normal flow; previous intent/order history unchanged. | `PROPOSED` |
| INTENT-09 | Between the offered-terms snapshot and confirmation, price, global default margin or a per-product override changes (including removing an override so default-margin pricing applies). | Confirmation-time validation detects stale offered terms; no order is created under the old or silently changed terms; re-quotation and a new confirmation challenge are required when applicable; original snapshot/history preserved. | `PROPOSED` F-07 |
| INTENT-10 | Between the offered-terms snapshot and confirmation, catalogue availability changes to unavailable, or current supplier cost makes the item unavailable or below cost. | Confirmation validation rejects stale/expired terms and creates no order; pre-submission supplier cost/availability check also blocks a stale submission; exact re-quote/manual handling remains blocked/pending OD-09 rather than invented. | `PROPOSED` F-07 / `OWNER DECISION REQUIRED` OD-09 |
| INTENT-11 | Catalogue/pricing configuration removes a per-product override and a quotation is made afterward; the effective price uses default-margin pricing and the configuration change is versioned/audited. | New quotation snapshot records effective default-margin pricing; a confirmation referring to an earlier snapshot with the old override price is rejected under stale terms and needs re-quotation/new challenge. | `CONFIRMED` design / `PROPOSED` F-07 |

## TX — Mobile Money SMS Ingestion and Evidence

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| TX-01 | Raw SMS delivery contains text the parser does not recognize. | Raw `sms_ingestion_event_id` is preserved; no valid payment conclusion; no confirmation/supplier order. | `PROPOSED` |
| TX-02 | Same raw SMS delivery arrives twice and no verified stable provider/device event ID exists. | Both deliveries are preserved with distinct local IDs; content fingerprint flags only `POSSIBLE_DUPLICATE_CONTENT`; neither is suppressed solely by content. | `CONFIRMED` / `PROPOSED` |
| TX-03 | Two distinct legitimate transactions have identical text/content (if possible under test fixture) and no stable IDs. | Both deliveries/evidence preserved separately; downstream canonical identity rules decide matching; no silent merge by content. | `CONFIRMED` principle |
| TX-04 | SMS lacks a usable transaction reference or has conflicting/ambiguous references. | Reference remains non-canonical; routed to review; no confirmable candidate/automatic payment. | `CONFIRMED` / `PROPOSED` |
| TX-05 | Two SMS variants normalize to the same hint key but authoritative verification is missing or conflict exists. | Match key is treated only as a hint; no canonical identity/confirmation without authoritative verification; review required. | `PROPOSED` |
| TX-06 | A reference is verified canonical in one wallet/operator scope but appears in another scope without that scope's verification. | No cross-scope canonical merge; the unverified scope remains non-canonical/review. | `PROPOSED` + `EXTERNAL VERIFICATION BLOCKER` |
| TX-07 | Payer declaration is appended after the payment attempt's qualifying window. | Declaration is recorded append-only but cannot retroactively qualify that attempt; later attempts follow their own scope. | `CONFIRMED` |
| TX-08 | New evidence arrives for an already-consumed canonical transaction after payment confirmation. | Consumed evidence blocks new confirmable candidates; prior decision/history remains immutable; no duplicate confirmation. | `PROPOSED` |
| TX-09 | Canonical verification state changes from verified to revoked/pending; candidate is re-evaluated. | Material snapshot digest (including canonical verification ID/version/status) changes; new evaluation is appended; revoked state blocks new confirmation while prior decisions/events remain immutable; revocation policy remains OD-07. | `PROPOSED` F-13 / `OWNER DECISION REQUIRED` |

## CMD — Candidate Evaluation Commands

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| CMD-01 | Same `candidate_evaluation_command_id` and same payload are submitted twice. | Second submission is a no-op/replay of the existing evaluation; no duplicate evaluation appended. | `PROPOSED` F-13 |
| CMD-02 | Same `candidate_evaluation_command_id` is reused with a changed payload. | Rejected with `CANDIDATE_EVALUATION_COMMAND_CONFLICT`; original evaluation unchanged. | `PROPOSED` F-13 |
| CMD-03 | New command ID is submitted with an unchanged input snapshot and policy/rule versions. | Deterministic `candidate_evaluation_id` is reused; no duplicate evaluation appended. | `PROPOSED` F-13 |
| CMD-04 | New command uses a changed input snapshot or policy/rule version. | New append-only evaluation is created; previous evaluation remains immutable. | `PROPOSED` F-13 |
| CMD-05 | Evaluation is blocked because canonical verification is missing/revoked, identity is consumed, or timing is ambiguous; an undecided candidate exists. | Blocked outcome is recorded; it does not silently supersede the undecided candidate, consume evidence or make the candidate confirmable; candidate remains unchanged/undecided; any later valid evaluation/decision is separate. | `PROPOSED` F-13 |
| CMD-06 | Valid evaluation tries to supersede an undecided candidate. | Supersession allowed under transition rules if not blocked/consumed; prior candidate history preserved. | `PROPOSED` F-13 |
| CMD-07 | Evaluation/command tries to supersede a candidate with an immutable human decision. | Rejected; human decision and prior evaluation remain immutable. | `PROPOSED` F-13 |
| CMD-08 | A candidate evaluation completes for a sufficiently matched candidate. | No payment confirmation, no order creation and no supplier submission/dispatch are produced by evaluation alone. | `CONFIRMED` no auto-confirm / `PROPOSED` |
| CMD-09 | New evidence/candidate creation is attempted using consumed evidence. | New confirmable candidate is blocked; consumed evidence remains recorded and non-reusable for confirmation. | `PROPOSED` F-13 |
| CMD-10 | A deterministic evaluation is retried after a database rollback/crash. | Either no partial evaluation exists or exactly one deterministic evaluation exists; retry reuses deterministic identity/no conflict with unchanged payload. | `PROPOSED` |
| CMD-11 | The material input snapshot changes one field at a time: parsed evidence version, payment-attempt version, payer-declaration version, parser version, matching-policy or rule-set version, material scope configuration, or canonical transaction verification ID/version/status. | Each change alters `input_snapshot_digest` and produces a new append-only evaluation with new deterministic identity; unchanged snapshot reuses deterministic identity; prior evaluations remain immutable. | `PROPOSED` F-13 |
| CMD-12 | A canonical identity was previously `VERIFIED` and supported a decision/event, then becomes `REVOKED`; operator attempts a new confirmation using it. | Revoked state blocks new confirmation; prior decisions/events/evidence remain immutable and visible; no automatic reversal or refund; handling of prior order remains OD-07. | `PROPOSED` F-13 / `OWNER DECISION REQUIRED` OD-07 |

## CAND — Candidate Qualification and Supersession

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| CAND-01 | Exact payer E.164 matches an attempt-declared number; other evidence conditions are valid for review. | Candidate can be created/eligible under current rules; still not proof and not confirmation. | `CONFIRMED` / `PROPOSED` |
| CAND-02 | Payer number is not declared for the attempt even though E.164 matches a known number. | Not an eligible declared-payer candidate; no auto-link/confirmable candidate. | `CONFIRMED` |
| CAND-03 | Third-party payer is declared and matches exactly; candidate is evaluated. | Candidate may be eligible, but declaration alone/evidence alone cannot confirm; human action required. | `CONFIRMED` |
| CAND-04 | Late declaration is appended for an attempt that already failed qualification. | Late declaration does not make the earlier attempt confirmable; history records both. | `CONFIRMED` |
| CAND-05 | Candidate has non-canonical/ambiguous reference or missing verification. | Candidate is not confirmable; review required; no supplier order. | `CONFIRMED` / `PROPOSED` |
| CAND-06 | Canonical verification ID/version/status is included in material snapshot; state changes verified → revoked/pending. | New snapshot/evaluation; revoked state blocks new confirmation while preserving prior decisions/events; prior decisions retained pending OD-07. | `PROPOSED` F-13 / `OWNER DECISION REQUIRED` |
| CAND-07 | Blocked evaluation attempts to supersede an undecided candidate; separate case has an immutable human decision. | No silent supersession of undecided candidate, no evidence consumption, no mutation of human decision; blocked evaluation recorded separately. | `PROPOSED` F-13 |
| CAND-08 | Two evidence rows for one canonical transaction attempt to create two confirmable candidates. | They may share canonical identity/history, but only one consumption path can succeed; second confirmation is rejected with `CANONICAL_TRANSACTION_ALREADY_CONSUMED`; no duplicate candidate confirmation effect. | `PROPOSED` F-02 |
| CAND-09 | Candidate initially undecided is superseded by a valid later evaluation; later operator views history. | New state/evaluation appended; superseded candidate and all prior evaluations remain visible and immutable. | `PROPOSED` |
| CAND-10 | Candidate projection state/version/hash is corrupted or lags immutable legal history; integrity check runs. | Projection marked `ProjectionIntegrityState = DRIFT` and drift finding recorded; dependent candidate approval/rejection, payment confirmation and supersession actions are blocked; no supplier work or evidence overwrite. | `PROPOSED` F-12 |
| CAND-11 | Audited `REBUILD_CANDIDATE_PROJECTION` runs on a drifted candidate projection with command actor/reason. | Rebuild replays immutable legal history in order, appends an audit record with before/after versions/hashes, restores `CURRENT` deterministically, never fabricates/overwrites evidence and makes no external calls. | `PROPOSED` F-12 |

## SUP — Supplier Submission and Dispatch

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| SUP-01 | Order exists but payment is not confirmed. | No supplier submission, no dispatch attempt, no supplier HTTP call, no supplier outbox job. | `CONFIRMED` |
| SUP-02 | Retry of a submission uses identical `supplier_idempotency_key`, `client_order_reference`, canonical body and `request_digest`. | Retry permitted only under operation/verified idempotency policy; immutable identity unchanged; same attempt/submission history retained. | `PROPOSED` |
| SUP-03 | Retry attempt changes any request identity field (key/reference/body/digest). | Rejected before HTTP transmission; no external call; incident/error recorded. | `PROPOSED` |
| SUP-04 | Two workers concurrently try to authorize/send the same submission. | Unique attempt/token and conditional transition allow at most one send authorization; no duplicate external request; loser does not send. | `PROPOSED` |
| SUP-05 | `RESERVED_NOT_AUTHORIZED` attempt is cancelled before authorization. | Transitions to `CANCELLED_BEFORE_SEND`; no HTTP request; terminal for that attempt. | `PROPOSED` F-10 |
| SUP-06 | Attempt is authorized or potentially issued; operator/worker attempts cancellation or redispatch. | Cannot transition to `CANCELLED_BEFORE_SEND`/`REDISPATCH_CANCELLED_BEFORE_SEND`; remains unresolved/possibly issued; no new dispatch without permitted reconciliation policy. | `PROPOSED` F-10 |
| SUP-07 | Supplier response accepts with external order ID. | Attempt resolution becomes `ACCEPTED_EXTERNAL_ORDER(EXT-ID)`; receipt evidence preserved; not `Delivered`; primary may still be `PROVISIONAL` under F-03 conditions. | `PROPOSED` |
| SUP-08 | Supplier response accepts or reports duplicate without an external order ID. | Remains `UNRESOLVED_MISSING_EXTERNAL_ORDER_ID`; external ID is never inferred from receipt alone; authoritative lookup resolution path required; not terminal. | `PROPOSED` F-04 |
| SUP-09 | Supplier returns definitive rejection. | Attempt resolution `REJECTED_DEFINITIVE`; evidence-only lookup may be recorded; no automatic refund; no blind redispatch. | `PROPOSED` |
| SUP-10 | After definitive rejection, authoritative lookup returns `FOUND`. | `MANUAL_ESCALATED` with `CONTRADICTORY_SUPPLIER_EVIDENCE` and `REJECTION_NOT_DEFINITIVE` → `MANUAL_RESOLUTION_REQUIRED`; original rejection retained as `CONTRADICTED`; all evidence preserved. | `PROPOSED` |
| SUP-11 | Verified Path A idempotency covers same-order acceptance and reconciliation returns idempotent acceptance. | Append `IDEMPOTENT_ACCEPTANCE_RECONCILED`; no automatic duplicate incident for same-order acceptance; no duplicate order. | `PROPOSED` |
| SUP-12 | Supplier evidence shows a distinct external order, or idempotency guarantee is contradicted. | Duplicate incident/manual escalation; `DUPLICATE_RISK_ESCALATED`; no further dispatch; prior history retained, not deleted. | `PROPOSED` |
| SUP-13 | One attempt is accepted while another attempt is authorized/unresolved or duplicate-risk window is open; specifically D1 is rejected while D2 is authorized/unresolved. | Submission primary remains `PROVISIONAL`; per-attempt result does not make submission terminal; external-order existence, duplicate risk and primary selection remain separate; both attempts visible. | `PROPOSED` F-03 |
| SUP-14 | Path A retention check with unbounded `t_last_possible_receipt`, `t_ret_expiry <= t_last_possible_receipt + P_max`, or no verified finite lifetime bound (cross-ref `RET-RETRY-GATE-1`). | Path A unavailable; no automatic same-key retry/recovery for unresolved authorized attempt; Path B/manual fallback. | `PROPOSED` F-01 |
| SUP-15 | Path A retention/complete-lifetime coverage verified; late response arrives after `t_ret_expiry` within late-response window and request receipt/processing was covered (cross-ref `RET-LATE-RESPONSE`). | Late evidence is recorded and routed without dropping it or making unsafe automatic assumptions; no blind redispatch; route according to approved Path A/B rules. | `PROPOSED` F-01 |
| SUP-16 | Immediately before supplier submission, current supplier cost/availability check detects changed cost, unavailability or below-cost condition relative to offered terms. | System does not silently submit under stale terms; exact re-quote/manual handling remains blocked/pending OD-09; supplier API capability remains unverified. | `CONFIRMED` check design / `PROPOSED` F-07 / `OWNER DECISION REQUIRED` OD-09 / `EXTERNAL VERIFICATION BLOCKER` |

## RET — Supplier Reconciliation and Late Responses

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| RET-01 | `RECONCILED_EXISTS` establishes an external order while another dispatch attempt remains unresolved. | Attempts remain independently visible; unresolved attempt still requires resolution; primary stays `PROVISIONAL` per F-03. | `PROPOSED` |
| RET-02 | `RECONCILED_ABSENT` exists, then a late supplier response indicates acceptance; another attempt could still be transmitted and verified Path A conditions are not satisfied in a second subcase. | Preserve earlier absence evidence; record contradiction; route deterministically to `CONTRADICTORY_ACCEPTANCE_CONFIRMED` only when safe; when another attempt could still transmit without verified Path A coverage, prohibit the unsafe transition, preserve evidence and escalate/remain unresolved. | `PROPOSED` F-06 |
| RET-03 | `RECONCILED_ABSENT` exists, then an authoritative lookup returns `FOUND`; another attempt could still be transmitted and verified Path A conditions are not satisfied in a second subcase. | Preserve earlier absence evidence; record contradiction; route deterministically to `RECONCILIATION_FOUND` only when safe; otherwise prohibit unsafe transition, preserve evidence and escalate/remain unresolved. | `PROPOSED` F-06 |
| RET-04 | Authoritative lookup times out/errors or returns an unknown/non-authoritative result. | Order/submission remains unresolved/`PROVISIONAL`; no assumption of absent or found; no blind dispatch/retry. | `PROPOSED` |
| RET-05 | Late acceptance evidence contradicts an earlier rejection. | Contradiction recorded, existing rejection retained/`CONTRADICTED`, manual review required. | `PROPOSED` |
| RET-06 | Duplicate-risk window is `OPEN`. | No terminal/final supplier projection; closure requires the defined manual/policy rule; no automatic closing based only on elapsed time. | `PROPOSED` / `OWNER DECISION REQUIRED` |
| RET-07 | Supplier response arrives after retention expiry within late-response window with covered request receipt/processing (cross-ref `RET-LATE-RESPONSE`). | Recorded as late evidence; no silent drop; Path B/manual escalation as applicable; no blind redispatch. | `PROPOSED` F-01 |
| RET-08 | Stored supplier projection differs from deterministic replay of immutable events. | Projection marked `DRIFT`; drift finding recorded; audited supplier rebuild command (for example `REBUILD_SUPPLIER_SUBMISSION_PROJECTION`) replays immutable legal events in order, appends audit record with before/after version/hash, preserves history, never fabricates/overwrites evidence, and makes no supplier/Meta calls. | `PROPOSED` F-12 |
| RET-09 | Late distinct external order is discovered after a prior final selection. | Duplicate incident reopens; prior final selection is disputed in history, not deleted; manual resolution; no further dispatch. | `PROPOSED` |
| RET-10 | Supplier submission projection is `DRIFT`; worker/operator attempts dispatch authorization or supplier resolution action. | Action blocked while `ProjectionIntegrityState = DRIFT`; no external HTTP; only audited supplier-projection rebuild/review can restore `CURRENT`. | `PROPOSED` F-12 |
| RET-11 | D1 was accepted with `EXT-A`; D2 was accepted without external order ID; an authoritative lookup identifying D2/its key under valid applicable Path A conditions resolves D2 to the same `EXT-A` as D1. | D2 attempt resolution records the same `EXT-A`; verified Path A same-order acceptance does not automatically create a duplicate incident; primary projection derives from the complete attempt set; no external ID inference from receipt alone. | `PROPOSED` F-04 |
| RET-12 | Authoritative lookup returns absent/not found or is inconclusive (including not-yet-visible semantics). | Attempt remains unresolved/`UNRESOLVED_MISSING_EXTERNAL_ORDER_ID`; no assumption of definitive absence or found; submission not made terminal; no blind retry. | `PROPOSED` F-04 |
| RET-13 | Authoritative lookup returns multiple results for one lookup/attempt. | All lookup evidence preserved; no arbitrary primary selection; duplicate/manual/incident review required; submission remains provisional/unresolved as applicable. | `PROPOSED` F-04 |
| RET-14 | Authoritative lookup returns contradictory results, or does not identify the specific attempt/key or supplies no non-null external order ID. | Specific attempt cannot be resolved by that lookup; contradiction/insufficiency preserved; route to manual/incident review; never infer an external ID from receipt or guess a selection. | `PROPOSED` F-04 |
| RET-15 | After `RECONCILED_ABSENT`, a late acceptance response or authoritative lookup `FOUND` arrives while another attempt could still be transmitted and verified Path A coverage is absent; also the covered-Path-A branch where safe. | Uncovered branch: unsafe transition prohibited, earlier absence evidence and new contradiction preserved, unresolved/manual escalation. Covered Path A branch: safe deterministic route per F-06 with prior evidence preserved. | `PROPOSED` F-06 |
| RET-16 | Authoritative lookup identifies the specific attempt/key and supplies a non-null external order ID, but applicable Path A conditions are not valid (for example capability unverified or coverage unsafe). | Lookup evidence is preserved, but the specific attempt is not resolved to an external order by that invalid/unverified lookup; route to manual/unresolved handling without unsafe automatic selection or dispatch. | `PROPOSED` F-04 |
| RET-RETRY-GATE-1 | D1 was authorized and remains unresolved with unbounded `t_last_possible_receipt`; authorization of same-key D2 is requested. | D2 authorization is prohibited; no HTTP request; Path A unavailable for unresolved authorized attempt; Path B/manual fallback; D1 evidence preserved. | `PROPOSED` F-01 |
| RET-RETRY-GATE-2 | D1 is resolved; a fully covered new same-key D2 is proposed. Subcase A: all other Path A requirements (scope, request identity, concurrency semantics, union retention `t_ret_expiry > t_last_possible_receipt + P_max`, or approved indefinite/complete-lifetime/rejection mechanism) hold. Subcase B: one other Path A requirement fails. | Subcase A: D2 may be authorized under Path A using identical key/reference/body/digest. Subcase B: D2 authorization prohibited; no HTTP; Path B/manual fallback. | `PROPOSED` F-01 |
| RET-RETENTION-BOUNDARY | Precise retention boundary: D1 transmission occurs before `t_ret_expiry`, but supplier receipt/processing occurs after `t_ret_expiry`. | Retention coverage fails because receipt/processing is after expiry; Path A unavailable; no same-key retry authorized despite transmission being before expiry; evidence/incident preserved. | `PROPOSED` F-01 |
| RET-LATE-RESPONSE | Late response: supplier receipt/processing was validly covered within retention (all F-01 conditions met), but the backend HTTP response arrives after `t_ret_expiry` within the approved late-response window. | Response is recorded as late/reconciliation evidence and routed per approved Path A/late-response rules; no silent drop, no blind retry and no unsafe automatic assumption; prior attempt history preserved. | `PROPOSED` F-01 |

## CRASH — Crash Recovery and Stale Workers

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| CRASH-01 | Domain transaction commits, then the process crashes before outbox processing. | Durable outbox job remains; later processing applies the business effect idempotently; no lost work. | `PROPOSED` |
| CRASH-02 | Worker claims an outbox job then crashes before handler/local transition. | Job can be safely reclaimed under policy; no external HTTP occurs without a committed send authorization. | `PROPOSED` |
| CRASH-03 | Worker crashes after supplier send authorization but before response persistence. | Attempt remains authorized/possibly issued; recovery does not cancel/redispatch; reconcile under F-01/B rules. | `CONFIRMED` principle / `PROPOSED` |
| CRASH-04 | Worker is paused after send authorization and resumes after an arbitrarily long delay. | Treated as possible transmission; no expired-lease proof of non-transmission; Path A unavailable and same-key retry prohibited while `t_last_possible_receipt` is unbounded (`RET-RETRY-GATE-1`); no blind resend. | `CONFIRMED` principle / `PROPOSED` F-01 |
| CRASH-05 | Crash occurs during intent confirmation before commit. | No partial order/consumed intent; later valid confirmation creates at most one order. | `PROPOSED` |
| CRASH-06 | Crash occurs during candidate evaluation commit. | Either no evaluation or one complete deterministic evaluation exists; no partial mutation/supersession; retry deterministic. | `PROPOSED` F-13 |
| CRASH-07 | Crash occurs while recording supplier receipt/evidence. | No partial projection accepted; retry/idempotency records evidence once; attempt resolution/projection consistent. | `PROPOSED` |
| CRASH-08 | Crash occurs during Meta outbound after send authorization before outcome persistence. | Send outcome remains unresolved (`SEND_OUTCOME_UNKNOWN`); old attempt preserved; version change rejected; no blind resend. | `PROPOSED` F-14 |

## CANCEL — Pre-Dispatch Cancellation

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| CANCEL-01 | Operator cancels a `RESERVED_NOT_AUTHORIZED` supplier attempt. | State becomes `CANCELLED_BEFORE_SEND`; no HTTP request; cancellation recorded. | `PROPOSED` F-10 |
| CANCEL-02 | Cancel requested while attempt is `SEND_AUTHORIZED_TRANSMISSION_UNPROVEN` or possibly issued. | Cancel-as-never-sent rejected; attempt remains unresolved; no redispatch; manual/reconciliation required. | `PROPOSED` F-10 |
| CANCEL-03 | `REDISPATCH_CANCELLED_BEFORE_SEND` requested on never-authorized vs authorized attempt. | Allowed only for never-authorized attempt; rejected for authorized/possibly-issued attempt; no new send in the rejected case. | `PROPOSED` F-10 |
| CANCEL-04 | Cancellation requested while another attempt for the submission is authorized/unresolved. | Submission cannot become terminal; no further dispatch while duplicate risk/attempt remains unresolved; cancellation cannot prove non-transmission; no automatic refund. | `PROPOSED` F-03/F-10 |
| CANCEL-05 | Crash occurs during cancellation transaction before/after commit. | Before commit: attempt remains reserved and no HTTP occurs. After commit: `CANCELLED_BEFORE_SEND` persists and no HTTP occurs. | `PROPOSED` |
| CANCEL-06 | Cancellation attempted after supplier receipt confirmed or possibly issued. | History/projection not erased; no false cancellation; routes to manual/incident policy if needed; no automatic refund. | `PROPOSED` |
| CANCEL-07 | Authorized submission/order-level cancellation requested before any attempt reaches send authorization; queued supplier-dispatch outbox job and never-authorized attempts exist. | In one atomic transaction the queued dispatch job is cancelled and all never-authorized attempts become `CANCELLED_BEFORE_SEND`; actor, reason and immutable audit evidence recorded; no HTTP occurs; history preserved. | `PROPOSED` F-10 |
| CANCEL-08 | Submission/order-level cancellation requested after an attempt has reached send authorization. | Cancellation cannot atomically cancel the queued dispatch as pre-send or prove non-transmission; attempt remains authorized/possibly issued; cancellation logged/rejected as too late; conservative reconciliation/manual handling; no automatic Mobile Money refund. | `PROPOSED` F-10 |
| CANCEL-09 | Concurrent race: cancellation transaction and dispatch authorization transaction act on the same submission/attempt/job. | Canonical locks/conditional transitions allow exactly one winner. If cancellation wins: job cancelled, attempt `CANCELLED_BEFORE_SEND`, no HTTP. If authorization wins: attempt remains authorized/possibly issued, cancellation rejected/recorded, conservative/manual handling, no automatic refund. | `PROPOSED` F-10 |

## DELIVERY — Customer Status and Notifications

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| DELIVERY-01 | Supplier accepts/processes order, but no authoritative delivery evidence exists. | Customer is not shown `Delivered`; no delivery-complete notification; supplier acceptance is not delivery proof. | `CONFIRMED` |
| DELIVERY-02 | Approved authoritative delivery evidence is recorded and an authorized verification command references it. | Append-only lifecycle event records command/actor/evidence; order projection may become `Delivered`; customer notification may be sent per approved policy; payment status unchanged. Without the authorized command, supplier acceptance or evidence alone is insufficient. | `CONFIRMED` rule / `PROPOSED` F-05 / `OWNER DECISION REQUIRED` evidence standard |
| DELIVERY-03 | Supplier-side status says delivered but does not satisfy the owner-approved evidence standard. | Remains not `Delivered`; evidence is recorded but no false customer delivery status. | `CONFIRMED` rule |
| DELIVERY-04 | A payment rejection or supplier rejection attempts to trigger automatic customer-visible `Refused`. | Blocked/pending policy: no implicit `Refused` trigger until F-05/OD-02 defines it; internal/payment state may record rejection separately. | `OWNER DECISION REQUIRED` F-05 |
| DELIVERY-05 | Meta send has `SEND_OUTCOME_UNKNOWN`; code attempts to change rendered message/version (`client_message_key`) and resend. | Rejected with `SEND_INTENT_UNRESOLVED_VERSION_BYPASS`; previous attempt preserved; no new send. | `PROPOSED` |
| DELIVERY-06 | A new logical send is proposed with human authorization, linkage to business operation, audit and separate-send rules satisfied. | New `send_intent_id` allowed only under those rules; old attempt/history remains; no Meta idempotency/delivery assumption. Status of Meta guarantees remains blocked. | `PROPOSED` / `EXTERNAL VERIFICATION BLOCKER` |
| DELIVERY-07 | Meta API accepts a message or reports a read receipt. | Only message outcome is recorded; order is not marked `Delivered` from Meta acceptance/read alone. | `CONFIRMED` rule / Meta semantics `EXTERNAL VERIFICATION BLOCKER` |
| DELIVERY-08 | Duplicate or out-of-order Meta delivery/read webhooks arrive; platform event occurrence timestamps and backend `meta_webhook_received_at_utc` values differ, and webhook arrival order differs from platform event occurrence order. | Inbound events preserved/processed idempotently with platform event timestamps and backend webhook receipt times kept distinct; no duplicate incorrect order-status progression or regression of customer-visible progress; arrival order is not treated as occurrence order. | `PROPOSED` F-14 / Meta ordering `EXTERNAL VERIFICATION BLOCKER` |
| DELIVERY-09 | Order has a payment status and customer status; operator views both. | Customer-visible status is one of exactly `Refused`, `In progress`, `Delivered`; payment status is separate and not substituted. | `CONFIRMED` |
| DELIVERY-10 | Pre-send revision/cancellation attempted after the local send boundary (or before it once F-14 boundary is approved). | Before the approved boundary: allowed only under policy. At/after boundary: rejected; cannot bypass `SEND_OUTCOME_UNKNOWN`; old attempt preserved. Until F-14/OD-11 defines the boundary, test asserts blocked/pending policy. | `PROPOSED` F-14 / `OWNER DECISION REQUIRED` |
| DELIVERY-11 | Outbound Meta attempt records `send_attempted_at_utc`, then backend receives API response and persists `meta_api_response_received_at_utc` and `meta_message_id` when provided; separate inbound webhook preserves optional platform event timestamps `delivered_at_utc`/`read_at_utc` distinct from backend `meta_webhook_received_at_utc`. Also tested: missing/failed response, missing optional platform timestamps, differing platform event vs webhook receipt timestamps, webhook arrival order differing from platform occurrence order, and API-response receipt vs delivery/read webhook receipt without authoritative Meta ordering evidence. | Same-attempt local ordering `send_attempted_at_utc` ≤ backend-observed `meta_api_response_received_at_utc` when response received; response timestamp is backend-observed API response receipt, not Meta internal acceptance or presentation/viewing proof. `delivered_at_utc`/`read_at_utc` are optional platform event-occurrence values kept separate from `meta_webhook_received_at_utc`; no unconditional ordering is imposed between API-response receipt and delivery/read webhook receipt/event without authoritative Meta documentation. Missing/failed response leaves send outcome unresolved without inventing a timestamp/message ID; missing/ambiguous/contradictory timestamps preserve evidence and do not prove presentation/viewing or top-up delivery. | `PROPOSED` F-14 / Meta semantics and event ordering `EXTERNAL VERIFICATION BLOCKER` |
| DELIVERY-12 | Instruction message API response fails to persist, so instruction cycle is not activated; separate case persists successful response plus `meta_api_response_received_at_utc` and then transaction evidence arrives with an interval beginning before, overlapping or ambiguously timed relative to activation. | Without persisted successful response the cycle is not active/usable. With activation, evidence interval beginning before/overlapping/ambiguous timing requires manual review rather than automatic confirmation; only wholly after activation proceeds under other matching rules. | `PROPOSED` F-14 |
| DELIVERY-13 | Meta delivery/read events are missing, delayed or absent for an accepted outbound message; optional platform timestamps `delivered_at_utc`/`read_at_utc` are not present even though backend webhook receipt time may exist. | No delivery/read guarantee or customer presentation/viewing is inferred from API acceptance, backend webhook receipt or timestamp absence; message/order top-up delivery state is not falsely advanced; missing evidence is recorded/observable without assuming success or failure. | `PROPOSED` F-14 / Meta semantics `EXTERNAL VERIFICATION BLOCKER` |
| DELIVERY-14 | Order was projected `Delivered` via authorized verification command and recorded authoritative delivery evidence; later contradictory delivery evidence arrives. | Prior `order_lifecycle_events`, delivery evidence and verification command remain immutable; new correction/review event appends referencing the contradiction; no automatic Mobile Money refund; resulting customer-status change/handling follows explicit approved policy (blocked/pending until OD-02/OD-03). | `PROPOSED` F-05 / `CONFIRMED` no automatic refund |
| DELIVERY-15 | Authorized verification command is missing or unauthorized; supplier acceptance/processing or unverified evidence alone attempts to project `Delivered`. | Order is not projected `Delivered`; no delivery notification; rejected/blocked action is recorded without inventing a trigger or evidence standard. | `CONFIRMED` rule / `PROPOSED` F-05 / `OWNER DECISION REQUIRED` parameters |
| DELIVERY-16 | Order customer-status projection state/version/hash is corrupted or lags immutable `order_lifecycle_events`; integrity check runs, then audited `REBUILD_ORDER_STATUS_PROJECTION` runs with actor/reason. | Projection marked `ProjectionIntegrityState = DRIFT` and drift recorded; while `DRIFT`, projection advancement/order-status mutation, projection-dependent customer-status notifications and actions relying on projected status are blocked; no supplier/Meta call or evidence overwrite. Rebuild replays only immutable order lifecycle events and linked evidence in order, appends audit record with before/after versions/hashes, preserves prior events/decisions, restores `CURRENT` deterministically, and invents no `Refused` trigger or delivery policy. | `PROPOSED` F-12 |

## OUTBOX — Durable Jobs and Event Projection

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| OUTBOX-01 | Domain transaction changes state and enqueues job; transaction commits; then transaction rolls back in separate case. | Commit: state + job both present. Rollback: neither present. | `PROPOSED` |
| OUTBOX-02 | Two distinct business operations occur for one order; same operation is enqueued twice by replay. | Distinct operations get distinct deterministic jobs keyed by operation identity; duplicated enqueue does not create a second business operation/job identity; one mutable job is not reused as a retry container for different operations. | `PROPOSED` F-09 |
| OUTBOX-03 | Worker claims job and handler is about to call supplier/Meta HTTP endpoint. | Claim transaction is short/outbox-only and committed; no domain locks held when HTTP is invoked; instrumentation confirms. | `PROPOSED` |
| OUTBOX-04 | Same job is delivered/executed twice by at-least-once handling. | Local business effect remains idempotent (one domain transition/record); no duplicate supplier send or duplicate confirmation. | `CONFIRMED` no exactly-once / `PROPOSED` mechanism |
| OUTBOX-05 | Handler times out during external supplier call; outcome unknown. | Job/handler records unknown outcome; no blind retry; supplier attempt remains unresolved and follows Path A/B/manual rules. | `CONFIRMED` no blind retry / `PROPOSED` |
| OUTBOX-06 | Worker crashes after claim before local state transition/HTTP authorization. | Job reclaimed safely under policy; no external HTTP before send authorization; no lost domain work. | `PROPOSED` |
| OUTBOX-07 | Projection receives an event with an `event_seq` gap/out-of-order. | Projection does not skip ahead; advancement pauses/flags and triggers reconciliation/rebuild as defined. | `PROPOSED` F-08 |
| OUTBOX-08 | Authoritative events are applied in order; same event is replayed. | Events apply in `event_seq` order; duplicate application is idempotent; last applied sequence advances only transactionally. | `PROPOSED` F-08 |
| OUTBOX-09 | One confirmed order triggers supplier submission plus separate later lookup/reconciliation and customer-notification operations; confirmation/outbox delivery is replayed. | Exactly one `SupplierSubmission` exists for the confirmed order and keeps the immutable supplier request identity; each distinct operation gets its own deterministic outbox job (not one per order and not one mutable retry container); replay/re-execution of the same operation does not create a new operation or second submission; separately authorized new dispatch attempts are covered by OUTBOX-10. | `PROPOSED` F-09 |
| OUTBOX-10 | Contrast: (a) re-execution of the same supplier-dispatch job by duplicate delivery/handler retry; (b) creation of a distinct, newly authorized supplier dispatch-attempt job when dispatch/reconciliation rules permit it; (c) a proposed new dispatch attempt when the supplier retry gate (F-01) is not satisfied. | Same-job re-execution reuses original job ID/operation identity and never independently authorizes a new supplier transmission or changes key/client reference/body/digest. A distinct authorized dispatch attempt is a new business operation with its own deterministic operation identity/outbox job linked to the same immutable `SupplierSubmission`/stable request identity. When the retry gate is not satisfied, no new dispatch attempt is authorized and no HTTP occurs; Path B/manual fallback preserves evidence. | `PROPOSED` F-09 / F-01 |

## LOCK — Concurrency, Lock Order and Event Sequence

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| LOCK-01 | Concurrent transactions perform payment confirmation, supplier evidence update and outbox claim on overlapping records. | Locks acquired in canonical order; no deadlock/inversion; consistent committed state; one confirmation consumption. | `PROPOSED` F-08 |
| LOCK-02 | Instrument representative multi-entity operations and record lock acquisition order. | Every operation acquires shared mutable locks in the approved canonical order; conflicts retry from transaction start rather than replaying external calls. | `PROPOSED` F-08 |
| LOCK-03 | Payment confirmation transaction reaches point of enqueuing supplier work while HTTP mock is instrumented. | No supplier HTTP call occurs in transaction; HTTP happens only after commit/lock release. | `PROPOSED` |
| LOCK-04 | Extended canonical order includes new entities (admin command records, catalogue/margin data, purchase challenges, order lifecycle projection, candidate/evaluation/operator identity, supplier observations/incidents/verification, Meta records, Android/SMS evidence). Concurrent operations touching these entities. | No lock inversion/deadlock; relative order of original entities preserved; every mutable aggregate root has an explicit position or append-only/insert-only classification; all approved positions enforced. | `PROPOSED` F-08 |
| LOCK-05 | Concurrent transactions append events to the same stream and to different streams. | Same stream: unique monotonic `event_seq` allocated serially under owning aggregate lock or equivalent strictly ordered mechanism without duplicate; different streams: no global sequence bottleneck/required cross-stream ordering. | `PROPOSED` F-08 |
| LOCK-06 | Projection event sequence has a gap or receives a sequence out of order. | Projection blocks/flags gap; does not apply later sequence as if prior events existed. | `PROPOSED` F-08 |
| LOCK-07 | Outbox worker claims a job while another transaction updates domain rows. | Claim locks only outbox job; domain operations continue under their own locks; no long-held domain lock by claim. | `PROPOSED` |
| LOCK-08 | Two concurrent confirmations target same purchase intent or same canonical transaction identity. | One succeeds; competing one fails/no-ops with unique/consumption conflict (`CANONICAL_TRANSACTION_ALREADY_CONSUMED` for identity); no duplicate order/supplier submission. | `PROPOSED` F-02/INTENT |
| LOCK-09 | Catalogue synchronization/pricing update runs concurrently with order confirmation/payment/supplier operations. | Catalogue transaction locks only catalogue/margin scope and commits without holding catalogue locks while acquiring order/payment/supplier locks; confirmation-time validation acquires catalogue/margin first then domain locks in canonical order; no deadlock/inversion. | `PROPOSED` F-08/F-07 |
| LOCK-10 | Concurrent operations mutate purchase confirmation challenges, order lifecycle projection, supplier incident records, Meta attempt rows, SMS ingestion and admin command records. | All mutable roots follow explicit canonical positions and append-only/insert-only records do not take mutable row-lock positions; per-aggregate event sequences stay serialized; no inversion/deadlock. | `PROPOSED` F-08 |

## Coverage Mapping to Findings

| Finding | Primary synthetic scenarios |
|---|---|
| F-01 | RET-RETRY-GATE-1, RET-RETRY-GATE-2, RET-RETENTION-BOUNDARY, RET-LATE-RESPONSE, SUP-14, SUP-15, RET-07, CRASH-04, OUTBOX-10 |
| F-02 | CONF-02, CONF-03, CONF-04, CAND-08, TX-08, LOCK-08 |
| F-03 | SUP-13 (including D1 rejected/D2 authorized-unresolved), RET-01, CANCEL-04 |
| F-04 | SUP-08, RET-11, RET-12, RET-13, RET-14, RET-16 |
| F-05 | DELIVERY-02, DELIVERY-04, DELIVERY-14, DELIVERY-15 (plus blocked order-lifecycle mapping tests pending owner definition) |
| F-06 | RET-02, RET-03, RET-15 |
| F-07 | INTENT-05, INTENT-06, INTENT-09, INTENT-10, INTENT-11, SUP-16 |
| F-08 | LOCK-01, LOCK-02, LOCK-04, LOCK-05, LOCK-09, LOCK-10, OUTBOX-07, OUTBOX-08 |
| F-09 | OUTBOX-02, OUTBOX-09, OUTBOX-10 |
| F-10 | SUP-05, SUP-06, CANCEL-01–CANCEL-09 |
| F-11 | Not a runtime behavior; complete placement-map review checklist in 04 and 06 |
| F-12 | RET-08, RET-10, CAND-10, CAND-11, DELIVERY-16 |
| F-13 | CMD-05–CMD-07, CMD-11, CMD-12, CAND-06, CAND-07, TX-09 |
| F-14 | DELIVERY-05, DELIVERY-06, DELIVERY-08, DELIVERY-10, DELIVERY-11, DELIVERY-12, DELIVERY-13, CRASH-08 |

## MODE — DEMO / PRODUCTION Isolation and Startup

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| MODE-01 | Missing/invalid APP_MODE or database guard mismatch. | Startup refused before listener/worker activation. | PROPOSED |
| MODE-02 | DEMO starts with either live financial flag true; production lacks required credentials. | Startup refused; no fallback. | PROPOSED |
| MODE-03 | DEMO Page/provider binding is supplied to production composition. | Adapter initialization refused; no live request. | PROPOSED |
| MODE-04 | Full DEMO flow with instrumented supplier client. | Shared domain flow executes; zero Shop2Topup requests and simulated labels remain visible. | PROPOSED |
| MODE-05 | Synthetic event submitted to production ingress or live Bridge event submitted to DEMO. | Rejected with no cross-environment business record. | PROPOSED |
| MODE-06 | Live payment ingestion or supplier dispatch disabled. | Relevant side effect rejected before HTTP; blocked work remains visible. | PROPOSED |
| MODE-07 | Mode/live flags changed at runtime or invalid config used on restart. | No runtime switch; invalid restart fails closed. | PROPOSED |
| MODE-08 | Equivalent domain use cases run with both adapter compositions. | Identical domain decisions; adapters produce mode-appropriate effects. | PROPOSED |
| MODE-09 | Stale worker tries to claim/authorize after generation advance. | Claim/authorization rejected; no external request. | PROPOSED |
| MODE-10 | Production starts with flags disabled without partial-operation approval. | Unapproved partial mode rejected. | PROPOSED |
| MODE-11 | Production Page traffic enabled before release approval. | Deployment gate prevents traffic. | PROPOSED |
| MODE-12 | Non-allowlisted actor interacts with DEMO test Page. | Inbound not processed; outbound refused. | PROPOSED |

## BRIDGE — Normalized Event Contract and Durable Acknowledgement

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| BRIDGE-01 | Event accepted, ACK lost, same ID/payload retried with fresh nonce. | One raw event; replay returns original durable receipt. | PROPOSED |
| BRIDGE-02 | Same device/event ID submitted with changed raw payload. | 409 event_id_conflict; original immutable. | PROPOSED |
| BRIDGE-03 | Distinct event IDs with identical content. | Both preserved; fingerprint only flags possible duplicate content. | PROPOSED |
| BRIDGE-04 | SIM metadata or provider timezone absent/ambiguous. | Nullable/unknown; no SIM or transaction-time inference. | PROPOSED |
| BRIDGE-05 | Tampered body, wrong key, stale timestamp, nonce replay or revoked device. | Rejected before business ingestion; audit redacted. | PROPOSED |
| BRIDGE-06 | Timeout after backend commit and before Bridge receives ACK. | Retry uses same identity/payload; one ingestion record. | PROPOSED |
| BRIDGE-07 | Invalid JSON, unsupported schema, duplicate JSON keys or oversized body. | Permanent rejection; no truncation/partial event. | PROPOSED |
| BRIDGE-08 | Missing/stale heartbeat, permission failure or backlog. | Health alert; no payment confirmation. | PROPOSED |
| BRIDGE-09 | HMAC key rotation with pending outbox, then old key/device revocation. | Approved overlap works; revoked key rejected; pending events retained. | PROPOSED |

## POLL — Android SMS Polling and Observation Ledger

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| POLL-01 | Repeated overlapping polls return the same current provider row. | One observation/event ID; no duplicate outbox entry. | PROPOSED |
| POLL-02 | Two provider rows have identical content but distinct row IDs. | Two observations and IDs; content fingerprint is non-unique. | PROPOSED |
| POLL-03 | Provider row ID is reused with a changed fingerprint. | Previous event immutable; new observation created. | PROPOSED |
| POLL-04 | SMS deleted after durable observation, or before first poll. | Persisted event uploads; pre-observation deletion is unrecoverable. | PROPOSED |
| POLL-05 | Crash before commit, after commit/before send, and after send/before ACK. | No pre-commit send; committed events resume with same ID/payload. | PROPOSED |
| POLL-06 | Pagination overlap, page failure and deletion-induced offset shift. | Persisted rows not duplicated; unsafe coverage flagged; checkpoint never skips unpersisted rows. | PROPOSED |
| POLL-07 | Provider row ID absent or duplicated in one response. | No content-only dedupe; operator-visible anomaly. | PROPOSED |
| POLL-08 | Local store fills while SMS arrives. | storage_exhausted; no unsafe checkpoint advancement; recovery resumes from last safe checkpoint. | PROPOSED |

## AUTH — Bridge HMAC and Replay Protection

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| AUTH-01 | Valid canonical HMAC over exact method/path/headers/body digest. | Authenticated; schema processing may continue. | PROPOSED |
| AUTH-02 | One-byte body/path/header tampering, wrong key, stale timestamp or reused nonce. | Rejected; nonce reservation atomic and logs redacted. | PROPOSED |
| AUTH-03 | Key rotation overlap, device/key revocation and TLS certificate failure. | Only active approved keys work; revocation/TLS failure fail closed. | PROPOSED |

## INGEST — Raw Event Idempotency and Live-Ingestion Policy

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| INGEST-01 | First valid live event with ingestion enabled. | Raw event and durable receipt commit before success. | PROPOSED |
| INGEST-02 | Accepted event ACK lost and exact payload retried. | 200 replayed; no duplicate. | PROPOSED |
| INGEST-03 | New valid event while live ingestion disabled. | 503; security writes allowed, zero business-ingestion/financial-domain writes. | PROPOSED |
| INGEST-04 | Permanent malformed event while ingestion disabled. | Permanent 4xx and quarantine; not temporary policy block. | PROPOSED |
| INGEST-05 | Blocked event replayed after controlled reactivation. | Same ID/payload accepted; no automatic confirmation/order. | PROPOSED |
| INGEST-06 | Previously accepted event loses ACK; ingestion disabled before retry. | 200 replayed; no second business record. | PROPOSED |
| INGEST-07 | Same event ID with changed payload while disabled. | 409 event_id_conflict; original unchanged. | PROPOSED |
| INGEST-08 | New valid event while disabled. | 503; only nonce/security metadata may be written. | PROPOSED |
| INGEST-09 | Accepted event replayed after reactivation. | 200; no duplicate/automatic confirmation/order. | PROPOSED |
| INGEST-10 | Bridge retries with fresh nonce/signature but same ID/body; then reuses nonce. | Fresh attempt follows idempotency; reused nonce returns 401. | PROPOSED |
| INGEST-11 | Concurrent identical/changed payload requests race on insert. | Unique constraint + reread: replay for same digest, conflict for changed digest. | PROPOSED |
| INGEST-12 | Existing event with identical raw body and valid schema. | 200 replayed; no second event. | PROPOSED |
| INGEST-13 | Existing event with modified but schema-valid payload. | 409 event_id_conflict. | PROPOSED |
| INGEST-14 | Existing event with modified malformed/schema-invalid payload but extractable event ID. | 409; no reinterpretation/overwrite. | PROPOSED |
| INGEST-15 | Existing event replayed while ingestion disabled. | 200 replayed. | PROPOSED |
| INGEST-16 | New invalid event while ingestion disabled. | Permanent 400/422, not 503. | PROPOSED |
| INGEST-17 | Concurrent identical requests. | One 201, one 200; one event. | PROPOSED |
| INGEST-18 | Concurrent changed-payload requests. | One 201, one 409; original immutable. | PROPOSED |
| INGEST-19 | Existing identical replay with matching body device ID. | 200. | PROPOSED |
| INGEST-20 | Existing event replay carries changed body device ID. | 409, not pre-lookup 400. | PROPOSED |
| INGEST-21 | Existing event carries modified malformed/schema-invalid body with valid event ID. | 409. | PROPOSED |
| INGEST-22 | New event has a body device ID different from authenticated header. | Permanent 400 device_id_mismatch. | PROPOSED |
| INGEST-23 | Duplicate/ambiguous top-level event_id members. | 400 invalid_envelope; no idempotency lookup. | PROPOSED |
| INGEST-24 | Duplicate object keys during full-schema validation. | Permanent 400 invalid_json_duplicate_key. | PROPOSED |

## DEPLOY — Worker Generation and External Side-Effect Handover

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| DEPLOY-01 | Worker stopped before external authorization. | No request; work remains recoverable. | PROPOSED |
| DEPLOY-02 | Supplier/Meta request in flight during deployment. | Barrier waits for safe outcome and proof old worker cannot initiate more requests. | PROPOSED |
| DEPLOY-03 | Worker becomes stale before dispatch authorization. | Atomic authorization rejected; no HTTP. | PROPOSED |
| DEPLOY-04 | Supplier outcome ambiguous during deployment. | No blind retry; ambiguity does not prove termination. | PROPOSED |
| DEPLOY-05 | Old-worker termination cannot be proven. | Deployment remains blocked; new generation does not start. | PROPOSED |
| DEPLOY-06 | Generation advance races with side-effect authorization. | Serialized; authorization either blocks handover or is rejected. | PROPOSED |
| DEPLOY-07 | Worker pauses after authorization commit but before HTTP. | Handover blocked until termination/safe-drain proof. | PROPOSED |
| DEPLOY-08 | Supplier request remains in flight during deployment. | New generation cannot initiate duplicate/conflicting action. | PROPOSED |
| DEPLOY-09 | Stale worker attempts new side-effect authorization. | Rejected at generation boundary. | PROPOSED |
| DEPLOY-10 | Ambiguous outcome has not been reconciled/marked. | Handover blocked; no blind retry. | PROPOSED |
| DEPLOY-11 | Barrier unavailable or worker termination unproven. | Environment stays DRAINING/BLOCKED. | PROPOSED |
| DEPLOY-12 | Worker pauses after durable authorization; handover begins. | Handover blocked until termination/safe-drain proof. | PROPOSED |
| DEPLOY-13 | Attempt marked AMBIGUOUS while worker is still alive. | Business state recorded; barrier remains blocked. | PROPOSED |
| DEPLOY-14 | Worker termination proven after ambiguous supplier request. | Handover may proceed without blind retry; attempt remains ambiguous. | PROPOSED |
| DEPLOY-15 | Worker termination unproven after all attempts marked ambiguous. | New generation never starts. | PROPOSED |
| DEPLOY-16 | New generation attempts to resubmit ambiguous supplier operation. | Rejected until reconciliation authorizes a new operation. | PROPOSED |

## RETRY — Bridge Outbox, Quarantine and Storage Capacity

| ID | Synthetic scenario | Expected outcome | Basis |
|---|---|---|---|
| RETRY-01 | Policy-disabled event remains pending across attempts and restart. | Same ID/payload retained; max delay cap only; no finite retry cutoff. | PROPOSED |
| RETRY-02 | Repeated 429/5xx/timeout over many attempts. | Backoff capped; event remains durable/pending. | PROPOSED |
| RETRY-03 | Local storage becomes exhausted. | Visible blocked state/alert; no pending/quarantined deletion or mutation. | PROPOSED |
| RETRY-04 | Bridge restarts with pending, blocked and quarantined events. | States and exact payload identities survive. | PROPOSED |
| RETRY-05 | Acknowledged-event retention cleanup runs. | Pending/quarantined events are never evicted; owner-approved policy only. | PROPOSED |
| RETRY-06 | Full local store and unpersisted SMS observation. | No checkpoint advancement past unpersisted row; storage_exhausted. | PROPOSED |
| RETRY-07 | Capacity restored after storage exhaustion. | Overlapping scan resumes from last safe checkpoint; existing IDs/payloads unchanged. | PROPOSED |
| RETRY-08 | Provider deletes/overwrites message during storage outage before persistence. | Loss limitation visible; no lossless recovery claim or fabricated event. | PROPOSED |

## Additional Coverage Mapping

| Area | Primary scenarios |
|---|---|
| DEMO/PRODUCTION isolation and startup | MODE-01–MODE-12 |
| Bridge contract, identity and durable ACK | BRIDGE-01–BRIDGE-09 |
| Android polling observation ledger | POLL-01–POLL-08 |
| HMAC authentication and replay protection | AUTH-01–AUTH-03 |
| Ingestion idempotency and live policy | INGEST-01–INGEST-24 |
| Worker generation/deployment handover | DEPLOY-01–DEPLOY-16 |
| Bridge retry, quarantine and storage exhaustion | RETRY-01–RETRY-08 |

All new scenarios are proposed; none are represented as executed or passing. Real test-Page, target-device, provider and production tests require separate authorization and must not be mixed with synthetic tests.

## Related Documents

- Lifecycle rules and invariants: [03-domain-lifecycle-and-invariants.md](03-domain-lifecycle-and-invariants.md)
- Concurrency/outbox/projection rules: [04-data-model-and-concurrency.md](04-data-model-and-concurrency.md)
- Corrections and decisions: [06-decisions-and-roadmap.md](06-decisions-and-roadmap.md)
