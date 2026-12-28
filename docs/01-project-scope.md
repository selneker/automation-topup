# 01 — Project Scope

## Business Objective

The project automates the operating workflow for a Messenger gaming top-up service while preserving human authority over payment confirmation and avoiding unsafe automatic supplier actions.

The intended outcome is a controlled flow in which a customer can:

1. Start a purchase in Messenger.
2. Receive product and payment instructions.
3. Submit Mobile Money payment evidence through the operator SMS channel.
4. Have the payment reviewed by a human operator.
5. Receive a supplier top-up only after payment confirmation.
6. Receive accurate customer status updates based on authoritative delivery evidence.

The objective is not to remove the human payment decision. `HUMAN_ONLY` confirmation is a controlling constraint. `[CONFIRMED]`

## Scope Boundaries

### Single Client and Single Facebook Page

- The system serves one client and one Facebook Page. `[CONFIRMED]`
- The Messenger conversation is the customer-facing interaction channel. `[CONFIRMED]`
- The system does not introduce a multi-tenant client model, multiple public storefronts or multiple independent public brands. `[CONFIRMED]`
- The system has no customer accounts and no public frontend. `[CONFIRMED]`

### Messenger-Only Customer Interface

- Customers interact through Messenger on the single Page. `[CONFIRMED]`
- Customer interaction uses hybrid buttons plus deterministic text. `[CONFIRMED]`
- No LLM is used for customer interpretation, payment decisions or status decisions. `[CONFIRMED]`
- The system must not infer payment proof from customer screenshots, free-text claims or supplier acceptance. `[CONFIRMED]`
- Free-text handling must be deterministic and conservative. Repeated free text after purchase-intent consumption, or with ambiguous awaiting intents, must not create an order and must route conservatively. `[PROPOSED]`
- An intentional repeat purchase requires an explicit new purchase flow and a new purchase intent. `[PROPOSED]`

### Internal Operator Workflow

- `HUMAN_ONLY` payment review requires an internal operator process that is not a customer-facing interface.
- The retained source does not fix the internal review presentation (for example, CLI versus a minimal web view). The presentation is a source gap, not a confirmed UI requirement.
- Any internal review action must be attributable, auditable and constrained by the domain rules in [03-domain-lifecycle-and-invariants.md](03-domain-lifecycle-and-invariants.md).

## Functional Scope

| Capability | Scope | Status | Notes |
|---|---|---|---|
| Messenger inbound intake | Receive Page webhook events and preserve deliveries for deterministic processing. | `PROPOSED` | Stable event-ID availability is a Meta blocker. |
| Deterministic conversation handling | Guide the customer with buttons and deterministic text; create purchase intents and scoped confirmations. | `CONFIRMED` (channel style) / `PROPOSED` (mechanism) | No LLM. Exact menus and copy are not fixed in retained source. |
| Product catalogue | Synchronize the Shop2Topup catalogue and cache it in PostgreSQL to present configured gaming top-up offers. | `CONFIRMED` (design) / `EXTERNAL VERIFICATION BLOCKER` (Shop2Topup API) / `OWNER DECISION REQUIRED` (exact product scope) | Catalogue synchronization and PostgreSQL caching are established requirements. Exact products, metadata, cardinality and external API details are not fixed/verified. |
| Pricing and quantity rules | Apply an editable global default margin, absolute per-product selling-price overrides, restoration of default-margin pricing when an override is removed, and a current supplier-cost/availability check immediately before supplier submission. | `CONFIRMED` (design) / `OWNER DECISION REQUIRED` (currency, rounding, quantity, formula details) | Exact product scope, currency, rounding, quantity restrictions, formula/rounding details and external API behavior are not established and must not be silently imposed. |
| Purchase intent and order creation | Create one server-side intent per purchase flow; create an order only through a scoped, atomically consumed confirmation after offered-terms validation. | `PROPOSED` | Unique `orders.purchase_intent_id`; stale/expired terms cannot create an order; re-quotation/new challenge when applicable (F-07). |
| Payment instructions | Present the Mobile Money receiving destination and reference/instruction cycle associated with the payment attempt. | `PROPOSED` | Wallet enrollment and operator coverage are unverified. |
| Mobile Money SMS ingestion | Receive inbound SMS evidence from the Android ingestion mechanism. | `PROPOSED` | Android mechanism/device choice is unresolved; delivery guarantees are a blocker. |
| SMS parsing and evidence storage | Persist raw ingestion events and parsed transaction evidence without lossy deduplication. | `PROPOSED` | Parser coverage and operator formats are unverified. |
| Payer declaration | Record attempt-scoped, append-only declared payer numbers. | `PROPOSED` | Exact payer E.164 matching applies only to declared-payer candidates; declaration alone is never proof. |
| Candidate matching and evaluation | Create candidate matches from evidence and support deterministic, append-only evaluation. | `PROPOSED` | Candidates never confirm payment or create supplier orders. |
| Payment review | Human review of candidates under `HUMAN_ONLY`; confirmation consumes one verified canonical operator transaction identity. | `CONFIRMED` (`HUMAN_ONLY`, no auto-confirm) / `PROPOSED` (canonical consumption, F-02) | Ambiguous cases go to manual review. |
| Supplier submission | Dispatch a confirmed order to the supplier with immutable request identity and controlled dispatch attempts. | `PROPOSED` | No supplier submission before payment confirmation. |
| Supplier reconciliation | Record evidence, resolve attempts where authoritative evidence permits, and escalate uncertain or duplicate outcomes. | `PROPOSED` | Path A requires verified union-covering/complete-lifetime retention and retry gates (F-01); Path B is conservative fallback. |
| Delivery tracking | Determine `Delivered` only from authoritative delivery evidence. | `CONFIRMED` (rule) / `OWNER DECISION REQUIRED` (evidence standard) | Supplier acceptance is never delivery proof. |
| Customer notification | Send accurate status updates through the single Page. | `PROPOSED` | Meta outbound and notification strategy are unresolved/blocked. |
| Scheduled operations and health checks | Run background processing, recovery checks and health monitoring. | `PROPOSED` | cron-job.org behavior and Render worker lifetime are unverified. |
| Manual review and incident handling | Escalate ambiguous payments, duplicate-risk supplier outcomes and contradictory supplier evidence. | `CONFIRMED` (manual escalation principle) / `PROPOSED` (proposed event model) | No automatic refunds; no blind redispatch. |

## Technical Scope

The technical baseline carried forward is:

- **Backend:** Python with FastAPI. `[CONFIRMED]` as the selected technology direction.
- **System of record:** PostgreSQL. `[CONFIRMED]`
- **Durable background work:** transactional outbox using database-backed jobs with idempotent, at-least-once handlers. `[PROPOSED]`
- **Queue/broker decision:** no Redis or Celery in the current proposal. `[PROPOSED]`
- **Initial deployment targets:** Render (Free tier initially proposed), Neon PostgreSQL (Free tier initially proposed) and cron-job.org. `[EXTERNAL VERIFICATION BLOCKER]` — recorded as initial targets only; their operational behavior is not verified.
- **Customer messaging:** Meta Messenger Page webhook and outbound messaging. `[EXTERNAL VERIFICATION BLOCKER]`
- **Supplier integration:** Shop2Topup. `[EXTERNAL VERIFICATION BLOCKER]`
- **SMS ingestion:** Android-based forwarding into the backend. Device/mechanism not selected, and delivery/identity guarantees are unverified. `[OWNER DECISION REQUIRED]` / `[EXTERNAL VERIFICATION BLOCKER]`
- **No exactly-once claims:** webhook processing, outbound messaging and external supplier creation are not claimed to be exactly-once. `[CONFIRMED]`

The architecture and flows are described in [02-architecture-and-flows.md](02-architecture-and-flows.md). The logical data and concurrency proposal is in [04-data-model-and-concurrency.md](04-data-model-and-concurrency.md).

## Technology Choices and Current Approval Status

| Choice | Current value | Status | Approval/evidence note |
|---|---|---|---|
| Backend language/framework | Python / FastAPI | `CONFIRMED` | Selected project technology direction. Does not authorize implementation. |
| Primary datastore | PostgreSQL | `CONFIRMED` | System of record. Neon-specific operational properties remain a blocker. |
| Customer channel | Meta Messenger, one Page | `CONFIRMED` | Meta platform capabilities are still unverified. |
| Conversation style | Hybrid buttons plus deterministic text; no LLM | `CONFIRMED` | Exact conversational design is not fixed. |
| Payment confirmation mode | `HUMAN_ONLY` | `CONFIRMED` | No automatic confirmation regime is authorized. |
| Background work pattern | Transactional outbox with idempotent at-least-once handlers | `PROPOSED` | No Redis/Celery in current proposal. Must not claim exactly-once execution. |
| Durable job store | PostgreSQL-backed `outbox_jobs` | `PROPOSED` | Final physical mapping is part of F-11. |
| Supplier | Shop2Topup | `EXTERNAL VERIFICATION BLOCKER` | Idempotency, retention, lookup, rejection and delivery behavior unverified. |
| Android SMS ingestion | Android-based forwarding | `OWNER DECISION REQUIRED` / `EXTERNAL VERIFICATION BLOCKER` | Device and forwarding method not chosen; KDE Connect/MacroDroid/other guarantees unverified. |
| Hosting target | Render, initially considered on the Free tier | `EXTERNAL VERIFICATION BLOCKER` | Sleep, restart, timeout, worker and free-tier limits unverified. |
| Managed database target | Neon PostgreSQL, initially considered on the Free tier | `EXTERNAL VERIFICATION BLOCKER` | Operational, recovery, connection and free-tier behavior unverified. |
| Scheduler target | cron-job.org | `EXTERNAL VERIFICATION BLOCKER` | Retry, timeout, duplicate, reliability and alerting behavior unverified. |
| Automatic payment confirmation | Not authorized | `CONFIRMED` (prohibition) / future regime `OWNER DECISION REQUIRED` | Current policy is `HUMAN_ONLY`. |
| Automatic Mobile Money refunds | Not authorized | `CONFIRMED` (prohibition) | No automatic refund behavior may be introduced. |

## Explicit Exclusions

| Exclusion | Status | Consequence |
|---|---|---|
| Customer accounts, login, customer profile management or public frontend | `OUT OF SCOPE` | Customers use Messenger only. |
| Multi-client or multi-Page tenancy | `OUT OF SCOPE` | The design is for one client and one Facebook Page. |
| Staoky or Fondeo dependency | `OUT OF SCOPE` | No runtime, schema, code or operational dependency on Staoky/Fondeo may be introduced. Reference files are historical context only. |
| LLM or generative-AI interpretation | `OUT OF SCOPE` | Customer handling and status decisions are deterministic. |
| Using customer screenshots/claims as payment proof | `OUT OF SCOPE` | Such material may be context at most; it is never authoritative payment proof. |
| Automatic payment confirmation | `OUT OF SCOPE` under current policy | Requires a separate explicit owner decision and safety review. |
| Automatic Mobile Money refunds | `OUT OF SCOPE` | No automatic refund behavior is authorized. |
| Supplier order before payment confirmation | `OUT OF SCOPE` | Prohibited by invariant. |
| Supplier acceptance treated as customer delivery | `OUT OF SCOPE` | `Delivered` requires authoritative delivery evidence. |
| Real-money testing or live supplier operation | `OUT OF SCOPE` / `OWNER DECISION REQUIRED` | No live-money test is authorized. Any future real-money trial requires explicit written authorization. |
| Implementation, database migrations, dependency installation and production deployment | `OUT OF SCOPE` for this documentation task | Requires a separate implementation authorization and satisfaction of readiness conditions. |

## Policy Choices Not Imposed by This Draft

The following are deliberately left as `OWNER DECISION REQUIRED` and must not be silently decided by implementation:

- Exact in-scope product catalogue, product metadata and cardinality (the Shop2Topup synchronization and PostgreSQL-cache design is established).
- Exact currency handling, rounding rules, quantity restrictions and pricing formula details (the editable global default margin, absolute per-product overrides, override-removal restoration and pre-submission supplier-cost/availability check are established).
- Purchase-intent expiry duration and the exact terms-revalidation policy details (confirmation-time offered-terms validation and no stale-terms order are established; the expiry duration and re-quotation details remain F-07).
- Definition of the customer `Refused` trigger and the internal order lifecycle (F-05).
- Authoritative evidence required before `Delivered` is shown.
- Pre-dispatch cancellation policy and cut-off boundary (F-10).
- SMS retention, privacy, redaction and access policy.
- Android device and SMS-forwarding mechanism.
- Meta notification strategy, templates, timing and messaging-window handling.
- Production budget and paid-service limits.
- Real-money testing approval and scope.
- Any future automatic-confirmation or automatic-refund regime.

These choices are tracked in [06-decisions-and-roadmap.md](06-decisions-and-roadmap.md).
