# Neo4j Operations Recommended Function Requirements

**Status:** Proposed baseline for review  
**Audience:** Architecture reviewers, maintainers, and Codex  
**Scope:** `neo4j-operations`; consumer domain behavior is excluded.  

## Interpretation

`MUST` is required for acceptance. `SHOULD` is the default unless a documented decision justifies deviation. `MAY` is optional. Recommendations remain proposed until approved.

## Cross-cutting baseline

| Requirement ID | Level | Normative statement |
|---|---|---|
| OPS-B-001 | MUST | Use the official Neo4j Python driver behind a domain-neutral adapter; consumers retain ownership of labels, relationship types, schemas, queries, and business rules. |
| OPS-B-002 | MUST | Accept Cypher values only through parameters. Dynamic labels, relationship types, property names, and database names must come from registered trusted definitions or an allowlist. |
| OPS-B-003 | MUST | Default to read-only inspection when caller intent, authority, database, target, or scope is unclear. |
| OPS-B-004 | MUST | Resolve an explicit database and target fingerprint before execution; never rely on an implicit default database for a modifying operation. |
| OPS-B-005 | MUST | Bound execution by configured transaction timeout, result limit, batch size, retry count, and total elapsed time. |
| OPS-B-006 | MUST | Retry only failures classified as transient and safe to replay. Do not automatically retry an operation with an uncertain commit outcome unless its idempotency policy proves replay safety. |
| OPS-B-007 | MUST | Return a structured result envelope containing operation ID/version, target fingerprint, database, correlation IDs, timing, attempts, counters, outcome, warnings, and secret-safe errors. |
| OPS-B-008 | MUST | Never log credentials, connection strings containing credentials, raw authorization evidence, or sensitive parameter values. Preserve diagnostic class and correlation data after redaction. |
| OPS-B-009 | MUST | Reject unbounded deletion. Destructive execution requires a prior preview, exact scope, time-bound authorization, recovery point, and post-operation verification. |
| OPS-B-010 | MUST | Represent runs, steps, and checkpoints with stable identifiers and explicit states. A failed transaction must leave the graph rolled back or reported as uncertain. |
| OPS-B-011 | SHOULD | Use deterministic identity keys and MERGE-based or equivalent idempotent patterns for repeatable entity and relationship loading. |
| OPS-B-012 | MUST | Provide unit tests for validation and policy, plus disposable-Neo4j integration tests for connectivity, transactions, schema operations, idempotency, failure rollback, and recovery. |

## NF-006 `register_operation()`

**Lifecycle:** `contract_definition`  
**Purpose:** Registers a named Cypher operation with its version, parameters, access mode, results, and provenance.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-006-R01 | MUST | The implementation MUST register a named Cypher operation with its version, parameters, access mode, results, and provenance. |
| NF-006-R02 | MUST | Accept a typed request containing operation ID, semantic version, parameter schema, access mode, Cypher asset reference/hash, result schema, provenance; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-006-R03 | MUST | Return immutable registered-operation contract or conflict inside the standard structured result envelope defined by OPS-B-007. |
| NF-006-R04 | MUST | Reject an existing operation ID/version when any contract or Cypher hash differs; require a new version instead of in-place mutation. |
| NF-006-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-006-R06 | MUST | Define an idempotency key or terminal-state rule so an identical safe replay does not duplicate durable state. |

### Acceptance criteria

- Valid case: given valid operation ID, semantic version, parameter schema, access mode, Cypher asset reference/hash, result schema, provenance, the function returns immutable registered-operation contract or conflict and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Replay case: two identical authorized calls produce one durable effect and report the second call as existing/matched/no-op as appropriate.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-007 `load_config()`

**Lifecycle:** `connection`  
**Purpose:** Loads Neo4j target, authentication, timeout, retry, security, and operational settings.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-007-R01 | MUST | The implementation MUST load Neo4j target, authentication, timeout, retry, security, and operational settings. |
| NF-007-R02 | MUST | Accept a typed request containing explicit overrides and approved environment/config sources; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-007-R03 | MUST | Return typed configuration object with source metadata; secret values remain opaque inside the standard structured result envelope defined by OPS-B-007. |
| NF-007-R04 | MUST | Use documented precedence: explicit caller overrides, approved environment variables, configuration file, then non-secret defaults. Do not return raw secret values in repr/serialization. |
| NF-007-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-007-R06 | SHOULD | Expose deterministic behavior for identical validated inputs and document any permitted source of nondeterminism. |

### Acceptance criteria

- Valid case: given valid explicit overrides and approved environment/config sources, the function returns typed configuration object with source metadata; secret values remain opaque and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-008 `validate_config()`

**Lifecycle:** `connection`  
**Purpose:** Validates required settings, precedence, bounds, conflicts, and supported options without exposing secrets.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-008-R01 | MUST | The implementation MUST validate required settings, precedence, bounds, conflicts, and supported options without exposing secrets. |
| NF-008-R02 | MUST | Accept a typed request containing typed configuration object; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-008-R03 | MUST | Return validation result with bounded errors and warnings inside the standard structured result envelope defined by OPS-B-007. |
| NF-008-R04 | MUST | Validate URI scheme, database, numeric bounds, encryption/trust combinations, retry policy, and missing credentials; report all independent validation errors in one pass. |
| NF-008-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-008-R06 | SHOULD | Expose deterministic behavior for identical validated inputs and document any permitted source of nondeterminism. |

### Acceptance criteria

- Valid case: given valid typed configuration object, the function returns validation result with bounded errors and warnings and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-009 `create_client()`

**Lifecycle:** `connection`  
**Purpose:** Creates a governed client using the official Neo4j driver.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-009-R01 | MUST | The implementation MUST create a governed client using the official Neo4j driver. |
| NF-009-R02 | MUST | Accept a typed request containing validated configuration and driver policy; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-009-R03 | MUST | Return governed client/driver handle and client metadata inside the standard structured result envelope defined by OPS-B-007. |
| NF-009-R04 | MUST | Create no network session during construction unless explicitly documented; configure encrypted transport and pool/time limits from validated configuration. |
| NF-009-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-009-R06 | SHOULD | Expose deterministic behavior for identical validated inputs and document any permitted source of nondeterminism. |

### Acceptance criteria

- Valid case: given valid validated configuration and driver policy, the function returns governed client/driver handle and client metadata and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-010 `resolve_target()`

**Lifecycle:** `connection`  
**Purpose:** Resolves and fingerprints the server, database, access mode, and operation target.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-010-R01 | MUST | The implementation MUST resolve and fingerprints the server, database, access mode, and operation target. |
| NF-010-R02 | MUST | Accept a typed request containing client, requested database, access mode, and operation identity; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-010-R03 | MUST | Return resolved server/database/access target and stable fingerprint inside the standard structured result envelope defined by OPS-B-007. |
| NF-010-R04 | MUST | Fingerprint normalized server identity, database, access mode, and operation scope; never include credentials in the fingerprint material. |
| NF-010-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-010-R06 | SHOULD | Expose deterministic behavior for identical validated inputs and document any permitted source of nondeterminism. |

### Acceptance criteria

- Valid case: given valid client, requested database, access mode, and operation identity, the function returns resolved server/database/access target and stable fingerprint and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-011 `verify_connectivity()`

**Lifecycle:** `connection`  
**Purpose:** Tests reachability, authentication, database availability, and read permissions without mutation.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-011-R01 | MUST | The implementation MUST test reachability, authentication, database availability, and read permissions without mutation. |
| NF-011-R02 | MUST | Accept a typed request containing client and resolved target; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-011-R03 | MUST | Return component connectivity checks and read-permission result inside the standard structured result envelope defined by OPS-B-007. |
| NF-011-R04 | MUST | Perform only driver verification and bounded read probes such as RETURN 1; distinguish reachability, authentication, database, and authorization failures. |
| NF-011-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-011-R06 | MUST | Run with read access and demonstrate in integration testing that the operation creates, updates, and deletes zero graph records. |

### Acceptance criteria

- Valid case: given valid client and resolved target, the function returns component connectivity checks and read-permission result and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Mutation guard: before/after graph counts and driver summary prove zero created, updated, or deleted records.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-012 `close_client()`

**Lifecycle:** `verification_closeout`  
**Purpose:** Closes sessions, connection pools, and driver resources safely.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-012-R01 | MUST | The implementation MUST close sessions, connection pools, and driver resources safely. |
| NF-012-R02 | MUST | Accept a typed request containing client/driver handle; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-012-R03 | MUST | Return close status; repeated close remains safe inside the standard structured result envelope defined by OPS-B-007. |
| NF-012-R04 | MUST | Closing an already-closed client must succeed without network mutation or exception leakage. |
| NF-012-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-012-R06 | MUST | Define an idempotency key or terminal-state rule so an identical safe replay does not duplicate durable state. |

### Acceptance criteria

- Valid case: given valid client/driver handle, the function returns close status; repeated close remains safe and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Replay case: two identical authorized calls produce one durable effect and report the second call as existing/matched/no-op as appropriate.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-017 `validate_input_contract()`

**Lifecycle:** `preflight_validation`  
**Purpose:** Validates headers, required fields, identifiers, target kinds, types, sizes, and references before mutation.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-017-R01 | MUST | The implementation MUST validate headers, required fields, identifiers, target kinds, types, sizes, and references before mutation. |
| NF-017-R02 | MUST | Accept a typed request containing input contract and candidate headers/records/references; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-017-R03 | MUST | Return field-level validation errors, warnings, and accepted record count inside the standard structured result envelope defined by OPS-B-007. |
| NF-017-R04 | MUST | Validate before opening a write transaction; cap collected errors and report the omitted-error count. |
| NF-017-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-017-R06 | SHOULD | Expose deterministic behavior for identical validated inputs and document any permitted source of nondeterminism. |

### Acceptance criteria

- Valid case: given valid input contract and candidate headers/records/references, the function returns field-level validation errors, warnings, and accepted record count and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-018 `validate_operation()`

**Lifecycle:** `preflight_validation`  
**Purpose:** Validates operation identity, parameters, access mode, bounds, query trust, and dynamic identifiers.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-018-R01 | MUST | The implementation MUST validate operation identity, parameters, access mode, bounds, query trust, and dynamic identifiers. |
| NF-018-R02 | MUST | Accept a typed request containing registered operation, parameters, target, and requested access mode; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-018-R03 | MUST | Return validated executable request or policy denial inside the standard structured result envelope defined by OPS-B-007. |
| NF-018-R04 | MUST | Reject unregistered Cypher, undeclared parameters, access-mode escalation, unbounded results, and untrusted dynamic identifiers. |
| NF-018-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-018-R06 | SHOULD | Expose deterministic behavior for identical validated inputs and document any permitted source of nondeterminism. |

### Acceptance criteria

- Valid case: given valid registered operation, parameters, target, and requested access mode, the function returns validated executable request or policy denial and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-019 `inspect_graph_capabilities()`

**Lifecycle:** `preflight_validation`  
**Purpose:** Reports Neo4j, Cypher, vector-index, APOC, and GDS capabilities without assuming availability.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-019-R01 | MUST | The implementation MUST report Neo4j, Cypher, vector-index, APOC, and GDS capabilities without assuming availability. |
| NF-019-R02 | MUST | Accept a typed request containing client and resolved target; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-019-R03 | MUST | Return versioned capability matrix with available/unsupported/unknown states inside the standard structured result envelope defined by OPS-B-007. |
| NF-019-R04 | MUST | Treat APOC, GDS, and vector support as optional capabilities; absence must not break baseline driver operations. |
| NF-019-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-019-R06 | MUST | Run with read access and demonstrate in integration testing that the operation creates, updates, and deletes zero graph records. |

### Acceptance criteria

- Valid case: given valid client and resolved target, the function returns versioned capability matrix with available/unsupported/unknown states and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Mutation guard: before/after graph counts and driver summary prove zero created, updated, or deleted records.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-020 `inspect_schema()`

**Lifecycle:** `preflight_validation`  
**Purpose:** Lists constraints and indexes, including types, properties, configuration, and operational state.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-020-R01 | MUST | The implementation MUST list constraints and indexes, including types, properties, configuration, and operational state. |
| NF-020-R02 | MUST | Accept a typed request containing client and explicit database; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-020-R03 | MUST | Return normalized constraints and indexes with state and configuration inside the standard structured result envelope defined by OPS-B-007. |
| NF-020-R04 | MUST | Use supported SHOW commands and normalize version differences; schema inspection is read-only. |
| NF-020-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-020-R06 | MUST | Run with read access and demonstrate in integration testing that the operation creates, updates, and deletes zero graph records. |

### Acceptance criteria

- Valid case: given valid client and explicit database, the function returns normalized constraints and indexes with state and configuration and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Mutation guard: before/after graph counts and driver summary prove zero created, updated, or deleted records.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-021 `validate_schema_plan()`

**Lifecycle:** `preflight_validation`  
**Purpose:** Checks a consumer schema plan for conflicts, unsafe scope, compatibility, and identity alignment.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-021-R01 | MUST | The implementation MUST check a consumer schema plan for conflicts, unsafe scope, compatibility, and identity alignment. |
| NF-021-R02 | MUST | Accept a typed request containing consumer-owned schema plan, current schema, and identity policy; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-021-R03 | MUST | Return compatible actions, conflicts, warnings, and denial reasons inside the standard structured result envelope defined by OPS-B-007. |
| NF-021-R04 | MUST | The adapter validates but does not invent labels, properties, relationship types, uniqueness keys, or migration semantics. |
| NF-021-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-021-R06 | SHOULD | Expose deterministic behavior for identical validated inputs and document any permitted source of nondeterminism. |

### Acceptance criteria

- Valid case: given valid consumer-owned schema plan, current schema, and identity policy, the function returns compatible actions, conflicts, warnings, and denial reasons and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-022 `explain_operation()`

**Lifecycle:** `preflight_validation`  
**Purpose:** Produces the execution plan for a registered operation without performing its data-changing behavior.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-022-R01 | MUST | The implementation MUST produce the execution plan for a registered operation without performing its data-changing behavior. |
| NF-022-R02 | MUST | Accept a typed request containing validated registered operation and representative bounded parameters; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-022-R03 | MUST | Return EXPLAIN plan summary and notifications; no data mutation inside the standard structured result envelope defined by OPS-B-007. |
| NF-022-R04 | MUST | Use EXPLAIN, never PROFILE, for a potentially modifying operation; redact parameter values from returned plan evidence. |
| NF-022-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-022-R06 | MUST | Run with read access and demonstrate in integration testing that the operation creates, updates, and deletes zero graph records. |

### Acceptance criteria

- Valid case: given valid validated registered operation and representative bounded parameters, the function returns EXPLAIN plan summary and notifications; no data mutation and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Mutation guard: before/after graph counts and driver summary prove zero created, updated, or deleted records.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-023 `preview_destructive_operation()`

**Lifecycle:** `preflight_validation`  
**Purpose:** Reports the exact target, affected scope, expected impact, prerequisites, and recovery requirements.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-023-R01 | MUST | The implementation MUST report the exact target, affected scope, expected impact, prerequisites, and recovery requirements. |
| NF-023-R02 | MUST | Accept a typed request containing registered destructive operation, exact parameters, target, and recovery metadata; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-023-R03 | MUST | Return preview fingerprint, bounded scope/count estimate, prerequisites, and recovery requirements inside the standard structured result envelope defined by OPS-B-007. |
| NF-023-R04 | MUST | Bind the preview to operation version, target fingerprint, normalized parameters, scope, and recovery point so later authorization cannot be reused for a changed request. |
| NF-023-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-023-R06 | MUST | Run with read access and demonstrate in integration testing that the operation creates, updates, and deletes zero graph records. |

### Acceptance criteria

- Valid case: given valid registered destructive operation, exact parameters, target, and recovery metadata, the function returns preview fingerprint, bounded scope/count estimate, prerequisites, and recovery requirements and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Mutation guard: before/after graph counts and driver summary prove zero created, updated, or deleted records.
- Safety case: missing, expired, reused, or mismatched authorization prevents execution and changes zero records.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Architecture decision required for authorization issuer, recovery-point evidence, expiry, and approval retention.

## NF-024 `apply_schema_plan()`

**Lifecycle:** `run_initialization`  
**Purpose:** Applies an authorized, caller-owned, idempotent constraint and index plan.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-024-R01 | MUST | The implementation MUST apply an authorized, caller-owned, idempotent constraint and index plan. |
| NF-024-R02 | MUST | Accept a typed request containing authorized validated schema plan; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-024-R03 | MUST | Return per-item created/existing/failed status and resulting schema snapshot inside the standard structured result envelope defined by OPS-B-007. |
| NF-024-R04 | MUST | Apply only the caller-owned plan items; use IF NOT EXISTS where supported and verify final ONLINE/equivalent state within a bounded wait. |
| NF-024-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-024-R06 | MUST | Define an idempotency key or terminal-state rule so an identical safe replay does not duplicate durable state. |

### Acceptance criteria

- Valid case: given valid authorized validated schema plan, the function returns per-item created/existing/failed status and resulting schema snapshot and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Replay case: two identical authorized calls produce one durable effect and report the second call as existing/matched/no-op as appropriate.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-025 `begin_run()`

**Lifecycle:** `run_initialization`  
**Purpose:** Creates an operation-run record with source, context, configuration hash, and correlation identifiers.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-025-R01 | MUST | The implementation MUST create an operation-run record with source, context, configuration hash, and correlation identifiers. |
| NF-025-R02 | MUST | Accept a typed request containing operation/source identity, target fingerprint, config hash, and correlation context; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-025-R03 | MUST | Return durable run ID and initialized run record inside the standard structured result envelope defined by OPS-B-007. |
| NF-025-R04 | MUST | Create the run record before execution and prevent duplicate active runs for the same caller-supplied idempotency key. |
| NF-025-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-025-R06 | MUST | Define an idempotency key or terminal-state rule so an identical safe replay does not duplicate durable state. |

### Acceptance criteria

- Valid case: given valid operation/source identity, target fingerprint, config hash, and correlation context, the function returns durable run ID and initialized run record and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Replay case: two identical authorized calls produce one durable effect and report the second call as existing/matched/no-op as appropriate.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Decide whether run-state records live in Neo4j, an external store, or a pluggable repository before implementation.

## NF-026 `begin_step()`

**Lifecycle:** `run_initialization`  
**Purpose:** Starts a named run step and records its sequence, expected behavior, and initial status.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-026-R01 | MUST | The implementation MUST start a named run step and records its sequence, expected behavior, and initial status. |
| NF-026-R02 | MUST | Accept a typed request containing run ID, step name/sequence, expected behavior, and operation version; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-026-R03 | MUST | Return durable step ID and started state inside the standard structured result envelope defined by OPS-B-007. |
| NF-026-R04 | MUST | Enforce unique step sequence/name within a run and an allowed run-state transition. |
| NF-026-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-026-R06 | MUST | Define an idempotency key or terminal-state rule so an identical safe replay does not duplicate durable state. |

### Acceptance criteria

- Valid case: given valid run ID, step name/sequence, expected behavior, and operation version, the function returns durable step ID and started state and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Replay case: two identical authorized calls produce one durable effect and report the second call as existing/matched/no-op as appropriate.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Decide whether run-state records live in Neo4j, an external store, or a pluggable repository before implementation.

## NF-029 `stage_import_file()`

**Lifecycle:** `source_staging`  
**Purpose:** Resolves or stages a server-accessible import file and records its fingerprint and trusted location.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-029-R01 | MUST | The implementation MUST resolve or stages a server-accessible import file and records its fingerprint and trusted location. |
| NF-029-R02 | MUST | Accept a typed request containing approved local/server source reference and staging policy; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-029-R03 | MUST | Return trusted server-accessible path, fingerprint, size, and staging record inside the standard structured result envelope defined by OPS-B-007. |
| NF-029-R04 | MUST | Allow only configured import roots; prevent path traversal; fingerprint bytes and record size before execution. |
| NF-029-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-029-R06 | SHOULD | Expose deterministic behavior for identical validated inputs and document any permitted source of nondeterminism. |

### Acceptance criteria

- Valid case: given valid approved local/server source reference and staging policy, the function returns trusted server-accessible path, fingerprint, size, and staging record and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Consumer must set file/batch limits and retention; the adapter supplies enforcement and reporting only.

## NF-033 `execute_read()`

**Lifecycle:** `source_staging`  
**Purpose:** Executes a registered read operation against an explicit database with time and result bounds.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-033-R01 | MUST | The implementation MUST execute a registered read operation against an explicit database with time and result bounds. |
| NF-033-R02 | MUST | Accept a typed request containing validated read request, explicit database, parameters, timeout, and result bound; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-033-R03 | MUST | Return bounded records/summary plus structured execution result inside the standard structured result envelope defined by OPS-B-007. |
| NF-033-R04 | MUST | Stream or page results and stop at the configured record/byte limit; cancellation must release the session. |
| NF-033-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-033-R06 | MUST | Run with read access and demonstrate in integration testing that the operation creates, updates, and deletes zero graph records. |

### Acceptance criteria

- Valid case: given valid validated read request, explicit database, parameters, timeout, and result bound, the function returns bounded records/summary plus structured execution result and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Mutation guard: before/after graph counts and driver summary prove zero created, updated, or deleted records.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-034 `execute_write()`

**Lifecycle:** `source_staging`  
**Purpose:** Executes an authorized registered write operation with explicit transaction and reporting behavior.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-034-R01 | MUST | The implementation MUST execute an authorized registered write operation with explicit transaction and reporting behavior. |
| NF-034-R02 | MUST | Accept a typed request containing authorized validated write request and transaction policy; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-034-R03 | MUST | Return write summary, counters, bookmarks, and structured execution result inside the standard structured result envelope defined by OPS-B-007. |
| NF-034-R04 | MUST | Run in one explicit managed transaction and return committed/rolled_back/uncertain; do not claim committed solely because records were consumed. |
| NF-034-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-034-R06 | SHOULD | Expose deterministic behavior for identical validated inputs and document any permitted source of nondeterminism. |

### Acceptance criteria

- Valid case: given valid authorized validated write request and transaction policy, the function returns write summary, counters, bookmarks, and structured execution result and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-035 `execute_transaction()`

**Lifecycle:** `source_staging`  
**Purpose:** Executes multiple registered operations as one explicit atomic transaction.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-035-R01 | MUST | The implementation MUST execute multiple registered operations as one explicit atomic transaction. |
| NF-035-R02 | MUST | Accept a typed request containing ordered registered operations, parameters, and one transaction policy; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-035-R03 | MUST | Return atomic composite result or rolled-back failure inside the standard structured result envelope defined by OPS-B-007. |
| NF-035-R04 | MUST | All component operations must target the same database and be write-compatible; any failure rolls back the complete unit. |
| NF-035-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-035-R06 | SHOULD | Expose deterministic behavior for identical validated inputs and document any permitted source of nondeterminism. |

### Acceptance criteria

- Valid case: given valid ordered registered operations, parameters, and one transaction policy, the function returns atomic composite result or rolled-back failure and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-036 `execute_batch()`

**Lifecycle:** `source_staging`  
**Purpose:** Processes bounded input using an atomic or checkpointed batch policy.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-036-R01 | MUST | The implementation MUST process bounded input using an atomic or checkpointed batch policy. |
| NF-036-R02 | MUST | Accept a typed request containing bounded records/partitions, batch policy, idempotency key, and checkpoint policy; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-036-R03 | MUST | Return batch results, aggregate counters, checkpoint, and safe restart position inside the standard structured result envelope defined by OPS-B-007. |
| NF-036-R04 | MUST | Make atomic versus checkpointed behavior explicit. For checkpointed mode, commit and record progress only at defined batch boundaries. |
| NF-036-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-036-R06 | MUST | Define an idempotency key or terminal-state rule so an identical safe replay does not duplicate durable state. |

### Acceptance criteria

- Valid case: given valid bounded records/partitions, batch policy, idempotency key, and checkpoint policy, the function returns batch results, aggregate counters, checkpoint, and safe restart position and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Replay case: two identical authorized calls produce one durable effect and report the second call as existing/matched/no-op as appropriate.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Consumer must set file/batch limits and retention; the adapter supplies enforcement and reporting only.

## NF-037 `record_checkpoint()`

**Lifecycle:** `source_staging`  
**Purpose:** Records durable progress, counts, and the safe restart position for a checkpointed operation.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-037-R01 | MUST | The implementation MUST record durable progress, counts, and the safe restart position for a checkpointed operation. |
| NF-037-R02 | MUST | Accept a typed request containing run/step IDs, source fingerprint, position token, counts, and idempotency context; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-037-R03 | MUST | Return durable accepted checkpoint with monotonic sequence inside the standard structured result envelope defined by OPS-B-007. |
| NF-037-R04 | MUST | Accept only a checkpoint later than the current checkpoint and bind it to source, target, operation version, and idempotency policy. |
| NF-037-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-037-R06 | MUST | Define an idempotency key or terminal-state rule so an identical safe replay does not duplicate durable state. |

### Acceptance criteria

- Valid case: given valid run/step IDs, source fingerprint, position token, counts, and idempotency context, the function returns durable accepted checkpoint with monotonic sequence and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Replay case: two identical authorized calls produce one durable effect and report the second call as existing/matched/no-op as appropriate.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Decide whether run-state records live in Neo4j, an external store, or a pluggable repository before implementation.

## NF-050 `profile_read_operation()`

**Lifecycle:** `verification_closeout`  
**Purpose:** Executes an authorized read operation with profiling and returns bounded performance evidence.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-050-R01 | MUST | The implementation MUST execute an authorized read operation with profiling and returns bounded performance evidence. |
| NF-050-R02 | MUST | Accept a typed request containing authorized bounded read operation and profiling limits; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-050-R03 | MUST | Return PROFILE evidence, plan metrics, notifications, and bounded result summary inside the standard structured result envelope defined by OPS-B-007. |
| NF-050-R04 | MUST | Permit profiling only for registered read operations; enforce lower limits than normal execution and warn about PROFILE execution cost. |
| NF-050-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-050-R06 | MUST | Run with read access and demonstrate in integration testing that the operation creates, updates, and deletes zero graph records. |

### Acceptance criteria

- Valid case: given valid authorized bounded read operation and profiling limits, the function returns PROFILE evidence, plan metrics, notifications, and bounded result summary and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Mutation guard: before/after graph counts and driver summary prove zero created, updated, or deleted records.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-052 `reconcile_counts()`

**Lifecycle:** `verification_closeout`  
**Purpose:** Compares expected, processed, created, matched, updated, skipped, failed, and realized counts.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-052-R01 | MUST | The implementation MUST compare expected, processed, created, matched, updated, skipped, failed, and realized counts. |
| NF-052-R02 | MUST | Accept a typed request containing expected and observed counter sets plus reconciliation policy; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-052-R03 | MUST | Return pass/fail reconciliation with named variances inside the standard structured result envelope defined by OPS-B-007. |
| NF-052-R04 | MUST | Use named formulas and tolerances; default to exact equality for created+matched/skipped/failed versus processed unless the contract states otherwise. |
| NF-052-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-052-R06 | SHOULD | Expose deterministic behavior for identical validated inputs and document any permitted source of nondeterminism. |

### Acceptance criteria

- Valid case: given valid expected and observed counter sets plus reconciliation policy, the function returns pass/fail reconciliation with named variances and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-053 `complete_step()`

**Lifecycle:** `verification_closeout`  
**Purpose:** Finalizes a run step with counts, timing, warnings, and verification evidence.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-053-R01 | MUST | The implementation MUST finalize a run step with counts, timing, warnings, and verification evidence. |
| NF-053-R02 | MUST | Accept a typed request containing step ID, terminal counters, timing, warnings, and evidence references; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-053-R03 | MUST | Return terminal step record; completion is idempotent inside the standard structured result envelope defined by OPS-B-007. |
| NF-053-R04 | MUST | Permit transition to complete only from started/running and only when required reconciliation evidence exists. |
| NF-053-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-053-R06 | MUST | Define an idempotency key or terminal-state rule so an identical safe replay does not duplicate durable state. |

### Acceptance criteria

- Valid case: given valid step ID, terminal counters, timing, warnings, and evidence references, the function returns terminal step record; completion is idempotent and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Replay case: two identical authorized calls produce one durable effect and report the second call as existing/matched/no-op as appropriate.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Decide whether run-state records live in Neo4j, an external store, or a pluggable repository before implementation.

## NF-054 `complete_run()`

**Lifecycle:** `verification_closeout`  
**Purpose:** Marks a complete operation run successful after required reconciliation passes.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-054-R01 | MUST | The implementation MUST mark a complete operation run successful after required reconciliation passes. |
| NF-054-R02 | MUST | Accept a typed request containing run ID and required completed/reconciled steps; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-054-R03 | MUST | Return successful terminal run record and final report reference inside the standard structured result envelope defined by OPS-B-007. |
| NF-054-R04 | MUST | Refuse success if any required step is failed, incomplete, uncertain, or unreconciled. |
| NF-054-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-054-R06 | MUST | Define an idempotency key or terminal-state rule so an identical safe replay does not duplicate durable state. |

### Acceptance criteria

- Valid case: given valid run ID and required completed/reconciled steps, the function returns successful terminal run record and final report reference and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Replay case: two identical authorized calls produce one durable effect and report the second call as existing/matched/no-op as appropriate.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Decide whether run-state records live in Neo4j, an external store, or a pluggable repository before implementation.

## NF-055 `redact_error()`

**Lifecycle:** `verification_closeout`  
**Purpose:** Converts internal exceptions into bounded, secret-safe error information.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-055-R01 | MUST | The implementation MUST convert internal exceptions into bounded, secret-safe error information. |
| NF-055-R02 | MUST | Accept a typed request containing exception plus allowlisted diagnostic context; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-055-R03 | MUST | Return stable public error code, safe message, classification, retryability, and correlation ID inside the standard structured result envelope defined by OPS-B-007. |
| NF-055-R04 | MUST | Map known driver and policy failures to stable codes; unknown exceptions become INTERNAL_ERROR without stack, query text, or sensitive values in the public result. |
| NF-055-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-055-R06 | SHOULD | Expose deterministic behavior for identical validated inputs and document any permitted source of nondeterminism. |

### Acceptance criteria

- Valid case: given valid exception plus allowlisted diagnostic context, the function returns stable public error code, safe message, classification, retryability, and correlation ID and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-056 `build_operation_report()`

**Lifecycle:** `verification_closeout`  
**Purpose:** Produces a structured report containing target, operation, timing, attempts, counters, outcome, and recovery guidance.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-056-R01 | MUST | The implementation MUST produce a structured report containing target, operation, timing, attempts, counters, outcome, and recovery guidance. |
| NF-056-R02 | MUST | Accept a typed request containing run/operation evidence, target, timing, attempts, counters, errors, and recovery state; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-056-R03 | MUST | Return versioned serializable operation report inside the standard structured result envelope defined by OPS-B-007. |
| NF-056-R04 | MUST | Use a versioned JSON-compatible schema and deterministic field names; reports must be useful without exposing raw Cypher parameters. |
| NF-056-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-056-R06 | SHOULD | Expose deterministic behavior for identical validated inputs and document any permitted source of nondeterminism. |

### Acceptance criteria

- Valid case: given valid run/operation evidence, target, timing, attempts, counters, errors, and recovery state, the function returns versioned serializable operation report and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Confirm concrete request/result schemas and configured numeric defaults during implementation planning.

## NF-058 `authorize_destructive_operation()`

**Lifecycle:** `recovery_resume`  
**Purpose:** Validates time-bound authority tied to the resolved target, operation, scope, and recovery point.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-058-R01 | MUST | The implementation MUST validate time-bound authority tied to the resolved target, operation, scope, and recovery point. |
| NF-058-R02 | MUST | Accept a typed request containing actor/authority evidence, preview fingerprint, target, scope, expiry, and recovery point; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-058-R03 | MUST | Return single-purpose authorization token/record or denial inside the standard structured result envelope defined by OPS-B-007. |
| NF-058-R04 | MUST | Authorization expires, is non-transferable, and is valid for exactly one preview fingerprint and target; authorization creation does not execute the action. |
| NF-058-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-058-R06 | MUST | Enforce the destructive-operation safeguards in OPS-B-009 and return a policy denial when any prerequisite is absent or stale. |

### Acceptance criteria

- Valid case: given valid actor/authority evidence, preview fingerprint, target, scope, expiry, and recovery point, the function returns single-purpose authorization token/record or denial and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Safety case: missing, expired, reused, or mismatched authorization prevents execution and changes zero records.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Architecture decision required for authorization issuer, recovery-point evidence, expiry, and approval retention.

## NF-059 `execute_destructive_operation()`

**Lifecycle:** `recovery_resume`  
**Purpose:** Executes an approved bounded destructive operation and verifies its resulting state.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-059-R01 | MUST | The implementation MUST execute an approved bounded destructive operation and verifies its resulting state. |
| NF-059-R02 | MUST | Accept a typed request containing validated destructive request, matching live authorization, and recovery point; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-059-R03 | MUST | Return verified deletion/change counts, post-state evidence, and report inside the standard structured result envelope defined by OPS-B-007. |
| NF-059-R04 | MUST | Re-resolve target and recompute the preview fingerprint immediately before execution; reject any mismatch and verify the resulting graph state. |
| NF-059-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-059-R06 | MUST | Enforce the destructive-operation safeguards in OPS-B-009 and return a policy denial when any prerequisite is absent or stale. |

### Acceptance criteria

- Valid case: given valid validated destructive request, matching live authorization, and recovery point, the function returns verified deletion/change counts, post-state evidence, and report and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Safety case: missing, expired, reused, or mismatched authorization prevents execution and changes zero records.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Architecture decision required for authorization issuer, recovery-point evidence, expiry, and approval retention.

## NF-060 `fail_step()`

**Lifecycle:** `recovery_resume`  
**Purpose:** Records a sanitized failure, retry classification, last checkpoint, and recovery guidance.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-060-R01 | MUST | The implementation MUST record a sanitized failure, retry classification, last checkpoint, and recovery guidance. |
| NF-060-R02 | MUST | Accept a typed request containing run/step ID, exception, retry classification, checkpoint, and recovery context; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-060-R03 | MUST | Return failed step record with sanitized error and next safe action inside the standard structured result envelope defined by OPS-B-007. |
| NF-060-R04 | MUST | Failure recording must not overwrite the original checkpoint or imply rollback when commit state is uncertain. |
| NF-060-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-060-R06 | MUST | Define an idempotency key or terminal-state rule so an identical safe replay does not duplicate durable state. |

### Acceptance criteria

- Valid case: given valid run/step ID, exception, retry classification, checkpoint, and recovery context, the function returns failed step record with sanitized error and next safe action and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Replay case: two identical authorized calls produce one durable effect and report the second call as existing/matched/no-op as appropriate.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Decide whether run-state records live in Neo4j, an external store, or a pluggable repository before implementation.

## NF-061 `resume_run()`

**Lifecycle:** `recovery_resume`  
**Purpose:** Validates and resumes an interrupted run from an accepted checkpoint under its idempotency policy.

### Requirements

| Requirement ID | Level | Normative statement |
|---|---|---|
| NF-061-R01 | MUST | The implementation MUST validate and resumes an interrupted run from an accepted checkpoint under its idempotency policy. |
| NF-061-R02 | MUST | Accept a typed request containing failed/interrupted run, accepted checkpoint, unchanged source/target/contract fingerprints, and idempotency policy; reject missing, unknown, malformed, or out-of-bound values before performing its primary action. |
| NF-061-R03 | MUST | Return resumed run/step context and continuation result inside the standard structured result envelope defined by OPS-B-007. |
| NF-061-R04 | MUST | Resume only when contract, source, target, and checkpoint fingerprints still match; otherwise require a new run or explicit recovery decision. |
| NF-061-R05 | MUST | Emit one correlation-safe completion or failure event and preserve operation version, target/database context, timing, attempts, outcome, counters, and warnings without secret-bearing values. |
| NF-061-R06 | MUST | Define an idempotency key or terminal-state rule so an identical safe replay does not duplicate durable state. |

### Acceptance criteria

- Valid case: given valid failed/interrupted run, accepted checkpoint, unchanged source/target/contract fingerprints, and idempotency policy, the function returns resumed run/step context and continuation result and a successful structured envelope.
- Invalid case: malformed or unauthorized input is rejected before the primary action; the public error is typed and secret-safe.
- Failure case: injected driver/transaction failure produces the documented rollback or uncertain state and actionable recovery guidance.
- Audit case: correlation ID, operation version, target/database, timing, attempts, counters, and outcome can be reconciled from the report.
- Replay case: two identical authorized calls produce one durable effect and report the second call as existing/matched/no-op as appropriate.

### Ownership and open decisions

Consumer must supply domain schema/query assets and approve any business-specific bounds. Decide whether run-state records live in Neo4j, an external store, or a pluggable repository before implementation.
