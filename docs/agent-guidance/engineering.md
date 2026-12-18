# Engineering

Read with the [repository guidance](../../AGENTS.md). Apply every section relevant to the task. Paths shown in code and commands are relative to the repository root.

## Rust memory safety and soundness review

Apply these checks to changes that involve `unsafe` code, native dependencies
(libSQL, tree-sitter grammars, `memmap2`), platform APIs, concurrency,
filesystem state or callbacks. They add to the memory and resource rules in
CONTRIBUTING.md and do not replace or relax any existing rule.
[docs/MEMORY-SAFETY-AUDIT.md](../MEMORY-SAFETY-AUDIT.md) records the current
inventory and findings (#947). Update it when a change adds, removes or
re-justifies an `unsafe` site.

- **Panic and unwind safety:** Do not assume a safe operation cannot panic.
  While an unsafe invariant holds or state is partially initialized, check
  every `Drop`, `Clone`, comparison, allocation, iterator and callback that
  runs. Unwinding must preserve memory safety and ownership, so use guards or
  rollback where needed. `catch_unwind` is not a substitute for soundness, and
  this rule does not relax any existing restriction on its use.
- **Adversarial trait implementations:** Do not assume a safe implementation
  of `AsRef`, `Borrow`, `Deref`, `Clone`, `Ord` or an iterator trait returns
  stable, consistent or repeatable results, unless that guarantee is
  established. Validate or keep a value before using it as an unchecked index,
  length, pointer or allocation size. A safe API must stay sound when given an
  unusual but safe implementation.
- **OS, process state and FFI:** Do not assume that environment variables,
  signal handlers, file descriptors and handles, paths, mapped memory or other
  process-wide OS state stay unchanged across concurrent activity or native
  calls. At FFI boundaries, check lifetime, ownership, synchronization and the
  platform contract. Library code must not call `std::env::set_var` or
  `remove_var`. Pass a child's environment with `Command::env`. A test that
  mutates the environment needs its own `[[test]]` target. If that target has
  more than one test, it must also hold a lock for the whole duration of the
  change. Call `process::exit` only from the main thread, and never from a
  `Drop` or a thread-local access.
- **Verification and reporting:** For a relevant change, test error and panic
  paths and adversarial inputs. Use supported tools where they apply, such as
  Miri, sanitizers, Clippy and `cargo audit`, and report the actual results
  and limits in the PR. Separate confirmed, reachable defects from speculative
  or non-applicable upstream reports. Do not claim soundness or exploitability
  without evidence.

Background: [Memory Safety Bugs in Rust Standard Library](https://forge-blog.github.io/posts/rust-std-memory-safety/)
(Microsoft FORGE Lab).

## SQL query inventory

Keep [docs/QUERY-REPORT.md](../QUERY-REPORT.md) synchronized with every SQL
query added, changed, moved, or removed in the report's documented scope, in the
same change as the source modification. This includes SQL templates, shared
fragments, dynamic builders, parameter bindings, migrations, triggers, and
database maintenance statements.

Update the affected SQL entries and construction/binding context, source links,
and inventory counts. Add entries for new queries and remove obsolete entries;
keep existing query IDs stable and assign unused IDs to new entries. If query
coverage changes, update the report's scope and limitations. Before finishing,
review the source diff for SQL changes and verify that each is reflected in the
report. Git history records the changes; the report describes the current source.

## Keep beta query debugging available

All beta builds MUST keep the supported query debugging and testing methods
available on demand: CLI tool replay (`tokensave tool`), SQL tracing and
`EXPLAIN QUERY PLAN` through the global `debug_sql` / `debug_sql_explain`
settings (`tokensave config debug-sql`), MCP handler timings
(`tokensave serve --timings`), and sync diagnostics (`tokensave sync --doctor`
and `--verbose`). Do not remove these methods, compile them out of beta builds,
or require a custom binary to use them. Keep SQL debugging off by default and
preserve runtime activation through global settings; restart existing MCP
servers after changing those settings.

Keep the regression tests and documented reproduction commands usable as beta
evolves. Changes to these paths MUST preserve parameter redaction, bounded
diagnostic output, unchanged CLI/MCP stdout, and application results when
diagnostics fail. Run the relevant SQL wrapper, settings, and CLI/MCP tests
(`cargo test --lib db::debug_sql::tests`,
`cargo test --lib user_config::tests::sql_debug_`, and
`cargo test --test integration sql_debug_cli_test::`). For real-project
init/sync checks, use a disposable snapshot and private home so the user's
index and global settings are preserved. Maintain the coverage and timing
limitations in [the SQL debugging guide](../USER-GUIDE.md#sql-debugging-beta).
Refs #789; the initial implementation is PR #790, targeting beta only.

## Database channel compatibility

- Creation origin uses SQLite `application_id` (`0` = legacy/unknown,
  `0x54535354` = stable, `0x54534254` = beta); it is independent of
  `user_version` and must never be silently relabeled on migration or open.
- Validate origin and supported schema before write pragmas or migrations.
  Compatibility refusals must bypass crash recovery and forced rebuilds.
- Stable state paths stay unchanged. Prerelease builds use `.tokensave/beta/`
  for project state and the global database. Use `get_tokensave_dir` for
  project paths; global user settings remain shared. See
  [docs/DATABASE-COMPATIBILITY.md](../DATABASE-COMPATIBILITY.md).
