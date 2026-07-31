# Neo4j Operations Test Harness Implementation Specification

**Status:** Local execution approach approved; implementation remains gated

**Audience:** Architecture reviewers, maintainers, and Codex

**Repository:** `Network-Centric-LLC/neo4j-operations`

**Location:** Internal development infrastructure under `tests/`

**Source baseline:** Commit `1c9ddeb0e7016cff02902956954d551ccc995b49`

## Decision record

On 2026-07-30, the project owner directed that the verified local environment
findings be documented and the execution decision logged. The approved local
approach is:

- use `testcontainers[neo4j]` with Docker Desktop's WSL 2 Linux-container
  backend;
- allocate ephemeral host ports and use only test-owned, disposable resources;
- do not require a separate Ubuntu WSL distribution, Windows Java
  installation, Neo4j Desktop installation, fixed port, persistent volume, or
  persistent Neo4j server; and
- generate test-only credentials without reading developer or production
  `.env` files.

The verification established local Docker capability by executing WSL,
contacting the Docker engine, pulling an image, and running a disposable
container successfully. It did not establish CI container availability or
select the supported Python, Neo4j server, driver, pytest, and Testcontainers
versions. Those compatibility decisions remain owned by GitHub issue #3.
Implementation remains owned by issue #21 and blocked by its recorded
dependencies, including the repository foundation in issue #10.

GitHub issue #28 is the durable readiness and approval handoff for this
decision.

## 1. Objective

Implement a reusable, isolated, deterministic, and auditable test harness that verifies the public behavior of `neo4j_operations` against approved requirements. The harness must produce human-readable pytest failures and machine-readable evidence without introducing consumer-domain behavior or production runtime dependencies.

Success means a maintainer or Codex can run one documented command from a clean checkout with Docker available and obtain:

- passing unit, contract, security, and first-increment integration tests;
- a fresh disposable Neo4j environment with reliable cleanup;
- evidence mapped to requirement IDs;
- no exposed sentinel secrets;
- no dependency on persistent developer data or fixed host ports.

## 2. Interpretation

`MUST` is required for acceptance. `SHOULD` is the default unless an architecture decision records why a deviation is safer or simpler. `MAY` is optional. This document specifies the harness, not unimplemented production functions.

## 3. Architectural decisions

| Decision | Specification | Rationale |
|---|---|---|
| Repository boundary | Keep the harness under `tests/harness`; do not create a separate project or install it with `neo4j_operations`. | Reuse has not yet justified packaging and versioning overhead. |
| Test runner | Use `pytest` and registered custom markers. | Readable tests, fixture support, and CI compatibility. |
| Disposable database | Use `testcontainers[neo4j]` as the programmatic lifecycle mechanism. Pin the Neo4j image by repository configuration; do not use `latest`. | Unique ports and reliable per-run lifecycle work well in VS Code, Windows Docker Desktop, and CI. |
| Compose file | `docker-compose.test.yml` MAY be supplied as a documented diagnostic fallback but MUST NOT be required by the automated pytest lifecycle. | Avoid two competing lifecycle implementations. |
| Production access | Exercise production behavior through public `neo4j_operations` functions. Direct driver access is allowed only for harness setup, observation, cleanup, and fault-seam test doubles. | Prevent tests from passing against private implementation details. |
| Failure injection | Prefer typed fakes/wrappers at documented driver, session, transaction, clock, and authorization seams. Initial integration tests must not require network chaos or privileged Docker operations. | Deterministic, portable failure evidence. |
| Evidence | A pytest plugin/hook records JSON; Markdown is rendered deterministically from the same records. | One authoritative evidence model, usable by humans and CI. |
| Parallel tests | Initial integration tests run serially. Unit and contract tests may run in parallel. | Avoid nondeterministic shared-database state until database-per-worker isolation is implemented. |

## 4. Required repository layout

```text
tests/
├── unit/
│   ├── test_config.py
│   ├── test_operation_validation.py
│   ├── test_redaction.py
│   └── test_retry_policy.py
├── integration/
│   ├── test_connectivity.py
│   ├── test_read_write.py
│   ├── test_transactions.py
│   ├── test_batch_idempotency.py
│   └── test_destructive_safeguards.py
├── contract/
│   ├── test_result_envelope.py
│   ├── test_operation_report.py
│   └── test_public_adapter_contract.py
├── fixtures/
│   ├── operations/
│   ├── schema_plans/
│   ├── datasets/
│   └── expected_results/
├── harness/
│   ├── __init__.py
│   ├── facade.py
│   ├── neo4j_instance.py
│   ├── graph_assertions.py
│   ├── report_assertions.py
│   ├── run_assertions.py
│   ├── security_assertions.py
│   ├── failure_injection.py
│   └── requirement_evidence.py
└── conftest.py
```

The implementation MAY consolidate very small modules, but it must preserve the responsibilities, public fixture contract, and requirement traceability. Generated evidence belongs under `build/test-evidence/` and must be ignored by Git.

## 5. Harness requirements

### Cross-cutting baseline

| Requirement ID | Level | Normative statement |
|---|---|---|
| TH-B-001 | MUST | Treat all databases, containers, networks, volumes, files, and credentials created by the harness as test-owned resources with unique run identifiers. |
| TH-B-002 | MUST | Use only synthetic, domain-neutral fixtures; do not encode ArchiMate, market-intelligence, content-engine, or other consumer semantics. |
| TH-B-003 | MUST | Invoke production behavior only through documented public interfaces; direct Cypher is limited to bounded harness setup, observation, and cleanup operations in test code. |
| TH-B-004 | MUST | Pin the supported Python, Neo4j server, Neo4j driver, pytest, and testcontainer dependency ranges in repository configuration. The Neo4j image must not use a floating tag. |
| TH-B-005 | MUST | Generate test credentials at runtime or use explicit non-production sentinel credentials. Never use a developer credential or read the production `.env`. |
| TH-B-006 | MUST | Set bounded startup, health-check, query, transaction, retry, and teardown timeouts. A timeout must fail or skip with actionable diagnostics and must not hang CI. |
| TH-B-007 | MUST | Make cleanup idempotent and execute it from `finally`-equivalent fixture teardown after pass, fail, skip, or interruption where pytest permits teardown. |
| TH-B-008 | MUST | Produce deterministic assertions and evidence. Sort maps, nodes, relationships, schema objects, requirement IDs, and report rows before comparison or serialization. |
| TH-B-009 | MUST | Register all pytest markers in `pyproject.toml`; unknown markers must be treated as configuration errors. |
| TH-B-010 | MUST | Keep harness modules outside the production wheel and verify wheel contents in a packaging test or build check. |
| TH-B-011 | MUST | A failed assertion must identify expected state, actual state, a bounded difference, the public operation involved, and linked requirement IDs without exposing secrets. |
| TH-B-012 | MUST | Do not mark a requirement passed merely because no linked test exists. Missing evidence is `not_tested`, not `pass`. |

### TH-001 through TH-006: disposable instance lifecycle

| Requirement ID | Level | Normative statement |
|---|---|---|
| TH-I-001 | MUST | `load_test_profile()` must load only approved test settings and defaults, including an explicitly pinned image and database name. |
| TH-I-002 | MUST | `validate_test_profile()` must reject `latest`, fixed production-like credentials, external hosts, unbounded timeouts, persistent host mounts, and missing image/database values. |
| TH-I-003 | MUST | `start_instance()` must let Docker allocate a free host port, assign a unique resource name, and avoid mounting repository or user data into the container. |
| TH-I-004 | MUST | The container must expose a health check or the harness must perform bounded readiness polling. A running process alone is not readiness evidence. |
| TH-I-005 | MUST | `wait_until_ready()` must distinguish Docker unavailable, image pull/start failure, Bolt unreachable, authentication failure, and requested-database failure. |
| TH-I-006 | MUST | Docker unavailability must skip integration tests with one actionable message while unit and contract tests continue. CI jobs designated for integration testing must treat the skip as a failed job through an explicit preflight check. |
| TH-I-007 | MUST | `build_test_config()` must return input compatible with public configuration functions and must not expose the password in `repr`, logs, pytest IDs, evidence, or exception messages. |
| TH-I-008 | MUST | `stop_instance()` must close test-owned clients before removing the container and must tolerate repeated calls. |
| TH-I-009 | MUST | Teardown must not remove any resource that lacks the current run's ownership label or unique identifier. |

### TH-007 through TH-010: façade, isolation, and arrangement

| Requirement ID | Level | Normative statement |
|---|---|---|
| TH-F-001 | MUST | The function-scoped `neo4j_harness` fixture must begin with an empty neutral data state and explicit database selection. |
| TH-F-002 | MUST | The façade must expose `client`, `database`, a secret-safe `instance_id`, snapshots, graph assertions, report assertions, security assertions, and approved failure controls. |
| TH-F-003 | MUST | Harness setup and cleanup queries must be constants owned by the test suite, parameterized where values are accepted, time bounded, and unavailable from the production package. |
| TH-F-004 | MUST | `seed_graph()` must use deterministic IDs and bounded fixture sizes and return the canonical post-seed snapshot. |
| TH-F-005 | MUST | `register_test_operation()` must call the public operation-registration function. It must not insert directly into a private registry. |
| TH-F-006 | MUST | `verify_isolation()` must fail if a test inherits application data, schema objects, run records, or checkpoints not declared by its fixture. |
| TH-F-007 | SHOULD | Prefer one container per test session and function-level graph reset for the initial increment. If production metadata prevents safe reset, use a unique database per test when the supported Neo4j edition permits it. |

### TH-011 through TH-016: snapshots and graph assertions

| Requirement ID | Level | Normative statement |
|---|---|---|
| TH-G-001 | MUST | A graph snapshot must include normalized nodes, normalized relationships, node/relationship counts, constraints, and indexes needed by the assertion. |
| TH-G-002 | MUST | Snapshot identity must use stable fixture keys and relationship endpoints/type; internal Neo4j element IDs must not be the sole comparison key. |
| TH-G-003 | MUST | Snapshot serialization must normalize Neo4j temporal, spatial, byte, list, and map values into deterministic JSON-compatible values or reject unsupported fixture values clearly. |
| TH-G-004 | MUST | `assert_no_mutation(before)` must compare both graph data and schema and must also inspect available production summary counters. |
| TH-G-005 | MUST | `assert_same_graph(expected)` must report additions, removals, and changed properties with a configured maximum diff size. |
| TH-G-006 | MUST | Assertions must query an explicit database with read access and bounded results. |

### TH-017, TH-023, and TH-024: report and evidence contracts

| Requirement ID | Level | Normative statement |
|---|---|---|
| TH-E-001 | MUST | Register `requirements(*ids)` as a pytest marker and validate every ID against a repository-owned requirement catalog generated from or reconciled with approved specifications. |
| TH-E-002 | MUST | Each evidence record must contain schema version, requirement ID, pytest node ID, test category, result, duration, timestamp, commit SHA when available, Python version, Neo4j image, driver version, and artifact references. |
| TH-E-003 | MUST | Evidence result values are exactly `pass`, `fail`, `skip`, `error`, and `not_tested`. An expected failure must not be recorded as `pass` unless the requirement explicitly defines that negative outcome. |
| TH-E-004 | MUST | The recorder must emit `build/test-evidence/evidence.json` and `build/test-evidence/evidence.md` from the same in-memory records. |
| TH-E-005 | MUST | Writes must be atomic by writing a sibling temporary file and replacing the target after successful serialization. |
| TH-E-006 | MUST | The JSON artifact must validate against a versioned schema stored in `tests/fixtures/expected_results/requirement_evidence.schema.json`. |
| TH-E-007 | MUST | The Markdown matrix must contain requirement ID, linked test node ID, category, result, duration, and evidence reference. It must include approved requirements with no tests as `not_tested`. |
| TH-E-008 | MUST | Evidence must not contain raw query text, parameters, credentials, authorization evidence, container environment, stack traces, or unrestricted captured output. |
| TH-E-009 | MUST | `assert_operation_report()` must verify OPS-B-007 fields applicable to the operation and report missing, unexpected, malformed, or secret-bearing fields. |

### TH-018: security assertions

| Requirement ID | Level | Normative statement |
|---|---|---|
| TH-S-001 | MUST | Use unique sentinel values for password, URI user-info, token, sensitive parameter, and authorization evidence. No real secret may be introduced to test redaction. |
| TH-S-002 | MUST | `assert_secret_absent()` must recursively inspect public result objects, `repr`, JSON serialization, captured logs, captured stdout/stderr, evidence records, and public exception messages. |
| TH-S-003 | MUST | Sentinel comparison must check raw values and approved encoded or embedded forms that the production interface could emit. Hashes deliberately used as non-reversible fingerprints are allowed only when the tested contract permits them. |
| TH-S-004 | MUST | Security assertions and their failure messages must identify the output channel and path but must not print the secret value. |
| TH-S-005 | MUST | A dedicated regression test must scan the final evidence artifacts for sentinel absence. |

### TH-019 through TH-022: controlled failure injection

| Requirement ID | Level | Normative statement |
|---|---|---|
| TH-X-001 | MUST | Failure controls must be opt-in, function-scoped, deterministic, and restored automatically after each test. |
| TH-X-002 | MUST | Failure injection must target documented dependency seams, not patch arbitrary internal local variables or bypass the public function under test. |
| TH-X-003 | MUST | `inject_transaction_failure()` must fail before commit so rollback can be asserted unambiguously. |
| TH-X-004 | MUST | `inject_uncertain_commit()` must simulate an acknowledgement loss at the commit boundary and require the production outcome `uncertain`; the test must not infer committed or rolled back without independent evidence. |
| TH-X-005 | MUST | `inject_transient_failures(count)` must record exact attempts and must reject negative or unbounded counts. |
| TH-X-006 | MUST | Failure types must map to stable production error classifications. Harness-only exception types must not escape as the asserted public contract. |
| TH-X-007 | SHOULD | Use a controllable clock or zero-delay sleeper for retry-policy unit tests so tests do not wait for real backoff intervals. Integration tests may verify one small bounded delay when timing behavior itself is under test. |

### TH-025 and TH-026: run and checkpoint assertions

| Requirement ID | Level | Normative statement |
|---|---|---|
| TH-R-001 | MUST | `assert_run_state()` must verify the stable run/step ID, current state, prior state when available, outcome, sanitized error, and permitted transition. |
| TH-R-002 | MUST | `assert_checkpoint()` must verify run/step binding, source/target/contract fingerprints, monotonic sequence, durable counts, position token, and idempotency context. |
| TH-R-003 | MUST | Assertions must distinguish `rolled_back`, `failed`, and `uncertain`; they must not treat these outcomes as synonyms. |
| TH-R-004 | MUST | Resume tests must prove unchanged fingerprints and correct continuation position; changed source, target, contract, or checkpoint must be rejected. |

## 6. Initial requirement-linked test set

The first Codex implementation must create or enable the following tests. If a referenced production function is not yet implemented, the test must be marked `skip` with the blocking function and requirement IDs; it must not be replaced by a fake test of the harness itself.

| Test ID | Category | Required behavior | Linked requirements |
|---|---|---|---|
| HT-001 | unit | Configuration precedence is explicit override → approved environment → config file → non-secret default. | OPS-B-008, NF-007-R04 |
| HT-002 | unit/security | Configuration validation reports independent errors without revealing sentinel credentials. | OPS-B-008, NF-008-R04, NF-055-R04 |
| HT-003 | integration | Disposable instance becomes ready, resolves an explicit database, passes bounded read probes, and mutates nothing. | OPS-B-004, NF-011-R04, NF-011-R06 |
| HT-004 | contract | Public result envelope contains applicable identity, target, correlation, timing, attempts, counters, outcome, warnings, and safe error fields. | OPS-B-007 |
| HT-005 | integration | Registered bounded read returns expected records and creates, updates, and deletes zero records. | OPS-B-002, OPS-B-005, NF-033-R03, NF-033-R06 |
| HT-006 | integration/failure | A deterministic pre-commit write failure rolls back the complete write and reports `rolled_back`. | OPS-B-010, NF-034-R04 |
| HT-007 | unit/failure | A replay-safe transient failure retries only to the configured bound and reports exact attempts. | OPS-B-005, OPS-B-006 |
| HT-008 | unit/failure | An uncertain commit is not automatically retried without proven replay safety and returns recovery guidance. | OPS-B-006, NF-034-R04 |
| HT-009 | integration/idempotency | Running the same bounded neutral batch twice with the same idempotency key produces the same graph; the second run creates nothing. | OPS-B-011, NF-036-R06 |
| HT-010 | security | Sentinels are absent from logs, stdout/stderr, errors, result envelopes, reports, and serialized public objects. | OPS-B-008, NF-055-R03, NF-055-R04 |
| HT-011 | integration/negative | Destructive execution without every required prerequisite is denied before mutation. | OPS-B-009, NF-058-R06, NF-059-R06 |
| HT-012 | integration/negative | A stale or mismatched preview fingerprint, target, scope, authorization, expiry, or recovery point is denied before mutation. | NF-058-R04, NF-058-R06, NF-059-R04, NF-059-R06 |
| HT-013 | evidence | Evidence JSON validates against its schema and Markdown contains pass/fail/skip/not-tested rows for the approved catalog. | OPS-B-012, TH-E-001 through TH-E-009 |
| HT-014 | lifecycle | Client closure and container teardown are safe when invoked repeatedly. | NF-012-R04, NF-012-R06, TH-B-007 |

## 7. Neutral fixture specification

The initial dataset contains exactly:

- three nodes labeled `HarnessEntity`, keyed by `harness_id`: `E-001`, `E-002`, `E-003`;
- two relationships of type `HARNESS_LINK`, keyed by `harness_id`: `R-001` from `E-001` to `E-002`, and `R-002` from `E-002` to `E-003`;
- non-sensitive scalar properties sufficient to verify parameterization and updates;
- one optional uniqueness constraint named `harness_entity_id_unique` used only by schema tests.

`HarnessEntity` and `HARNESS_LINK` are test-only identifiers. They must never appear in `src/neo4j_operations`.

Fixture operations must be stored as named, versioned assets. At minimum provide:

- `harness.read_entity.v1`;
- `harness.upsert_entity.v1`;
- `harness.upsert_link.v1`;
- `harness.fail_after_write.v1` or an equivalent transaction callback fixture;
- `harness.delete_bounded.v1`.

All values must be parameters. Test operation IDs, trusted labels, and relationship types may be resolved from the immutable test registry rather than accepted as arbitrary input.

## 8. Pytest configuration and commands

Register at least these markers:

```text
unit, integration, contract, security, negative, transaction,
idempotency, recovery, destructive, evidence, requirements
```

Provide repository scripts or documented commands equivalent to:

```bash
python -m pytest tests/unit tests/contract -m "not integration"
python -m pytest tests/integration -m integration
python -m pytest
```

The exact formatter, linter, and type checker must follow `pyproject.toml`. Codex must run every configured check rather than assume tool names. Integration execution must have a documented Docker preflight.

## 9. CI behavior

CI must separate fast checks from Docker-backed integration tests:

1. formatting, linting, typing, packaging, unit, contract, and security tests;
2. Docker preflight and integration tests;
3. evidence schema validation and artifact upload.

The integration job must fail if Docker is expected but unavailable or if every integration test is skipped. Evidence artifacts must be retained on both success and failure. Compatibility testing beyond the repository's initial supported Python, driver, and Neo4j versions is deferred until those supported versions are approved.

## 10. Acceptance criteria

Implementation is accepted only when all applicable conditions are met:

- the required layout, fixture contracts, and initial test set exist;
- the Neo4j image and dependencies are pinned to approved ranges;
- a clean run with Docker starts without fixed ports or persistent mounts;
- each integration test begins from its declared state and cleanup occurs after an intentionally failing test;
- public adapter functions, not private implementation paths, are under test;
- rollback, idempotency, redaction, and destructive denial tests pass where their production functions exist;
- blocked tests are explicit skips linked to missing production functions and requirements;
- `evidence.json` validates against its schema and `evidence.md` agrees with it;
- approved requirements with no executed evidence appear as `not_tested`;
- sentinel values are absent from all captured and generated artifacts;
- the built wheel excludes `tests`, `build/test-evidence`, and Docker assets;
- configured formatting, linting, typing, packaging, unit, contract, security, and integration checks pass;
- Codex reports changed files, commands and results, skipped tests, unresolved production blockers, residual risks, and cleanup evidence.

## 11. Codex implementation rules

Codex must:

1. inspect the repository and current `pyproject.toml` before editing;
2. preserve approved requirement identifiers and public contracts;
3. implement the smallest coherent first increment described here;
4. avoid implementing missing production lifecycle functions merely to make harness tests pass unless separately approved;
5. use typed Python and small explicit interfaces;
6. avoid sleeps in deterministic unit tests;
7. avoid broad exception suppression and destructive cleanup outside test-owned scope;
8. add comments only where a safety boundary or non-obvious failure model needs explanation;
9. update documentation and evidence schemas with code changes;
10. stop and record an architectural blocker if public seams required for deterministic failure injection do not exist rather than patching arbitrary internals.

## 12. Deferred work

The following are out of the initial increment:

- extracting the harness into its own package or repository;
- consumer adoption tests and domain fixtures;
- APOC or GDS installation unless an approved production requirement needs it;
- multi-version Neo4j/Python/driver compatibility matrices;
- performance benchmarking beyond verifying configured bounds;
- network partition, process-kill, disk-full, cluster, routing, or causal-consistency chaos tests;
- parallel integration execution;
- production data migration or destructive-operation execution.

## 13. Risks and open decisions

| Item | Current decision or required resolution |
|---|---|
| Supported Neo4j image | Must be approved and pinned before implementation completion; do not choose `latest`. |
| Supported Python and driver range | Derive from repository packaging decisions; record the initial supported tuple in evidence. |
| Neo4j edition | Default to Community unless an approved requirement needs Enterprise-only behavior. |
| Database isolation | Use session container plus function reset initially; reconsider unique databases if operational metadata makes safe reset impractical. |
| Failure seams | If public dependency injection is absent, propose the smallest explicit seam as a production architecture decision. |
| Evidence catalog source | Prefer a checked-in machine-readable catalog reconciled with the approved Markdown specifications; generation from Markdown must be deterministic and tested. |
| Integration skips in local development | Allowed when Docker is unavailable; prohibited from silently passing the designated CI integration job. |

## 14. Traceability summary

| Harness capability | Primary production requirements evidenced |
|---|---|
| Instance lifecycle and connectivity | OPS-B-004, OPS-B-012, NF-011-R04, NF-011-R06, NF-012-R04 |
| Graph snapshots and no-mutation assertions | OPS-B-003, NF-011-R06, NF-033-R06 |
| Transaction failure injection | OPS-B-006, OPS-B-010, NF-034-R04, NF-035-R04 |
| Batch replay | OPS-B-011, NF-036-R04, NF-036-R06 |
| Run and checkpoint assertions | OPS-B-010, NF-037-R04, NF-060-R04, NF-061-R04 |
| Security scanning | OPS-B-008, NF-055-R03, NF-055-R04 |
| Destructive denial | OPS-B-009, NF-058-R04, NF-058-R06, NF-059-R04, NF-059-R06 |
| Evidence reporting | OPS-B-007, OPS-B-012 and each executed function requirement |
