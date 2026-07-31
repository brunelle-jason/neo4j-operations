# Neo4j Operations Test Harness Function Inventory

**Status:** Proposed implementation baseline

**Audience:** Architecture reviewers, maintainers, and Codex

**Scope:** Internal development infrastructure in `neo4j-operations`; consumer-domain testing is excluded.

**Source baseline:** Commit `1c9ddeb0e7016cff02902956954d551ccc995b49` and `neo4j_operations_recommended_function_requirements.md`.

## Purpose

The test harness provides a repeatable way to start an isolated Neo4j instance, exercise `neo4j_operations` only through its public interfaces, introduce controlled failures, make graph and security assertions, and produce evidence linked to approved requirement IDs.

The harness is an internal capability of the `neo4j-operations` repository during incubation. It is not a separately packaged project and is not installed with the production adapter.

## Boundary

The harness owns:

- disposable Neo4j lifecycle management;
- neutral test configuration and data;
- public-interface invocation support;
- graph snapshots and domain-neutral assertions;
- deterministic failure injection at approved seams;
- requirement markers, evidence collection, and evidence reports;
- integration-test isolation and cleanup checks.

The harness does not own:

- production connection, transaction, retry, redaction, or reporting logic;
- consumer labels, relationship types, schemas, queries, mappings, or business assertions;
- production container orchestration;
- generalized chaos engineering;
- cross-repository compatibility infrastructure until reuse is demonstrated.

## Lifecycle

> environment definition → instance startup → health verification → test arrangement → public operation execution → observation → assertion → evidence capture → cleanup verification → instance disposal → evidence aggregation

Cleanup and disposal must run after both successful and failed tests.

## Functions

The identifiers are neutral and stable. Implementation names may be adjusted only when the same responsibility and traceability are preserved.

| Function ID | Proposed function | Description | Module | Lifecycle stage |
|---|---|---|---|---|
| TH-001 | `load_test_profile()` | Loads the version-pinned image, ports, credentials, database, timeouts, and artifact paths used only by tests. | `tests/harness/neo4j_instance.py` | environment definition |
| TH-002 | `validate_test_profile()` | Rejects unsafe, incomplete, unpinned, persistent, or secret-exposing test configuration. | `tests/harness/neo4j_instance.py` | environment definition |
| TH-003 | `start_instance()` | Starts a uniquely named disposable Neo4j container without fixed host ports. | `tests/harness/neo4j_instance.py` | instance startup |
| TH-004 | `wait_until_ready()` | Polls bounded health and connectivity probes and returns diagnostics on timeout. | `tests/harness/neo4j_instance.py` | health verification |
| TH-005 | `build_test_config()` | Produces a production-compatible configuration request without logging the generated password. | `tests/harness/neo4j_instance.py` | health verification |
| TH-006 | `stop_instance()` | Stops and removes the container and test-owned resources idempotently. | `tests/harness/neo4j_instance.py` | instance disposal |
| TH-007 | `create_harness()` | Creates the test-facing façade from a governed production client and test metadata. | `tests/harness/facade.py` | test arrangement |
| TH-008 | `reset_graph()` | Restores an empty neutral graph using harness-owned setup authority, never a production destructive API shortcut. | `tests/harness/facade.py` | test arrangement |
| TH-009 | `seed_graph()` | Loads a bounded neutral fixture and returns its snapshot. | `tests/harness/facade.py` | test arrangement |
| TH-010 | `register_test_operation()` | Registers a neutral named operation through the public adapter interface. | `tests/harness/facade.py` | test arrangement |
| TH-011 | `snapshot_graph()` | Captures deterministic nodes, relationships, schema, and counts for later comparison. | `tests/harness/graph_assertions.py` | observation |
| TH-012 | `assert_graph_empty()` | Verifies zero application nodes and relationships. | `tests/harness/graph_assertions.py` | assertion |
| TH-013 | `assert_counts()` | Verifies exact node, relationship, and optional label/type counts. | `tests/harness/graph_assertions.py` | assertion |
| TH-014 | `assert_same_graph()` | Compares canonical snapshots and reports a bounded difference. | `tests/harness/graph_assertions.py` | assertion |
| TH-015 | `assert_no_mutation()` | Proves that a read or denied operation changed neither data nor schema. | `tests/harness/graph_assertions.py` | assertion |
| TH-016 | `assert_constraint_exists()` | Verifies a named constraint and its normalized properties. | `tests/harness/graph_assertions.py` | assertion |
| TH-017 | `assert_operation_report()` | Validates a result/report against its contract and requirement expectations. | `tests/harness/report_assertions.py` | assertion |
| TH-018 | `assert_secret_absent()` | Scans bounded captured outputs and serialized public objects for supplied sentinel secrets. | `tests/harness/security_assertions.py` | assertion |
| TH-019 | `inject_driver_failure()` | Replaces an approved client/driver seam with a deterministic classified failure. | `tests/harness/failure_injection.py` | test arrangement |
| TH-020 | `inject_transaction_failure()` | Raises before commit to prove rollback and error reporting. | `tests/harness/failure_injection.py` | test arrangement |
| TH-021 | `inject_uncertain_commit()` | Simulates loss of commit acknowledgement without asserting whether the database committed. | `tests/harness/failure_injection.py` | test arrangement |
| TH-022 | `inject_transient_failures()` | Produces a configured number of replay-safe transient failures before success or exhaustion. | `tests/harness/failure_injection.py` | test arrangement |
| TH-023 | `record_requirement_evidence()` | Records requirement, test node ID, outcome, duration, environment, and artifact references. | `tests/harness/requirement_evidence.py` | evidence capture |
| TH-024 | `write_evidence_matrix()` | Writes deterministic JSON and Markdown summaries after a test session. | `tests/harness/requirement_evidence.py` | evidence aggregation |
| TH-025 | `assert_run_state()` | Verifies a run or step state and its allowed transition history. | `tests/harness/run_assertions.py` | assertion |
| TH-026 | `assert_checkpoint()` | Verifies checkpoint sequence, position, fingerprints, and monotonicity. | `tests/harness/run_assertions.py` | assertion |
| TH-027 | `verify_isolation()` | Confirms the test database contains no state inherited from another test. | `tests/harness/facade.py` | cleanup verification |
| TH-028 | `verify_cleanup()` | Confirms client closure and removal of test-owned container resources. | `tests/harness/neo4j_instance.py` | cleanup verification |

## Public fixture contract

`conftest.py` must expose these fixtures:

| Fixture | Scope | Contract |
|---|---|---|
| `neo4j_instance` | session | A ready, version-pinned disposable instance; skipped with an actionable reason when Docker is unavailable. |
| `neo4j_harness` | function | A fresh database state plus a governed production client and the harness façade. Always closes the client and cleans test data. |
| `neutral_operations` | session | Immutable read, write, rollback, batch, schema, and destructive test-operation definitions. |
| `neutral_dataset` | function | Three neutral entities and two relationships with deterministic identities. |
| `sentinel_secrets` | function | Unique non-production values used to prove redaction. |
| `evidence_recorder` | session | Collects requirement evidence and writes final reports even when tests fail. |

## Initial implementation increment

The first increment must implement only the capability needed to prove:

1. configuration precedence, validation, and secret-safe representation;
2. disposable instance startup, connectivity, explicit database selection, and cleanup;
3. bounded read execution with zero mutation;
4. write rollback after a pre-commit failure;
5. idempotent batch replay without duplicated graph state;
6. secret absence from logs, exceptions, result envelopes, reports, and serialized public objects;
7. denial of destructive execution when preview, authorization, target, scope, expiry, or recovery prerequisites are absent or stale;
8. deterministic JSON and Markdown requirement-evidence output.

Checkpoint resume, compatibility matrices, schema application, and performance-bound tests remain specified extension points and must not block the first increment unless production functions already exist and are approved for implementation.

## Ownership and promotion decision

`tests/harness` remains internal until at least two independent repositories need the same container lifecycle, failure injection, assertion, and evidence contracts. Before extraction, record actual duplication, identify an owner, define compatibility policy, and compare the cost of a shared package with keeping small consumer adoption tests local.
