# Neo4j Operations Repository Instructions

## Purpose and status

This repository incubates a reusable, safe, consistent, and auditable Neo4j operations capability. The project name and installable skill are `neo4j-operations`; the Python package is `neo4j_operations`. Incubation must prove domain-neutral reuse before the project is treated as stable.

## Repository boundary

Only `Network-Centric-LLC/neo4j-operations` may be modified. Related and consuming repositories are read-only evidence sources unless the user gives separate, repository-specific authorization. Record required consumer changes here as external dependencies; do not make them elsewhere.

Work only on explicitly approved issues, issue groups, or development cycles. Do not begin work blocked by unresolved architectural decisions or broaden an approved scope for convenience.

## Architectural boundaries

- The operations skill guides governed Neo4j workflows and safety decisions.
- The shared Python adapter owns configuration, driver lifecycle, diagnostics, named query execution, transactions, retries, timeouts, and structured operation reporting.
- The official Neo4j driver provides connectivity and database execution.
- Consuming applications own domain schemas, entities, relationships, mappings, algorithms, and business rules.

Do not add application-specific schemas, ArchiMate mappings, market-intelligence entities, content-processing behavior, or other consumer semantics to the skill or adapter.

## Safety and operational requirements

- Never embed, log, echo, or commit credentials. Redact secrets from configuration representations, errors, and reports.
- Use parameterized Cypher. Dynamic identifiers require a trusted template or an explicitly controlled allowlist.
- Select the database explicitly and default to read-only behavior when write authority is unclear.
- Destructive operations require exact target resolution, explicit authorization, bounded scope, dry-run or preview where feasible, and documented backup, recovery, and audit evidence. Never provide an unbounded deletion default.
- Define transaction boundaries deliberately. Writes must have documented atomicity or compensating recovery behavior.
- Bound timeouts and retries; retry only eligible transient failures and report attempts.
- Design loaders for idempotent reruns with stable identity rules and verifiable outcomes.
- Return structured, secret-safe results containing the operation identity, database, status, timing, counters, and recovery-relevant failure details.

## Testing and delivery

- Add unit, contract, failure-path, and security-focused tests appropriate to each change.
- Exercise database behavior against an isolated, disposable, version-pinned Neo4j environment with health checks and reliable cleanup. Do not depend on persistent developer data.
- Before committing, run the applicable formatter, linter, type checker, security checks, and tests; report commands, results, omissions, and residual risks.
- Keep commits and pull requests scoped to the approved issue. Link the pull request to that issue and document changed files, verification evidence, migration impact, and external dependencies.
- Do not mark an issue complete merely because code was written. Completion requires verified acceptance criteria, passing required checks, merged implementation or an approved non-code outcome, recorded evidence, and explicit closure authority.

