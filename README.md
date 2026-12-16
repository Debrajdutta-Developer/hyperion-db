# Hyperion DB — In-Memory Database Research Prototype

Hyperion DB is an experimental C11 project for exploring database-engine concepts. The current implementation is a small in-memory prototype, not a durable or production-ready relational database.

## Implemented scope

The current source includes:

- In-memory database and table structures.
- A basic leaf-node key/value insertion and lookup path.
- A bounded transaction descriptor array with begin, commit, and abort state changes.
- A simple in-memory log-record array.
- A small command parser for a limited subset of `BEGIN`, `COMMIT`, `ROLLBACK`, `CREATE TABLE`, `INSERT`, and `SELECT`.

These features are educational implementations. They should not be interpreted as full SQL, ACID transactions, or a production storage engine.

## Important limitations

The current implementation does **not** provide:

- Persistent database files or durable write-ahead logging. The `path` argument to `hyp_db_open()` is currently unused.
- Actual ARIES analysis, redo, and undo recovery.
- A complete B+Tree with node splitting, merging, or range scans.
- A lock manager, concurrency control, or deadlock detection.
- A cost-based query optimizer or Volcano iterator execution engine.
- Production-grade SQL parsing, isolation, or crash consistency.

Data is held in process memory and is lost when the process exits. Do not use this prototype to store important data or to make durability or isolation guarantees.

## Build and test

Use the repository Makefile and test sources:

```bash
make all
make test
```

The tests describe the behavior currently exercised by the repository; passing them does not establish production readiness or untested database guarantees.

## Project status

**Status: Educational systems-programming prototype.** Persistence, full indexing, recovery, concurrency, and SQL execution remain future work.

## Technology

- C11
- GCC or Clang
- Make

## Author

**Debraj Dutta — The Ghost**

Systems Programming · Database Internals · C
