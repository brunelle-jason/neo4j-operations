# Neo4j Operations Architecture Information Requirements

**Project:** `neo4j-operations`

**Document owner:** Jason Brunelle (project owner inferred from architecture method ownership; confirm repository role)

**Version:** 0.3

**Status:** Draft with approved local test-environment decision

**Date:** 2026-07-17

**Architecture method:** AI Agent Architecture Working Method v1.0

**Repository status:** Incubating

## Purpose

This document captures the architecture information currently available for `neo4j-operations`. It translates existing repository instructions, capability analysis, proposed function requirements, and test-harness specifications into the information structure required by the architecture method.

The repository is intended to establish a reusable, safe, consistent, and auditable Neo4j operations capability. It contains a domain-neutral Python adapter and a skill that guides governed Neo4j workflows and safety decisions. It does not own consumer-specific graph schemas or business behavior.

This is not an approval record. Existing function and harness requirements are proposed baselines unless separately approved. Unknown or undecided items remain `TBD`.

## Information Classification

| Marker | Meaning in this draft |
|---|---|
| Fact | Explicitly stated in a repository source or by the project owner |
| Proposed | Defined in a design document but not yet recorded as approved |
| Inference | Reasoned interpretation of facts |
| Assumption | Temporary premise requiring validation |
| TBD | Information is missing or a decision remains open |

## Source Summary

| Source | Status and use |
|---|---|
| `architecture_method.md` | Approved working method; governs this document's structure |
| `AGENTS.md` | Repository instructions and current architectural boundaries |
| `neo4j_capability_inventory.md` | Evidence-based inventory and consolidation recommendation dated 2026-07-16 |
| `neo4j_operations_recommended_function_requirements.md` | Proposed production-function baseline |
| `neo4j_operations_test_harness_function_inventory.md` | Proposed harness capability and ownership baseline |
| `neo4j_operations_test_harness_implementation_specification.md` | Proposed first implementation specification and acceptance criteria |
| `harness-sequence.mermaid` | Interaction model for the test harness and production adapter |
| Prior project decisions | User-provided context about Neo4j usage, repeatable loading, provenance, analytics, and consumer needs |

## 1. Initiative Identification

| Field | Current information | Classification |
|---|---|---|
| Initiative name | Neo4j Operations | Fact |
| Repository | `Network-Centric-LLC/neo4j-operations` | Fact |
| Installable skill | `neo4j-operations` | Fact |
| Python package | `neo4j_operations` | Fact |
| Business sponsor | Jason Brunelle | Inference; confirm |
| Product or capability owner | Jason Brunelle or a designated Network-Centric-LLC role | Inference; formal role TBD |
| Architecture owner | Jason Brunelle | Inference from architecture method ownership; confirm |
| Technical maintainer | TBD | TBD |
| Security or risk owner | TBD | TBD |
| Lifecycle stage | Incubation before stable release | Fact |
| Criticality | Medium during incubation; may become high for consumers that use it for modifying operations | Inference |
| Current implementation state | Design and specification work is materially developed; production implementation status requires repository verification | Fact and TBD |
| Initial review point | After shared adapter contract, visualizer smoke test, and first idempotent market-intelligence graph load use the same adapter | Proposed |

## 2. Intent and Outcomes

### 2.1 Core Intent

> **Improve safe and repeatable Neo4j operations → provide a reusable domain-neutral operations capability → replace duplicated and inconsistent connection, query, transaction, and reporting behavior → supply governed adapter and skill functions → use the official Neo4j driver, registered operations, explicit targets, bounded execution, and structured evidence → enforce authorization, redaction, idempotency, recovery, and testing controls → demonstrate reuse and safer operation across independent consumers**

| Element | Current information | Classification |
|---|---|---|
| Strategic objective | Consolidate repeated Neo4j operational behavior into a reusable, safe, consistent, auditable capability while reducing duplication and operational risk. | Fact |
| Business capability | Governed graph-database operations reusable by multiple domain applications. | Fact |
| Current-state problem | Existing repositories duplicate configuration, connectivity, execution, loading, and diagnostics. Safety and quality vary, including an embedded default password, inconsistent database selection, non-atomic loads, incomplete timeout and retry policy, destructive reset behavior, weak structured reporting, and an interface mismatch. | Fact |
| Process change | Consumer applications call a shared adapter for operational behavior rather than implementing their own Neo4j connection and execution layers. Operators use the skill for governed workflows and safety decisions. | Proposed |
| Desired future state | A stable adapter and skill provide explicit, bounded, testable Neo4j operations while domain semantics remain in consumer repositories. | Proposed |
| Primary beneficiaries | Developers and maintainers of Neo4j-consuming applications; architecture and governance reviewers; operators responsible for safe graph changes. | Inference |
| Required evidence | Unit, contract, security, and disposable-Neo4j integration evidence linked to approved requirement IDs; successful reuse by independent consumers. | Fact and proposed |
| Current baseline | At least three repositories contain overlapping Neo4j behaviors. `neo4j-archi-import` is the strongest starting source; `content-engine` and `neo4j-archi-visualizer` provide reusable concepts and test patterns but require safety redesign. | Fact |

### 2.2 Intended Outcomes and Measures

| Outcome | Proposed measure | Current target |
|---|---|---|
| Domain-neutral reuse | Independent consumer repositories successfully use the same adapter without consumer semantics entering it | At least the visualizer smoke test and first market-intelligence idempotent load before incubation reassessment |
| Safe configuration | Invalid settings are rejected and secrets never appear in public representations or evidence | All applicable validation and sentinel-redaction tests pass |
| Explicit targeting | Modifying operations resolve an explicit database and stable target fingerprint | 100 percent of modifying-operation tests |
| Bounded execution | Timeouts, result limits, batch sizes, retries, and total elapsed time are constrained | 100 percent of applicable operation contracts |
| Replay safety | Eligible loads and batches can be rerun without duplicate durable state | Required idempotency tests pass |
| Transaction integrity | Failed writes are rolled back or reported as uncertain; states are never conflated | Required rollback and uncertain-commit tests pass |
| Destructive safety | Unbounded deletion is rejected; missing or stale prerequisites prevent mutation | All destructive-denial tests pass |
| Auditability | Structured secret-safe reports and requirement-linked evidence are generated | Evidence JSON validates and agrees with Markdown matrix |
| Operational hygiene | Clients, sessions, containers, and test-owned resources are safely cleaned up | Lifecycle and cleanup tests pass |

Business value targets, support-cost reduction, adoption targets, and service-level objectives remain `TBD`.

### 2.3 Scope

| In scope | Out of scope |
|---|---|
| Validated Neo4j configuration | Consumer business rules |
| Official-driver lifecycle and governed client creation | ArchiMate-specific labels, relationships, mappings, catalogs, or algorithms |
| Connectivity and target diagnostics | Market-intelligence entities and ingestion semantics |
| Named and versioned operation registry | Content-engine domain entities and payload formats |
| Parameterized read, write, transaction, and batch execution | Visualization-specific graph semantics |
| Explicit access modes, timeouts, retries, result and batch bounds | Production container orchestration |
| Structured operation results and redaction | Generalized chaos engineering |
| Read-only capability and schema inspection | APOC or GDS as mandatory baseline dependencies |
| Guarded schema application from consumer-owned plans | Production data migration during initial implementation |
| Run, step, checkpoint, idempotency, and recovery contracts | Multi-agent behavior |
| Preview, authorization, execution, and verification controls for destructive operations | AI model hosting or inference |
| Internal test harness and requirement evidence | Separate harness package before reuse evidence exists |

### 2.4 Constraints and Prohibited Actions

- Only the `neo4j-operations` repository may be modified without separate authorization.
- Consumer repositories are read-only evidence sources unless separately authorized.
- Work must remain within approved issues or development cycles.
- The adapter must not invent domain schemas, labels, relationship types, mappings, algorithms, or business rules.
- Credentials must never be embedded, logged, echoed, committed, or included in reports.
- Cypher values must be parameterized. Dynamic identifiers must use trusted registered definitions or explicit allowlists.
- Read-only behavior is the default when intent, authority, target, or scope is unclear.
- Modifying operations must not use an implicit default database.
- Unbounded deletion is prohibited.
- Destructive operations require exact target resolution, preview, bounded scope, explicit time-bound authorization, recovery evidence, and post-operation verification.
- Retries must be bounded and limited to transient, replay-safe failures.
- Prototype or incubation work must not be represented as production-ready.

## 3. Stakeholders, Authority, and Accountability

### 3.1 Stakeholders

| Stakeholder | Need or interest | Current or expected role | Status |
|---|---|---|---|
| Project owner | Reusable and governed Neo4j operations across the portfolio | Sponsor, scope authority, architecture decision owner | Role title TBD |
| Adapter maintainer | Stable public contracts and maintainable implementation | Implements and supports `neo4j_operations` | Person TBD |
| Skill maintainer | Clear operational workflows and safety guidance | Maintains `neo4j-operations` skill | Person TBD |
| Consumer maintainers | Reliable connection and execution behavior without losing domain ownership | Define schemas, queries, mappings, and business rules; adopt adapter | Named owners TBD |
| Operators | Safe diagnostics, execution, recovery, and audit output | Execute authorized operations | Operational role TBD |
| Architecture reviewers | Traceable boundaries and justified decisions | Review design and deviations | Review forum TBD |
| Security or risk reviewer | Secret handling, least privilege, destructive controls | Reviews applicable controls | Owner TBD |
| Codex | Bounded implementation agent | Implements approved increments and reports evidence; no independent business authority | Fact |

### 3.2 Decision Rights

| Decision or action | Proposed decision owner | Execution authority | Required evidence or approval |
|---|---|---|---|
| Approve production function contracts | Project or architecture owner | Maintainer after approval | Reviewed requirements and ADR where material |
| Define consumer schema and mappings | Consumer owner | Consumer application | Consumer-owned plan and tests |
| Change adapter public interface | Project owner and maintainer | Maintainer | Versioning and compatibility decision |
| Execute bounded read | Authorized caller | Governed client | Validated operation, explicit database, read authority |
| Execute write | Business or system authority for target data | Governed client | Validated operation, explicit target, write authority, transaction policy |
| Execute destructive operation | Explicit designated human authority | Governed client only after controls pass | Matching preview fingerprint, exact scope, unexpired authorization, recovery point |
| Accept residual risk | Named risk owner | N/A | Documented rationale and review date |
| Promote from incubation | Project decision owner | Maintainer | Independent reuse and acceptance evidence |
| Extract test harness into shared package | Project decision owner | Maintainer | At least two independent repositories need the same contracts; owner and compatibility policy identified |

Formal names, approval thresholds, override rights, appeal paths, and emergency authority remain `TBD`.

### 3.3 Stop, Fallback, and Rollback

| Condition | Current direction |
|---|---|
| Stop implementation | Stop when an approved issue is blocked by an unresolved architecture decision, public failure-injection seam is absent, authority is unclear, or requested scope crosses repository boundaries. |
| Safe default | Read-only inspection or denial before mutation. |
| Failure outcome | Report `rolled_back`, `failed`, or `uncertain` accurately; do not treat them as synonyms. |
| Manual fallback | Consumer or operator uses documented Neo4j procedures and recovery guidance outside the adapter only under separate authority. Details TBD. |
| Rollback | Use transaction rollback where outcome is known; use recovery point and independent verification for destructive work; uncertain commit requires reconciliation rather than blind retry. |

## 4. Solution Diagnosis

| Candidate | Assessment |
|---|---|
| Consumer-specific helper library | Rejected because it would preserve duplication and domain coupling. |
| Domain-neutral Python adapter | Selected for configuration, driver lifecycle, diagnostics, execution, transaction, retry, redaction, and reporting behavior. |
| Operational skill | Selected to guide governed workflows, target and authority checks, destructive safeguards, and interpretation of results. |
| Standalone service | Not currently justified; the existing need is a shared package and workflow capability. |
| AI agent or multi-agent system | Not required for the core capability and not in scope. |
| Separate test-harness project | Deferred until actual reuse in at least two independent repositories justifies extraction. |

The least-complex sufficient solution is a shared typed Python adapter plus an operational skill, with an internal repository test harness. The official Neo4j driver remains the database connectivity and execution foundation.

## 5. Enterprise and System Impact

| Domain | Current state | Proposed change | Primary impact |
|---|---|---|---|
| Business capability | Neo4j operational capability is distributed across projects | Consolidate common operations behind one adapter and skill | More consistent delivery and governance |
| Roles | Consumer maintainers own connection behavior and domain logic together | Shared maintainer owns operational adapter; consumers retain domain logic | Requires explicit ownership and interface governance |
| Process | Each repository implements and tests its own patterns | Reuse public contracts and common evidence expectations | Reduced duplication; adoption work required |
| Information | Logs and reports vary and may be ad hoc | Structured secret-safe result envelopes and evidence matrices | Better auditability and diagnostics |
| Applications | Importer, visualizer, content, and market-intelligence implementations differ | Consumers call shared adapter | Compatibility and migration risk |
| Integrations | Official driver used inconsistently | Official driver encapsulated behind governed adapter | Centralized policy without replacing driver |
| Technology | Version and optional capability assumptions vary | Supported tuples and capability discovery become explicit | Version decisions still required |
| Controls | Safety is uneven and partly procedural | Validation, least privilege, bounds, previews, authorization, verification, and tests become contract requirements | Stronger control with added implementation burden |

### Dependency Register

| Dependency | Role | Current decision | Open issue |
|---|---|---|---|
| Python | Adapter runtime | Required | Supported version range TBD |
| Official Neo4j Python driver | Connectivity and execution | Required | Supported version range TBD |
| Neo4j | Target graph database | Required | Supported image/version and edition TBD; do not use `latest` |
| Docker-compatible runtime | Disposable integration environment | Required for designated integration tests | Local skip allowed when unavailable; designated CI job must fail rather than silently skip |
| pytest | Test framework | Proposed | Version and packaging configuration TBD |
| APOC | Optional graph capability | Must not be assumed | Remains optional unless approved requirement needs it |
| GDS | Optional analytics capability | Consumer-owned or optional | Must not break baseline operations when absent |
| Consumer repositories | Adoption and reuse evidence | Read-only unless separately authorized | Adoption sequence and owners TBD |

## 6. Decision-and-Action Flow

| Stage | Neo4j-operations interpretation | Owner or authority | Key control |
|---|---|---|---|
| Sensing | Load explicit configuration and inspect requested operation context | Caller and adapter | Approved sources and secret opacity |
| Context assembly | Validate config, operation contract, parameters, target, access mode, limits, and authority evidence | Adapter | Typed validation and source precedence |
| Reasoning | Classify request, target, risk, retry eligibility, and required safeguards | Adapter policy | Deterministic policy rules; no invented authority |
| Recommendation | Return validation result, plan, preview, warning, or denial | Adapter or skill | Structured result with rationale and safe errors |
| Authorization | Bind authority to operation version, target fingerprint, parameters, scope, expiry, and recovery point | Designated external authority | Access does not imply authority |
| Action | Execute registered read, write, transaction, batch, schema, or destructive operation | Governed client | Explicit database, parameters, bounds, least privilege |
| Verification | Inspect counters, graph or schema state, run state, checkpoint, and destructive outcome | Adapter, harness, or operator | Independent evidence where necessary |
| Review | Produce requirement evidence and operational report; decide continue, revise, or stop | Maintainer and decision owner | Traceability and residual-risk review |

## 7. Context and Data Requirements

### 7.1 Context Sources

| Context | Authority and use | Required qualities |
|---|---|---|
| Explicit caller overrides | Highest approved configuration precedence | Typed, bounded, authorized |
| Approved environment variables | Configuration source below explicit overrides | Allowlisted and secret-safe |
| Configuration file | Configuration source below environment | Approved path and schema; no secret exposure |
| Non-secret defaults | Lowest precedence | Documented and safe |
| Registered operation contract | Authoritative operation identity, version, parameters, access mode, result schema, and provenance | Immutable for ID/version; hash protected |
| Target metadata | Server, database, access mode, and scope | Normalized and fingerprinted without credentials |
| Consumer schema plan | Consumer-owned desired constraints and indexes | Adapter validates but does not invent semantics |
| Authorization evidence | Proves authority for governed actions | Opaque, time-bound, scope-bound, never logged raw |
| Recovery point | Required for destructive execution | Valid, target-bound, independently usable |
| Run and checkpoint state | Supports resumability, recovery, and idempotency | Stable IDs, explicit transitions, fingerprints, monotonicity |
| Tool and driver output | Execution records, counters, notifications, errors | Normalized, bounded, classified, redacted |

### 7.2 Source Precedence and Conflict Rules

- Configuration precedence is explicit caller override, approved environment, configuration file, then non-secret default.
- Registered named and versioned operation definitions take precedence over arbitrary raw Cypher.
- Consumer applications remain authoritative for domain schemas and business rules.
- The adapter is authoritative for its operational contracts and enforced safety policies after those contracts are approved.
- A changed operation hash under an existing ID and version is a conflict and requires a new version.
- A target, scope, parameter, authorization, expiry, or recovery mismatch invalidates a destructive preview and authorization.
- Missing authority, database, target, or scope produces read-only behavior or denial.
- Capability discovery reports available, unsupported, or unknown; optional capabilities are not assumed.

### 7.3 Data Sensitivity and Retention

| Data class | Handling rule | Retention decision |
|---|---|---|
| Credentials and tokens | Opaque; never log, serialize, echo, commit, or include in fingerprints | Must not enter evidence; credential-store retention outside scope |
| Connection strings with user information | Redact sensitive portions | Must not enter public evidence |
| Query parameter values | Treat as potentially sensitive; do not include raw values in general evidence | Operational retention policy TBD |
| Authorization evidence | Never log raw | Retention and audit reference policy TBD |
| Operation metadata and counters | Include when secret-safe | Evidence retention period TBD |
| Test sentinels | Unique, non-production values used only to prove redaction | Must be absent from final artifacts |
| Domain graph data | Owned by consumer | Consumer retention policy applies |

## 8. Tools, Integrations, and Delegated Authority

| Tool or path | Permitted purpose | Authority boundary | Verification and recovery |
|---|---|---|---|
| Official Neo4j driver | Connectivity, sessions, transactions, and queries | Configured through validated adapter policy | Connectivity probes, counters, classified errors, close behavior |
| Registered Cypher operations | Execute approved parameterized behavior | Operation version and access mode constrain use | Result schema, counters, target fingerprint, evidence |
| Schema inspection | Read current constraints and indexes | Read-only | Normalize supported `SHOW` output; prove no mutation |
| Schema application | Apply caller-owned validated plan | Requires write authority | Per-item result and bounded final-state verification |
| Batch execution | Load bounded deterministic units | Requires write authority and idempotency policy | Checkpoints, counters, replay test |
| Destructive execution | Execute exact approved destructive scope | Requires separate, explicit, time-bound authority | Preview binding, recovery point, post-operation verification |
| Test harness setup authority | Reset and seed only disposable test-owned graph | Must never reuse a production destructive shortcut | Isolation and cleanup verification |
| Codex | Modify approved repository scope | No independent scope, business, production, or destructive authority | Tests and changed-file report |

## 9. Governance, Risk, and Controls

### 9.1 Govern–Map–Measure–Manage

| Function | Current application |
|---|---|
| Govern | Repository boundary, architectural ownership split, approved issue scope, decision rights, safety requirements, and promotion gates |
| Map | Three source repositories, consumer dependencies, operational risks, context sources, optional capabilities, and unresolved ownership |
| Measure | Contract tests, secret scanning, mutation counters, transaction outcomes, idempotency, evidence coverage, cleanup, performance bounds, and reuse evidence |
| Manage | Denial, bounded retry, rollback, uncertain-outcome reconciliation, recovery points, issue-level remediation, incubation review, and retirement or extraction decisions |

### 9.2 Risk and Control Register

| Risk ID | Risk | Evidence | Control or response | Residual issue |
|---|---|---|---|---|
| R-001 | Credential exposure | Embedded default password found in `content-engine` CLI | Do not copy; redact all outputs; scan sentinels; rotate credential if use is uncertain | Whether credential was used remains unresolved |
| R-002 | Wrong database or target mutation | Some sessions rely on driver default | Explicit database and target fingerprint required | Target fingerprint format TBD |
| R-003 | Cypher injection or unsafe identifiers | Dynamic identifiers can be interpolated | Parameterize values; trusted templates or allowlists for identifiers | Template governance TBD |
| R-004 | Unbounded or unauthorized deletion | Existing reset can delete database-wide data | Reject unbounded deletion; require preview, exact scope, authorization, recovery, and verification | Authorization issuer and thresholds TBD |
| R-005 | Partial or non-atomic loads | Existing loads span multiple sessions and transactions | Deliberate transaction boundaries, run and checkpoint state, compensation or recovery | Whole-load atomicity policy TBD by operation |
| R-006 | Duplicate durable data on rerun | Repeated ingestion is expected | Stable identity and idempotent MERGE-equivalent patterns; replay tests | Identity contract remains consumer-owned |
| R-007 | Unsafe retry after uncertain commit | Acknowledgement loss may hide commit outcome | Retry only transient replay-safe failures; report uncertain and reconcile independently | Reconciliation procedure TBD |
| R-008 | Secret leakage through diagnostics or evidence | Public objects and captured channels may expose secrets | Recursive sentinel scanning and redacted structured errors | Sensitive-parameter classification policy TBD |
| R-009 | Interface incompatibility across consumers | Visualizer calls imported client factory with incompatible signature | One stable adapter contract and consumer regression tests | Compatibility/versioning policy TBD |
| R-010 | Optional dependency assumption | APOC, GDS, or vector features may be absent | Capability discovery and optional status | Approved minimum capability set TBD |
| R-011 | Test contamination or destructive cleanup | Integration tests can inherit or damage state | Disposable pinned instance, neutral fixtures, no persistent mounts, isolation and cleanup checks | Supported Docker environment TBD |
| R-012 | False completion signal | Code may exist without verified requirements | Completion requires acceptance evidence and explicit closure authority | Closure authority TBD |

### 9.3 Meaningful Human Oversight

Human review is required for scope approval, architecture decisions, public-contract approval, destructive authorization, residual-risk acceptance, and promotion from incubation. The human must receive the exact target, bounded scope, expected impact, prerequisites, recovery information, and verification result. Approval must be actionable: the reviewer must be able to challenge, block, allow expiry, and require revised evidence. Named reviewers, available response time, and escalation paths remain `TBD`.

## 10. Failure, Continuity, and Recovery

| Failure mode | Detection | Required outcome | Recovery direction |
|---|---|---|---|
| Invalid configuration | Typed validation | Denial before connection or mutation | Correct input; no rollback required |
| Reachability, authentication, database, or read-authorization failure | Separate connectivity checks | Classified secret-safe failure | Correct target or authority and retry only as appropriate |
| Pre-commit transaction failure | Managed transaction and injected seam | `rolled_back` | Verify no mutation, then retry only if policy permits |
| Transient replay-safe failure | Stable error classification | Bounded retry with exact attempt count | Stop at configured bound |
| Commit acknowledgement loss | Commit-boundary failure seam | `uncertain` | Independent verification and reconciliation; no blind retry |
| Batch interruption | Run and checkpoint state | Explicit failed or recoverable state | Resume only when source, target, contract, and checkpoint fingerprints match |
| Destructive prerequisite mismatch | Preview and authorization comparison | Denial before mutation | Generate new preview and authority evidence |
| Client or cleanup repetition | Idempotent close and teardown | Safe repeated completion | Verify no test-owned resources remain |

Maximum tolerated loss, service recovery objectives, operational availability, and support escalation remain `TBD` because production service characteristics are not yet approved.

## 11. Organizational Impact: Four Frames

| Frame | Expected benefit | Risk or tension | Proposed action |
|---|---|---|---|
| Structural | Centralizes operational contracts and controls while preserving consumer domain ownership | Adapter and consumer boundaries may be disputed; shared maintenance can become a bottleneck | Approve ownership matrix, interface/version policy, support model, and adoption sequence |
| Human Resource | Reusable diagnostics and consistent reports reduce repeated problem solving and make onboarding easier | Maintainers must learn governed contracts, explicit authority, and failure semantics; review workload may shift to exceptions | Provide examples, runbooks, test evidence, and migration guidance; measure review burden |
| Political | Clear separation prevents consumers from silently defining shared safety policy and prevents the adapter from taking over domain ownership | Control over package versions, data access, destructive authority, and release timing may create conflict | Name decision owners and escalation routes; keep consumer changes separately authorized |
| Symbolic | The project represents maturity: safety, reproducibility, evidence, and reuse instead of ad hoc scripts | Teams may interpret standardization as criticism of prior implementations or loss of autonomy | Present consolidation as preservation of proven patterns and correction of systemic risk, not individual failure |

Cross-frame tension: stronger structural controls improve safety but can increase human review burden and political resistance. Controls should be proportional, with read-only inspection easier than writes and destructive actions deliberately difficult.

## 12. Architecture Decisions and Implementation Requirements

### 12.1 Current Architecture Decisions

| Decision | Status | Rationale | Revisit trigger |
|---|---|---|---|
| Use official Neo4j Python driver behind a domain-neutral adapter | Proposed baseline | Preserves supported connectivity while centralizing operational policy | Driver or target architecture change |
| Keep skill, adapter, and consumer responsibilities separate | Repository rule | Avoids domain coupling and unclear ownership | Evidence shows boundary prevents required reuse |
| Keep harness internal to repository during incubation | Proposed baseline | Avoids premature packaging | Two independent repositories need the same harness contracts |
| Default to Community edition for tests | Proposed | Least-complex baseline | Approved requirement needs Enterprise-only behavior |
| Use session-level disposable container plus function-level reset | Proposed | Balances isolation and runtime cost | Safe reset is impractical or metadata leaks across tests |
| Treat APOC, GDS, and vector support as optional | Proposed baseline | Baseline operations must work without optional products | Approved contract changes minimum capability |
| Use checked-in machine-readable requirement catalog reconciled with specifications | Proposed preference | Supports deterministic evidence validation | A better approved source-of-truth design is selected |

### 12.2 Planned Adapter Boundaries

| Boundary | Responsibility |
|---|---|
| Configuration | Load approved sources, apply precedence, validate bounds and conflicts, preserve secret opacity |
| Client lifecycle | Create governed driver client, configure policies, close resources idempotently |
| Target resolution | Resolve server, database, access mode, scope, and stable credential-free fingerprint |
| Operation registry | Hold immutable named and versioned parameterized operation contracts and provenance |
| Validation and policy | Reject invalid input, access escalation, unsafe identifiers, unbounded behavior, and missing authority |
| Execution | Run bounded read, write, transaction, schema, and batch functions through explicit database sessions |
| Resilience | Classify errors, retry only eligible failures, distinguish rollback and uncertain outcomes |
| Reporting | Return typed, structured, secret-safe envelopes with timing, counters, correlation, warnings, and recovery information |
| Lifecycle state | Represent runs, steps, checkpoints, fingerprints, and allowed transitions |
| Destructive safeguards | Separate preview, authorization, execution, and verification |

### 12.3 Initial Test-Harness Increment

The first harness increment is approved for implementation only when its parent requirements are approved. It should prove:

1. configuration precedence, validation, and secret-safe representation;
2. disposable pinned Neo4j startup, health, explicit database selection, and cleanup;
3. bounded read execution with zero mutation;
4. complete rollback after deterministic pre-commit failure;
5. replay-safe bounded retry and uncertain-commit handling;
6. idempotent batch replay without duplicate graph state;
7. secret absence across public and generated outputs;
8. destructive denial for absent or stale prerequisites;
9. deterministic JSON and Markdown evidence linked to requirements.

The neutral fixture contains three `HarnessEntity` nodes (`E-001` through `E-003`) and two `HARNESS_LINK` relationships (`R-001` and `R-002`). These identifiers are test-only and must not appear in production source.

### 12.4 Codex Handoff Constraints

- Inspect the repository and `pyproject.toml` before editing.
- Preserve approved requirement IDs and public contracts.
- Implement the smallest coherent approved increment.
- Do not implement unrelated production lifecycle functions merely to make harness tests pass.
- Use typed Python and small explicit interfaces.
- Use public adapter functions in tests; do not test private shortcuts.
- Inject failures only through documented seams.
- Avoid real waits in deterministic unit tests.
- Do not use broad exception suppression or cleanup outside test-owned scope.
- Run all configured formatting, linting, typing, packaging, unit, contract, security, and integration checks.
- Report changed files, commands and results, skips, blockers, residual risks, and cleanup evidence.

## 13. Requirements, Tests, and Evidence

### 13.1 Cross-Cutting Production Baseline

| ID | Requirement summary | Status |
|---|---|---|
| OPS-B-001 | Official driver behind domain-neutral adapter; consumer domain ownership retained | Proposed |
| OPS-B-002 | Parameterize values; govern dynamic identifiers | Proposed |
| OPS-B-003 | Default to read-only when intent or authority is unclear | Proposed |
| OPS-B-004 | Resolve explicit database and target fingerprint | Proposed |
| OPS-B-005 | Bound timeout, results, batches, retries, and elapsed time | Proposed |
| OPS-B-006 | Retry only transient replay-safe failures; govern uncertain commits | Proposed |
| OPS-B-007 | Return structured operation result envelope | Proposed |
| OPS-B-008 | Prevent secret exposure while preserving diagnostic value | Proposed |
| OPS-B-009 | Reject unbounded deletion and require destructive prerequisites | Proposed |
| OPS-B-010 | Use stable run, step, and checkpoint states | Proposed |
| OPS-B-011 | Prefer deterministic identity and idempotent loading | Proposed |
| OPS-B-012 | Provide unit and disposable-Neo4j integration tests | Proposed |

The detailed function catalog currently covers registration, configuration, client lifecycle, target resolution, connectivity, validation, capability and schema inspection, explain and preview behavior, run and step tracking, read and write execution, transactions, batches, checkpoints, redaction, destructive authorization and execution, and related reporting. The detailed specification remains the normative candidate source; this document summarizes it rather than duplicating every statement.

### 13.2 Initial Requirement-Linked Tests

| Test ID | Required evidence |
|---|---|
| HT-001 | Configuration precedence is enforced |
| HT-002 | Independent validation errors are reported without sentinel exposure |
| HT-003 | Disposable target becomes ready, explicit database resolves, bounded probe mutates nothing |
| HT-004 | Public result envelope satisfies contract |
| HT-005 | Registered bounded read returns expected records with zero mutation |
| HT-006 | Pre-commit failure rolls back complete write |
| HT-007 | Replay-safe transient failure retries only to bound |
| HT-008 | Uncertain commit is not blindly retried and provides recovery guidance |
| HT-009 | Same idempotency key produces same graph and no second-run creation |
| HT-010 | Sentinels are absent from all public, captured, and generated channels |
| HT-011 | Missing destructive prerequisite causes denial before mutation |
| HT-012 | Stale or mismatched destructive prerequisite causes denial before mutation |
| HT-013 | Evidence JSON validates and Markdown represents all approved requirements, including `not_tested` |
| HT-014 | Client closure and container teardown are safely repeatable |

### 13.3 Evidence Contract

Evidence must maintain:

> **Requirement → scenario → test → evidence → decision**

Each record should contain schema version, requirement ID, pytest node ID, category, result, duration, timestamp, commit SHA when available, Python version, Neo4j image, driver version, and artifact references. Allowed results are `pass`, `fail`, `skip`, `error`, and `not_tested`.

`build/test-evidence/evidence.json` and `build/test-evidence/evidence.md` must be generated from the same records and written atomically. Evidence must exclude raw Cypher, parameters, credentials, raw authorization evidence, container environment, stack traces, and unrestricted captured output.

## 14. Lifecycle and Readiness

### 14.1 Incubation Hypothesis

| Field | Current definition |
|---|---|
| Hypothesis | A domain-neutral adapter and governed skill can safely replace duplicated Neo4j operational behavior across independent repositories without absorbing their domain semantics. |
| Baseline | Repeated capabilities exist in at least three repositories with inconsistent safety and interface behavior. |
| Initial scope | Prove shared adapter contracts and internal harness evidence. |
| Initial users | Maintainers and consumers in the internal project portfolio. |
| Entry criteria | Requirements and architecture boundaries approved; supported runtime tuple selected; implementation issue authorized. |
| Evidence criteria | Required checks pass; adapter is used by visualizer smoke test and first idempotent market-intelligence load. |
| Scaling criteria | Reuse is demonstrated, ownership and compatibility policy are explicit, and operational support is viable. |
| Stop criteria | No active consumer need, unresolved ownership, unsafe contract, remediation cost exceeds value, or reuse cannot be demonstrated within the approved evaluation period. |
| Rollback criteria | Consumer adoption produces regression or unsafe behavior that cannot be resolved within approved scope. |
| Review date | TBD; should be assigned with the first implementation cycle. |
| Maximum investment | TBD |

### 14.2 Readiness Gates

| Gate | Required evidence | Current status |
|---|---|---|
| Requirements approval | Approved production and harness requirement baselines | Pending |
| Architecture readiness | Boundary, owner, supported versions, failure seams, and authority model resolved | Partial |
| Implementation readiness | `pyproject.toml`, package layout, CI, and approved issue inspected | TBD |
| Harness readiness | Pinned image, Docker preflight, fixtures, evidence schema, and public seams available | Partial: local Docker/WSL 2 execution verified; supported tuple, CI preflight, fixtures, evidence schema, and public seams remain pending |
| Consumer adoption | At least two representative consumers exercise shared adapter behavior | Pending |
| Stable promotion | Acceptance checks, support ownership, version policy, documentation, and reuse evidence | Pending |

### 14.3 Retirement and Decommissioning

If incubation fails, preserve architecture decisions, requirement specifications, capability inventory, test patterns, and lessons learned. Remove or revoke test and release credentials, remove incomplete consumer integrations, mark the repository status clearly, and archive or retire according to portfolio policy. Data disposition, release deprecation period, and consumer transition steps remain `TBD`.

## 15. Assumptions and Open Decisions

### 15.1 Assumptions

| ID | Assumption | Impact if false | Validation |
|---|---|---|---|
| A-001 | Multiple consumers still need a shared Neo4j operational capability | Project may not justify continued incubation | Confirm active consumer owners and timelines |
| A-002 | The official Neo4j driver can support the required baseline without mandatory APOC or GDS | Baseline scope or dependency policy changes | Execute capability and integration tests |
| A-003 | Consumers can adopt the adapter without moving domain behavior into it | Boundary may prevent practical reuse | Validate with visualizer and market-intelligence adoption |
| A-004 | Docker-backed disposable testing is available in designated CI | Integration evidence may require another isolation mechanism | Local Docker Desktop/WSL 2 capability verified 2026-07-30; designated CI remains unverified |
| A-005 | Jason Brunelle is the current sponsor and architecture decision owner | Approval and accountability may be assigned incorrectly | Confirm formal roles |

### 15.2 Open Decisions

| ID | Decision needed | Why material | Suggested owner |
|---|---|---|---|
| Q-001 | Who formally owns the adapter, skill, security review, and releases? | Required for accountability and stable operation | Project sponsor |
| Q-002 | Which Python, Neo4j driver, Neo4j image, and Neo4j edition form the initial supported tuple? | Required for reproducibility and acceptance | Technical owner and architecture owner |
| Q-003 | Is the adapter independently versioned and published, or consumed from the repository? | Affects release, adoption, and compatibility | Project owner |
| Q-004 | Which public dependency seams are approved for failure injection? | Required for deterministic rollback and retry tests | Architecture and technical owner |
| Q-005 | Where do run and checkpoint records reside? | Affects failure isolation, data lifecycle, and consumer coupling | Architecture owner |
| Q-006 | What is the destructive authorization issuer, threshold, evidence format, and expiry policy? | Technical access cannot establish business authority | Business and risk owner |
| Q-007 | What is the target fingerprint normalization contract? | Required to bind operations and authorization reliably | Architecture owner |
| Q-008 | What data and evidence retention periods apply? | Required for privacy, audit, and cost | Data or risk owner |
| Q-009 | Was the embedded `content-engine` default credential ever used? | May require immediate rotation and incident handling | Repository owner |
| Q-010 | What is the incubation evaluation period, maximum investment, and review date? | Prevents indefinite retention based on potential value | Project sponsor |
| Q-011 | Which consumer is adopted first and who owns each adoption change? | Determines implementation sequence and evidence | Project sponsor and consumer owners |
| Q-012 | Which service-level, performance, and cost targets apply? | Required before production readiness | Product and operations owner |

### 15.3 Decision Log

| ID | Date | Decision | Status | Evidence and limits | Revisit trigger |
|---|---|---|---|---|---|
| D-001 | 2026-07-30 | Use `testcontainers[neo4j]` with Docker Desktop's WSL 2 Linux-container backend for local disposable Neo4j verification. Do not require a separate Ubuntu WSL distribution, Windows Java, Neo4j Desktop, fixed host ports, persistent volumes, or a persistent Neo4j server. Generate test-only credentials and do not read developer or production `.env` files. | Approved local execution approach | WSL 2 executed successfully; Docker engine responded; `docker run --rm hello-world` pulled and ran successfully. GitHub #28 records the environment findings and owner direction. This does not approve a compatibility tuple or establish CI readiness. | Docker Desktop/WSL 2 becomes unsupported, designated CI cannot provide equivalent isolation, or issue #3 selects an incompatible supported tuple. |

## 16. Recommended Next Architecture Decisions

Before Codex begins the first production implementation increment:

1. approve or revise the cross-cutting and detailed production requirements;
2. approve the first harness increment and its requirement-linked tests;
3. name the project, technical, release, and risk decision owners;
4. select and pin the initial Python, driver, Neo4j image, and edition tuple;
5. decide packaging and versioning strategy;
6. approve the public failure-injection seams;
7. define destructive authorization and recovery evidence contracts;
8. select the first consumer adoption case and its owner;
9. assign the incubation review date and maximum investment.

## 17. Architecture Review Record

| Review area | Reviewer | Status | Finding or condition |
|---|---|---|---|
| Business intent and value | TBD | Pending | Confirm active consumers and measurable benefit |
| Architecture boundary | TBD | Pending | Proposed boundary is clear and evidence-supported |
| Data and context | TBD | Pending | Retention and sensitive-parameter rules unresolved |
| Security and destructive safety | TBD | Pending | Authorization model and credential disposition unresolved |
| Operations and recovery | TBD | Pending | SLOs, support model, and uncertain-commit procedure unresolved |
| Organizational readiness | TBD | Pending | Ownership and adoption workload unresolved |
| Test evidence | TBD | Pending | Harness specified but execution evidence not yet established |

### Decision

**Current recommendation:** Continue incubation and approve a bounded first implementation cycle after the open readiness decisions above are resolved.

**Confidence:** Medium-high that consolidation is justified; medium regarding production readiness because supported versions, ownership, and executed evidence are unresolved.

**Decision owner:** TBD
**Next review date:** TBD

## Revision History

| Version | Date | Author | Status | Summary |
|---|---|---|---|---|
| 0.1 | 2026-07-17 | OpenAI Codex with project evidence | Draft | Blank architecture information requirements template |
| 0.2 | 2026-07-17 | OpenAI Codex with project evidence | Prepopulated draft | Added known project intent, boundaries, risks, proposed requirements, harness plan, lifecycle, and open decisions |
| 0.3 | 2026-07-30 | OpenAI Codex at project-owner direction | Draft with approved decision | Logged the verified local Docker Desktop/WSL 2 Testcontainers approach, clarified its limits, and updated harness readiness evidence |
