# neo4j-operations

This repository incubates a reusable, safe, consistent, and auditable Neo4j
operations skill and shared Python adapter. The project is in architecture and
requirements development; an executable Python package and test suite have not
yet been implemented.

## Disposable Neo4j verification

The approved local execution approach uses Testcontainers with Docker Desktop's
WSL 2 backend. A separate Ubuntu WSL distribution, Windows Java installation,
Neo4j Desktop installation, fixed host port, persistent volume, or persistent
Neo4j server is not required.

A local readiness check on 2026-07-30 verified:

- WSL 2 kernel execution through Docker Desktop;
- a responsive Linux Docker engine; and
- successful image pull and disposable container execution with
  `docker run --rm hello-world`.

This confirms local container capability only. It does not establish CI
availability or approve the supported Python, Neo4j server, Neo4j driver,
pytest, and Testcontainers compatibility tuple. Those remain governed by
[issue #3](https://github.com/Network-Centric-LLC/neo4j-operations/issues/3).
Harness implementation remains owned by
[issue #21](https://github.com/Network-Centric-LLC/neo4j-operations/issues/21)
and gated by its recorded dependencies.

See the
[test harness implementation specification](Design%20Documents/Harness/neo4j_operations_test_harness_implementation_specification.md)
and
[readiness decision record](https://github.com/Network-Centric-LLC/neo4j-operations/issues/28).
