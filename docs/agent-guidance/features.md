# Features

Read with the [repository guidance](../../AGENTS.md). Apply every section relevant to the task. Paths shown in code and commands are relative to the repository root.

## Experimental Graphify export (main candidate)

- Optional external-reader validation: `python3 scripts/graphify/run.py --help`.
  Follow `scripts/graphify/README.md` for pinned offline prerequisites and the
  limits of its fixture timings. This command requires the candidate files.

- `tokensave graphify-export` reads one selected indexed source file without
  automatic sync or migrations. Keep its source, field, node, edge, output and
  lock-wait bounds; retain read-only startup and no-clobber publication.
- Run `cargo test --test integration graphify_export_test::` for focused checks.
  See [the pinned contract](../graphify/README.md). This candidate guidance is
  branch-specific until the implementation is merged; do not copy commands to
  branches that lack the implementation.
