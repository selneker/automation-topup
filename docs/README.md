# Messenger Top-up Automation — Documentation Draft

**Document set status:** Local documentation draft. This set records requirements, design proposals, open decisions and verification blockers. It does **not** authorize application implementation, database migrations, external integration, real-money testing or production deployment.

**Draft date:** 2026-12-28

## Purpose

This documentation defines the functional scope, proposed architecture, domain rules, data/concurrency model, integration blockers, decision register and synthetic test matrix for a single-client, single-Facebook-Page Messenger gaming top-up automation system.

The system is intended to receive customer requests through Messenger, manage purchase intent and order creation, collect Mobile Money payment evidence from inbound SMS, require human payment confirmation, submit confirmed orders to a supplier, reconcile uncertain supplier outcomes and communicate delivery status to the customer.

The controlling safety posture is:

- `HUMAN_ONLY` payment confirmation. `[CONFIRMED]`
- SMS is payment evidence only and is never automatic proof of payment. `[CONFIRMED]`
- No supplier order exists before payment confirmation. `[CONFIRMED]`
- Ambiguous payments route to manual review. `[CONFIRMED]`
- Supplier acceptance never proves customer delivery. `[CONFIRMED]`
- Customer-facing statuses are exactly `Refused`, `In progress` and `Delivered`, with payment status kept separate. `[CONFIRMED]`
- No blind retry of uncertain external operations. `[CONFIRMED]`

## Documentation Index

| Document | Purpose |
|---|---|
| [01-project-scope.md](01-project-scope.md) | Business objective, product boundaries, functional and technical scope, exclusions and technology status. |
| [02-architecture-and-flows.md](02-architecture-and-flows.md) | Proposed component architecture and end-to-end operational flows, including the corrected supplier, reconciliation and Meta outbound flows. |
| [03-domain-lifecycle-and-invariants.md](03-domain-lifecycle-and-invariants.md) | Lifecycles, state dimensions, confirmation rules, immutable evidence requirements and business invariants. |
| [04-data-model-and-concurrency.md](04-data-model-and-concurrency.md) | Logical entities, proposed storage mapping, uniqueness constraints, transaction boundaries, lock ordering, outbox processing, sequencing and recovery. |
| [05-integrations-and-external-blockers.md](05-integrations-and-external-blockers.md) | Shop2Topup, Meta Messenger, Mobile Money operators, Android SMS ingestion, Render, Neon and cron-job.org capability status and required evidence. |
| [06-decisions-and-roadmap.md](06-decisions-and-roadmap.md) | Owner decisions, external verification blockers, proposed corrections F-01–F-14, recommended work phases and readiness conditions. |
| [07-synthetic-test-matrix.md](07-synthetic-test-matrix.md) | Synthetic scenario catalogue across the original business categories plus MODE, BRIDGE, POLL, AUTH, INGEST, DEPLOY, RETRY and STORAGE. Tests are not executed in this draft. |
| [08-demo-production-architecture.md](08-demo-production-architecture.md) | Shared application architecture, isolated DEMO/PRODUCTION adapters, Rust SMS Bridge contract, startup gates, event authentication/idempotency, worker handover and release criteria. |

## Current Readiness

| Area | Status | Summary |
|---|---|---|
| Documentation draft | Corrected repository draft | Nine documents exist in `docs/`. F-01–F-14 and the reviewed DEMO/PRODUCTION + Rust SMS Bridge architecture are recorded as design proposals; unresolved owner decisions and external blockers remain explicit. |
| Implementation readiness | **Not ready — implementation not authorized** | No implementation, migration, dependency installation, test execution, external access or deployment is authorized. |
| DEMO/PRODUCTION architecture | Reviewed design proposal | One application codebase with isolated environments and adapter sets; documentation update does not authorize implementation or live operations. |
| Critical corrections | `PROPOSED` | F-01 (Path A retention across all authorized attempts) and F-02 (canonical transaction identity as consumption authority) must be resolved before implementation. |
| Other consistency findings | `PROPOSED` / open | F-03–F-14 record unresolved lifecycle, routing, cancellation, Meta, outbox, lock, data-model, projection and candidate issues. |
| External verification | `EXTERNAL VERIFICATION BLOCKER` | Shop2Topup, Mobile Money reference semantics, Meta event/outbound behavior, Android ingestion, Render, Neon, cron-job.org and network stale-worker behavior are not verified. |
| Owner decisions | `OWNER DECISION REQUIRED` | See [06-decisions-and-roadmap.md](06-decisions-and-roadmap.md). No policy is silently assumed for `Refused`, delivery verification, expiry, cancellation, retention, open pricing/currency/rounding/quantity details, budget, device choice, notifications or real-money testing. |
| Current confirmation policy | `HUMAN_ONLY` `[CONFIRMED]` | Automatic payment confirmation and automatic Mobile Money refunds are not authorized. |

## Status Labels

Every important requirement or decision in this document set carries one of the following primary labels.

| Label | Meaning | How it may be used |
|---|---|---|
| `CONFIRMED` | An owner-fixed requirement, project constraint or safety policy established in the project brief/source context. | May be treated as a requirement for the specification, but does not by itself authorize implementation. |
| `PROPOSED` | A technical design decision, state model, correction or wording that is under review and has not been explicitly approved by the owner. | Must remain visibly proposed and must not be presented or implemented as an approved requirement. |
| `OWNER DECISION REQUIRED` | A business, policy or operational choice that has not been made. | Implementation must not invent a default. The choice must be recorded explicitly before the affected behavior is implemented. |
| `EXTERNAL VERIFICATION BLOCKER` | Behavior or capability depends on an external system, device, provider or infrastructure platform for which authoritative evidence is not available. | Must remain unverified. No capability may be claimed or relied on until evidence is obtained and recorded. |
| `OUT OF SCOPE` | Explicitly excluded from the project. | Must not be added without an explicit scope change. |

**Evidence qualifier:** A capability described as unverified is classified `EXTERNAL VERIFICATION BLOCKER`; "unverified" is not a separate approval state and must not be read as approval.

## Source Basis and Missing Material

This draft was assembled from the project source material supplied in the conversation:

- The project brief and safety constraints.
- The architecture/design decision register, including purchase intent, webhook identity, SMS identity, Meta outbound, supplier submission, Path A/Path B, candidate evaluation, catalogue/pricing design and concurrency decisions.
- The complete Global Architecture Consistency Review, findings F-01–F-14 and the proposed wording in sections 9.1–9.10. Those findings and wording corrections are incorporated as `PROPOSED`; the review itself is not a missing source.
- The historical read-only SMS corpus observation used for technical findings (1,666 incoming SMS across 14 threads, MVola 1,000-message cap, no Airtel samples, unresolved 205 vs 207 MVola receipt-count discrepancy). It is not an official operator guarantee and is not exhaustive.

The following source material is genuinely unavailable or incomplete in the available context and is therefore recorded as a gap rather than reconstructed:

1. **The complete original 12-table data-model definition.** An earlier draft claimed 12 tables, but the complete original table list and DDL are not available. [04-data-model-and-concurrency.md](04-data-model-and-concurrency.md) withdraws that stale count, provides the F-11 logical-to-physical placement map as a proposal and does not assert a final table count.
2. **The complete earlier synthetic-test catalogue.** The category names and correction scenarios are preserved, but the complete earlier scenario list is not present in the available context. [07-synthetic-test-matrix.md](07-synthetic-test-matrix.md) records this gap and provides scenario specifications derived from the requirements and F-01–F-14.
3. **Unspecified lifecycle parameters and detailed state machines.** Where a lifecycle parameter or trigger is not established (for example the `Refused` trigger, delivery evidence standard or purchase-intent expiry duration), the relevant document preserves it as `OWNER DECISION REQUIRED` rather than inventing a rule; this is not a claim that another recoverable source document is missing.
4. **Open catalogue/pricing details.** The Shop2Topup catalogue-sync/cache design, editable global default margin, absolute per-product selling-price overrides, override-removal behavior and pre-submission cost/availability check are established requirements. Exact product scope, metadata, currency, rounding, quantity rules, pricing formula details and the external Shop2Topup API contract remain open or unverified.
5. **Provider documentation and runtime evidence for external integrations.** No Shop2Topup contract, Meta guarantee, operator reference specification, Android delivery guarantee, Render/Scheduler behavior evidence or Neon operational evidence is present. These remain `EXTERNAL VERIFICATION BLOCKER`.
6. **An exhaustive or official SMS sample set.** The inspected historical sample (1,666 incoming SMS across 14 threads) is limited by the MVola 1,000-message retrieval cap and lacks Airtel samples; no operator guarantees are established from it. The MVola receipt count is preserved as an unresolved source discrepancy (detailed category table 205 vs narrative summary 207).

Reference source paths under sibling projects (for example, Staoky) are historical context only. They are not treated as authoritative requirements for this project, and no sibling project code or state is modified by this documentation task.

## Document Conventions

- Stable identifiers use `snake_case` where they refer to planned data fields or identifiers.
- `HUMAN_ONLY` is written exactly as the policy name.
- Customer-facing status labels are written exactly as `Refused`, `In progress` and `Delivered`.
- Supplier, dispatch, evidence and correlation identifiers are logical identifiers in this draft; they are not a claim that a physical schema or migration has been approved.
- All external capability statements are evidence claims, not implementation commitments. Until verified, they are `EXTERNAL VERIFICATION BLOCKER`.
- Mermaid diagrams are explanatory and do not add behavior beyond the text.
- This document set contains no credentials, secrets, tokens or personal transaction data.
