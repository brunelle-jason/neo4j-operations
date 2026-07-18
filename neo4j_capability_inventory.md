# Initial Neo4j Capability Inventory

**Date:** 2026-07-16  
**Scope:** `content-engine`, `neo4j-archi-import`, and `neo4j-archi-visualizer`  
**Purpose:** Identify reusable Neo4j capabilities for consolidation into the proposed Neo4j operations skill and shared Python adapter.

## Executive finding

The repositories contain enough repeated Neo4j behavior to justify consolidation. The strongest reusable foundation is in `neo4j-archi-import`, especially its configuration object, connectivity verification, external query registry, query-runtime abstraction, schema inspection assets, and test coverage. `content-engine` contributes useful load-state, lineage, and rerun concepts, but its implementation requires rewriting because it embeds a default password, opens a session for each row, lacks bounded retry and timeout policy, and does not make a complete load atomic. `neo4j-archi-visualizer` contributes useful bounded read/query patterns, but its fallback connectivity duplicates the adapter and its attempted reuse of `neo4j-archi-import` appears interface-incompatible.

**Recommended disposition:** Extract and rewrite the reusable operational capabilities into a domain-neutral adapter; build the skill around the adapter's proven workflows. Keep ArchiMate, content, visualization, and market-intelligence semantics in their owning applications.

## Repository summary

| Repository | Neo4j role | Evidence | Initial assessment |
|---|---|---|---|
| `Network-Centric-LLC/content-engine` | State-scoped staged graph loading | `neo4j_load.py`, CLI, external Cypher, load conventions, rerun tests, Docker configuration | Valuable operational concepts; implementation needs substantial safety and transaction redesign |
| `brunelle-jason/neo4j-archi-import` | Graph import, schema preparation, query registry, reset operations, load tracking | `db.py`, `config.py`, `query_registry.py`, `query_runtime.py`, `schema.py`, `load_tracking.py`, tests and operational documentation | Best candidate source for the shared adapter, after decoupling and safety hardening |
| `brunelle-jason/neo4j-archi-visualizer` | Read-only graph retrieval for visualization | `webapp/data_access.py`, `webapp/smoke_test.py`, `.env.example` | Preserve bounded read patterns; replace duplicate/incompatible connection creation with shared adapter |

## Capability inventory and classification

| Source asset | Capability | Coupling | Safety/quality observation | Classification | Proposed target |
|---|---|---:|---|---|---|
| `neo4j-archi-import/config.py` | Immutable Neo4j configuration and required-key validation | Low | Does not expose secrets; file parser is simple and does not integrate process environment or advanced driver settings | **Extract/Rewrite** | Adapter configuration contract |
| `neo4j-archi-import/db.py:create_driver` | Official-driver construction | Low | Clean but lacks timeout, pool, encryption, retry, user-agent, and driver lifecycle policy | **Rewrite** | Adapter connection factory |
| `neo4j-archi-import/db.py:verify_connection` | Driver connectivity plus database query verification | Low | Strong two-stage diagnostic pattern and explicit database selection | **Extract** | Skill diagnostic workflow and adapter health check |
| `neo4j-archi-import/query_registry.py` | Named/versioned external Cypher registry, overrides, optional hashes | Low | Strong provenance and testability pattern; override directory needs trust and path policy | **Extract/Rewrite** | Adapter query registry and operation contracts |
| `neo4j-archi-import/query_runtime.py` | Central query execution helpers | Low | Tests indicate reusable runtime boundary; requires explicit result, timeout, access-mode, retry, and reporting contracts | **Extract/Rewrite** | Adapter execution layer |
| `neo4j-archi-import/schema.py` | Apply core constraints and reporting indexes | Medium | External statements are useful; line-based splitting is fragile and schemas are ArchiMate-specific | **Reference/Rewrite** | Generic schema inspector/executor; retain statements in ArchiMate project |
| `neo4j-archi-import/db.py:reset_database` | Batched deletion, GDS cleanup, optional index/constraint removal | Low | Highly destructive; broad exception suppression and database-wide scope conflict with proposed safeguards | **Reference/Rewrite** | Skill destructive-operation pattern only after explicit target confirmation |
| `neo4j-archi-import/load_tracking.py` | Transaction-scoped load creation/finalization with source lineage | Medium | Good transaction-oriented concept, but embedded Cypher violates its own registry convention and load status values are not constrained | **Rewrite** | Domain-neutral checkpoint/load-run contract |
| `neo4j-archi-import` importer/orchestration assets | CSV import, transformation, catalog/state orchestration | High | Operational sequencing may generalize; labels, types, mappings, and transformations are ArchiMate-specific | **Reference** | Workflow examples; domain logic remains in importer |
| `neo4j-archi-import` schema/query tests | Registry, query-path, schema, config, and helper tests | Low-Medium | Valuable regression patterns and interface evidence | **Extract/Rewrite** | Adapter unit and integration test suite |
| `content-engine/neo4j_load.py` connection/session methods | Driver lifecycle and query execution | Low | Direct driver use; new session per method/row; no connectivity verification, timeout, retry, structured results, or managed transaction functions | **Rewrite** | Adapter lifecycle and transaction API |
| `content-engine/neo4j_load.py` state/load methods | Named state, current-state rotation, load status, staging lineage | Medium | Valuable checkpoint model, but state rotation and load operations are separate transactions | **Rewrite** | Optional generic load-run/checkpoint capability |
| `content-engine/cypher/load/*_upsert.cypher` | Idempotent element, property, and relationship staging | High | Demonstrates rerun-safe `MERGE` keys; entities and keys are content/ArchiMate-shaped | **Reference** | Neutral idempotency examples and contract tests |
| `content-engine/documentation/NEO4J_LOAD_STATE_CONVENTIONS.md` | Explicit state, load, lineage, and rerun conventions | Medium | Clear operational knowledge suitable for preservation after generalization | **Extract/Rewrite** | `references/operation_contracts.md` |
| `content-engine/tests/test_neo4j_load_rerun.py` | Integration evidence for same-state updates without duplication | Medium | Strong reusable acceptance-test pattern; apparently relies on a persistent local Neo4j and lacks cleanup isolation | **Extract/Rewrite** | Disposable-container idempotency tests |
| `content-engine/neo4j_load_cli.py` | Operational CLI for constraints, states, and imports | Medium | Contains an embedded default password (`P@ssw0rd!`), prints ad hoc summaries, and lacks dry-run/destructive controls | **Discard/Rewrite** | New skill scripts using validated configuration and structured reports |
| `content-engine/docker-compose.yml` and test runners | Disposable/local Neo4j execution support | Low | Useful integration-test seed; must verify image pinning, health checks, credential handling, isolation, and cleanup | **Reference/Rewrite** | Integration-test environment |
| `neo4j-archi-visualizer/webapp/data_access.py:create_driver` | Import-or-fallback connectivity | Low | Duplicates configuration. The imported `create_driver` requires a config argument, but the visualizer calls it without one and catches only `ImportError`; installed reuse may fail with `TypeError` | **Discard/Replace** | Shared adapter dependency |
| `neo4j-archi-visualizer/webapp/data_access.py` fetch functions | Parameterized, limited, read-only state/subgraph/community queries | Medium-High | Uses parameters and limits; dynamically interpolates trusted constant expressions; some sessions omit explicit database selection | **Reference/Rewrite** | Read-operation examples; visualization semantics stay local |
| `neo4j-archi-visualizer/webapp/smoke_test.py` | Minimal connection/query smoke test | Low | Useful neutral second use case; should call shared diagnostic and select database explicitly | **Extract/Rewrite** | Adapter smoke/integration test |
| `neo4j-archi-visualizer/.env.example` | Credential variable convention | Low | Uses safe placeholder but omits database and advanced connection settings | **Reference** | Configuration reference |

## Reusable capability set

### Shared Python adapter

1. Validated configuration with URI, username, password provider, database, timeouts, retry bounds, pool settings, encryption/trust options, and secret-safe representation.
2. Driver lifecycle and context management.
3. Connectivity and authentication diagnostics using `verify_connectivity()` plus a database-scoped read.
4. Named/versioned external query registry with optional integrity hashes.
5. Parameterized read and write execution with explicit access mode.
6. Managed transaction functions, bounded retries, timeouts, and standardized error translation.
7. Structured operation results containing query/operation ID, database, counters, timing, status, and redacted failure details.
8. Read-only schema inspection and guarded schema application.
9. Optional domain-neutral load-run/checkpoint records and idempotency helpers.

### Neo4j operations skill

1. Diagnose configuration and connection without displaying credentials.
2. Inspect databases, constraints, indexes, labels, relationship types, and query plans in read-only mode.
3. Select named operation contracts and require parameters.
4. Default to read-only access when authority is unclear.
5. Require exact database and target resolution plus confirmation for destructive work.
6. Reject unbounded deletion and raw untrusted identifier interpolation.
7. Run dry-run or explain/profile behavior where meaningful.
8. Produce structured execution and recovery reports.

### Remain application-owned

- ArchiMate element/relationship schemas, CSV mappings, projections, GDS algorithms, catalogs, materialization, and visualization semantics.
- Content-engine thesis/content entities and staging payload formats.
- Market-intelligence entities, provenance, relationships, ingestion, and ArchiMate export mappings.

## Immediate risks and gaps

| Risk or gap | Evidence | Required response |
|---|---|---|
| Embedded credential default | `content-engine/neo4j_load_cli.py` defaults to `P@ssw0rd!` | Remove from all extracted code; consider whether the credential was ever used and rotate if uncertain |
| Non-atomic loads | `content-engine` creates state/load and stages each row in separate sessions/transactions | Define batch and whole-operation transaction boundaries plus compensating recovery |
| Destructive database reset | `neo4j-archi-import/db.py` can delete all nodes and optionally schema | Do not copy directly; require explicit database, bounded targets, confirmation, backup/recovery guidance, and audit output |
| Connectivity interface mismatch | Visualizer calls imported `create_driver()` without required config | Replace with one stable adapter contract and regression-test both consumers |
| Missing resilience policy | No consistent bounded retry, timeout, or transient-error policy was found | Define centrally in adapter contracts |
| Inconsistent database selection | Some visualizer sessions use the driver default database | Require explicit database in the shared interface |
| Inconsistent query placement | Registry approach coexists with embedded multiline Cypher | Establish when named external queries are mandatory and how trusted templates are rendered |
| Weak audit contract | Existing outputs are print statements or domain-specific load fields | Standardize redacted structured operation summaries and counters |

## Recommended source precedence

When overlapping implementations exist:

1. Use `neo4j-archi-import` query registry and connection verification as the starting design.
2. Generalize `content-engine` load-state and rerun conventions, not its connection or CLI implementation.
3. Use the visualizer smoke test as the second neutral reuse case and preserve its bounded read-query lessons.
4. Rewrite destructive and transaction-sensitive behavior against the new safety contracts rather than copying it.

## Initial consolidation backlog

| Priority | Work item | Acceptance evidence |
|---:|---|---|
| 1 | Define `Neo4jConfig`, secret-redaction, driver lifecycle, and diagnostic result contracts | Unit tests prove missing/invalid configuration is reported without secret exposure |
| 2 | Define named query and execution contracts | Parameterized read succeeds; unregistered or unsafe dynamic query paths are rejected or explicitly governed |
| 3 | Implement read-only schema inspection | Disposable Neo4j test returns constraints and indexes without mutation |
| 4 | Implement transaction and retry policy | Transient failure tests show bounded retry; failed writes leave documented state |
| 5 | Implement structured operation report | Tests verify counters, duration, target database, status, and redacted errors |
| 6 | Generalize load-run/checkpoint semantics | Repeated neutral entity/relationship load produces no duplicates and records both attempts |
| 7 | Replace visualizer connectivity | Visualizer smoke test uses the adapter without ArchiMate behavior entering the adapter |
| 8 | Validate market-intelligence import | First end-to-end graph load meets idempotency and failure-state criteria |

## Confidence and unresolved questions

**Confidence:** Medium-high for the consolidation recommendation; medium for file-level completeness. The inventory used code search and targeted inspection of the default branches, not a complete clone and execution of every repository.

Unresolved questions:

1. Whether the `content-engine` default credential was used outside disposable local environments.
2. Whether `neo4j-archi-import/query_runtime.py` already implements retry, timeout, counters, or redaction beyond the inspected references.
3. Whether repository integration tests currently pass against the same supported Neo4j version.
4. Whether APOC or GDS is a required adapter dependency or should remain an optional project capability.
5. Whether load-state/checkpoint records should live in the same graph as domain data or in an external operational store.
6. Whether the shared adapter will be independently versioned as a Python package or shipped from the skill-development repository.

## Incubation decision

Continue the proposed `neo4j-operations-skill` incubation. The evidence now shows reuse across at least three repositories, but the first implementation cycle should prove the shared adapter contract before the skill is considered successful. Reassess after the visualizer smoke test and the first idempotent `market-intelligence` graph load both use the same adapter.