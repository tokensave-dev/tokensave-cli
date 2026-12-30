# AGENTS.md

This file provides guidance to the agent when working with code in this repository.

## Task-specific guidance

Before planning or editing, read the files that match the task. For work
that spans multiple rows, read every applicable file. Before editing agent
guidance, inspect all the topic files. All files are local to this checkout.

- [Issue label policy](#organization-wide-github-issue-label-colors) for creating or labeling issues.
- [Documentation](docs/agent-guidance/documentation.md) for Documentation, README, wiki, diagrams, or beta announcements.
- [Engineering](docs/agent-guidance/engineering.md) for Rust design or review, configuration, SQL, database compatibility, or safety.
- [Development](docs/agent-guidance/development.md) for Implementation, local setup, architecture, testing, or diagnosing runtime and CI behavior.
- [Features](docs/agent-guidance/features.md) for Graphify export, periodic integrity checks, or SCIP comparison.
- [Github](docs/agent-guidance/github.md) for Issue, pull request, merge status, or handoff work.

## Assistant-specific entry points

`AGENTS.md` is the entry point for agent guidance. Assistants that do not read
it by default load it through thin pointer files: `CLAUDE.md` (Claude Code,
via `@AGENTS.md`), `GEMINI.md` (Gemini CLI), `.github/copilot-instructions.md`
(GitHub Copilot) and `.cursor/rules/agents.mdc` (Cursor). Keep those files as
pointers only: put guidance in this file or the applicable topic file. Keep the
same pointer files on `main` and `beta`.

## Fork-specific branch workflow

- Create new work branches in the user's fork rather than in the upstream
  repository. This rule applies to every fork. Use a work branch instead of
  working directly on `main`, unless the user explicitly requests a direct
  commit.
- Name branches `<type>/<short-description>`, using the same Conventional
  Commits types as commit messages (for example `feat/dart-annotations`,
  `fix/utf16-sync`, `refactor/resolver-lookup`, `ci/release-workflow`). Keep
  the description descriptive, lowercase, and hyphenated, and do not include
  the number of any issue or pull request associated with the work. Refer to
  issues and pull requests in commit messages and PR descriptions instead.
- Write commit messages and PR titles using
  [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`,
  `fix:`, `docs:`, `ci:`, `refactor:`, `test:`, `chore:`, with an optional
  scope such as `fix(db):`), as described in
  [CONTRIBUTING.md](CONTRIBUTING.md#commit-messages).

## MCP-first command development

Before adding a command or capability, or substantially changing one, you
MUST decide which parts other hosts should be able to use through MCP.
Record the decision in the issue or pull request.

1. Check the shared APIs and existing MCP tools and resources first. A
   report might need only a new view of existing data. For example, share
   the verification result, but keep terminal key bindings in the CLI.
2. Put engine and domain logic in `tokensave-core`. Shared orchestration,
   tools and resources belong in `tokensave-mcp`. Adapters can call shared
   APIs directly. A local command need not start an MCP server. Keep MCP
   independent of the CLI and of individual plugins.
3. For a new MCP tool or resource, document who can invoke or read it,
   what data it can return, what state it can change, and where those limits
   are enforced. Enforce access when the tool is called or the resource is
   read, including when discovery is deferred. Describe the user choices
   required and keep privileged operations under the user's control.
   Consider a resource for data or deferred discovery for a specialized
   tool before expanding the default tool list.
4. Keep functionality in a single adapter only when it is specific to that
   host or unsuitable for MCP. Explain why in the issue or pull request.
   Examples include installing an integration, replacing an executable and
   changing a host's local configuration.

Check the existing MCP work before proposing a new interface.
See [project lifecycle](https://github.com/tokensave-dev/tokensave-mcp/issues/40),
[verification](https://github.com/tokensave-dev/tokensave-mcp/issues/41),
[cost reports](https://github.com/tokensave-dev/tokensave-mcp/issues/42),
[branches](https://github.com/tokensave-dev/tokensave-mcp/issues/43),
[resources](https://github.com/tokensave-dev/tokensave-mcp/issues/44),
[knowledge bundles](https://github.com/tokensave-dev/tokensave-mcp/issues/45)
and [SCIP comparison](https://github.com/tokensave-dev/tokensave-mcp/issues/46).

## Keeping agent guidance current

Treat `AGENTS.md` on the original repository's `main` branch
(`aovestdipaperino/tokensave`) as the baseline for shared repository guidance.
Before changing this file or preparing a branch for merge, compare it with the
latest upstream `main` version and incorporate missing shared instructions.
Preserve branch-specific instructions and intentional differences; do not
blindly replace the file. If upstream cannot be checked, disclose that limit.

Update this file in the same change whenever build/test commands, architecture,
tooling, contributor policies, or release workflows make its guidance outdated.
Keep shared rules synchronized between `main` and `beta`, and verify the
instructions against the affected branch's files before committing. Report any
remaining differences and why they are needed in the handoff.

## Keep beta executable identity on beta

The executable-identity changes in [PR #802](https://github.com/aovestdipaperino/tokensave/pull/802)
(Refs #801) MUST remain exclusively on `beta`. Merge that PR only into `beta`;
do not backport, cherry-pick, or otherwise propagate these changes to `main`
or any other branch.

This restriction includes the beta executable names, icons, application and
version metadata, operating-system identity, build/packaging configuration,
associated CI changes, and their agent/build guidance. When merging or
synchronizing branches later, explicitly exclude these changes from every
destination other than `beta`.

This policy and the beta-identity build guidance are intentional beta-only
exceptions to the shared-guidance synchronization rule above. Do not copy them
to other branches while synchronizing shared instructions.

The `beta` README header uses `src/resources/logo-beta.png` with
`TokenSave Beta` alt text; `main` retains its original logo. This header
difference is an intentional exception to the README consistency rule below.
Preserve it when synchronizing branches; do not port the beta logo header to
other branches.

## Contributing

Follow [CONTRIBUTING.md](CONTRIBUTING.md) when changing this repository, including
its mandatory [memory and resource management requirements](CONTRIBUTING.md#memory-and-resource-management).
Use the resource review checklist for resource-sensitive changes and report the
checks actually performed, their results, and any limitations in the pull request.

Follow the [GitHub issue lifecycle rules](CONTRIBUTING.md#github-issue-lifecycle):
create issues for identified bugs and enhancements, link PRs with "Refs #N" (never
"Fixes #N" / "Closes #N"), and never close an issue (including via `gh issue close`)
without explicit permission — issue closure is left to the repository maintainer.

Follow the [issue author credit rules](CONTRIBUTING.md#crediting-issue-authors):
when a PR implements an issue someone else proposed or substantially specified, add
a `Co-authored-by:` trailer with their GitHub noreply address for each such person,
and name them in the PR description.

## Build, lint, and test

Follow the mandatory [filesystem path construction rule](CONTRIBUTING.md#filesystem-path-construction):
use one component per `Path`/`PathBuf` `join` or `push` call for hard-coded
relative filesystem paths, as in PR #738. Preserve external path inputs,
portable string formats, and documented path-syntax test fixtures.

- Toolchain is pinned by `rust-toolchain.toml` (Rust 1.99.0, clippy + rustfmt).
- `cargo build` builds the default `full` feature set (50+ languages). For fast dev cycles use `cargo build --no-default-features --features lite` (or `medium`).
- `cargo test --workspace --locked --features test-transport` is the CI test command; CI also runs `cargo test --workspace --locked --no-default-features --features lite` and `cargo check --workspace --all-targets --locked --no-default-features --features medium` on Linux. On Windows set `RUST_MIN_STACK=8388608` (CI does this; async-heavy tests overflow the 1 MB MSVC default).
- `cargo clippy --workspace --all-targets` (CI runs it with `continue-on-error: true`).
- `cargo fmt --all -- --check`.
- RustSec advisories: run `cargo audit` (install with `cargo install cargo-audit --locked`) from the repository root when changing dependencies. `.cargo/audit.toml` sets the policy. `.github/workflows/advisories.yml` audits `main` and `beta` daily and checks dependency and audit policy changes on `beta`.
- Pi extension prompt/relay tests: `node --experimental-strip-types --test tests/pi_extension_test.mjs` (Node 22.6+ with TypeScript stripping support; separate from Cargo tests; run by the `Pi extension` CI job).
- Documentation checks: `python3 scripts/wiki/sync_wiki.py check` (links, anchors, wiki sidebar) and `python3 -m unittest discover -s scripts/wiki`; preview the wiki with `python3 scripts/wiki/sync_wiki.py build --out /tmp/tokensave-wiki`. Run by `.github/workflows/wiki.yml`, separate from Cargo tests.
- Keep the beta package version prerelease-labeled (`<base>-beta.N`) in both
  `Cargo.toml` and `Cargo.lock`, so plain `cargo install --branch beta` selects
  beta identity without extra feature flags. This rule is beta-only. CI checks
  the plain Cargo binary against the package version and expected channel.
- Executable identity is centralized in `build/identity.json`. Stable Cargo builds
  retain their identity; `--features beta` or a prerelease package version selects
  beta metadata. Both channels use only tokensave.exe on Windows and tokensave
  on Unix; no post-build executable copy or rename is allowed. Build with
  `python3 scripts/build-app.py --channel beta` (or `stable`); beta releases pass
  `--version <base>-beta.N`. See `docs/BUILD-IDENTITY.md` for output paths,
  compatibility, and platform validation. Run `python3 scripts/test-build-app.py`
  for compiler-free build-output regression checks. CI reuses the full test beta
  executable for identity checks. The beta release workflow remains disabled.
- `src/lib.rs` denies `clippy::all`, `clippy::unwrap_used`, and `clippy::expect_used`, and warns on `clippy::pedantic` — avoid `unwrap()`/`expect()` in library code.
- Language-specific tests: `cargo test --test integration rust_extraction_test::`; single test: `cargo test test_find_stale_files`; filter: `cargo test sync`. Lite-only local loop: `cargo test-lite`.
- Integration tests live in `tests/` (one file per module/language) but compile into a single binary, `tests/integration.rs` (`autotests = false`): a new test file must be added there as a `mod`. Files that mutate env vars or the `cancel` flag are separate `[[test]]` targets in `Cargo.toml` instead. Helpers are shared via `crate::common` (`tests/common/mod.rs`); fixtures are in `tests/fixtures/`. See CONTRIBUTING.md "Test layout".

### Non-standard test/bench harnesses

- Graphify coexistence evaluation (#791): `python3 scripts/graphify_probe.py --graphify /path/to/pinned/graphify --benchmark-repo "$PWD" --output /tmp/graphify-results.json`. Requires Linux, GNU time, git, both CLIs, and the Graphify revision in `docs/GRAPHIFY-EVALUATION.md`. Uses disposable copies; does not install assistant integrations. The evaluation records limits and outstanding checks.
- Pi real-session regressions: `node scripts/pi-tests/run.mjs /path/to/prepared/pi`; see `scripts/pi-tests/README.md` for the pinned Pi prerequisites and offline scope.
- Conditional Pi read-routing assessment: `python3 scripts/pi-eval/assess_reads.py --help`; see `scripts/pi-eval/READ-ROUTING.md`. This read-only assessment never enables interception; real-model traces and independent review are prerequisites for any later enforcement.

- Criterion bench against large real repos: `TOKENSAVE_BENCH_REPOS_DIR=~/tokensave-bench-cache cargo bench --bench large_repos`. Without `TOKENSAVE_BENCH_REPOS_DIR` it registers zero benchmarks. Filter with `cargo bench --bench large_repos -- 'scipy/tokensave_search'`. Repos and pinned refs are in `benches/repos.rs`; delete the `<repo>/.bench-ref` marker to force a re-fetch.
- MCP test-matrix probe: `cargo build --release --bin tokensave && python3 scripts/mcp_probe/probe.py && python3 scripts/mcp_probe/build_matrix.py > matrix.md`. `scripts/mcp_probe/repos.toml` lists target repos (override with `TOKENSAVE_PROBE_REPOS`).
- `tokensave bench` is a separate CLI benchmark (fixed query set, retrieval-savings report).

<!-- BEGIN tokensave-org agent policy -->

## TokenSave organization policies

Keep these policies locally available in each participating repository.
Apply repository-specific rules alongside these shared rules. When both
cover the same operation, follow the stricter rule. If they cannot both be
followed, ask the maintainer to resolve the conflict before acting.

### Repository ownership

- The engine and its public API belong in `tokensave-core`. The shared MCP
  server and hook behavior belong in `tokensave-mcp`. The CLI and standalone
  integrations belong in `tokensave-cli` and `tokensave-plugins`, respectively.
- Benchmarks and recorded measurements belong in `tokensave-benchmarks`.
  Follow the repository's rules for cross-repository issues, releases, and
  upstream dependencies.

### Contribution workflow

- Keep changes focused, use Conventional Commits, and follow the destination
  repository's branch, pull request, and release rules.
- Review existing issues and changes before opening new ones. Record relevant
  checks and their results in the pull request.

### Organization-wide pull request reviews

When asked to review pull requests across `tokensave-dev`, enumerate open
pull requests in every repository in the organization and apply any filters
the requester specified. Submit reviews through GitHub's built-in pull
request review feature.

Submit each GitHub pull request review using an authorized session for the
requester's GitHub account. Before submission, verify that GitHub reports the
requester's login for the credentials that will submit the review. With GitHub
CLI, check `gh api user --jq .login` using the same credentials and host.
For example, a review requested by `atontini` must appear on GitHub as a
review from `atontini`.

If the requester's login is unknown or an authorized session for that account
is unavailable, provide the review findings privately to the requester and
leave the GitHub review unsubmitted. Never submit the review under a bot,
GitHub App, or another person's account as a fallback.

### Organization-wide GitHub issue label colors

When creating, applying or maintaining issue labels in any `tokensave-dev`
repository, use the same label names and colors throughout the organization.

| Canonical label | Color (hex) | Meaning |
| --- | --- | --- |
| `P0-critical` | `#8B0000` | Critical, release-blocking or urgent |
| `P1-high` | `#B60205` | High priority |
| `P2-medium` | `#FBCA04` | Medium priority |
| `P3-low` | `#0E8A16` | Low priority |
| `pending-verification` | `#BFD4F2` | Awaiting reporter feedback or reproduction |

- Apply one canonical priority label to each open issue based on evidence,
  impact and urgency. Keep type and topic labels (such as `bug`,
  `enhancement`, `performance`, `database` and `testing`) separate.
- Check existing label names and hex colors before applying or creating them.
  If a shared label is missing, create it with its standardized color instead
  of allowing GitHub to create a gray label implicitly. If its color differs,
  correct the existing label in place; preserve descriptions and assignments.
- Treat `P0` and `priority: medium` as legacy names: if present, use the matching
  P0 and P2 colors respectively. Prefer the canonical names for new work.
- For other shared labels, match the existing `tokensave-cli` label of the
  same name. Preserve repository-specific labels, existing issue status and
  unrelated metadata. Never delete or rename labels solely to change a color.
- If the integration cannot edit label definitions, report the discrepancy
  and request an authorized GitHub CLI/API or UI action rather than marking it
  as fixed.

<!-- END tokensave-org agent policy -->
