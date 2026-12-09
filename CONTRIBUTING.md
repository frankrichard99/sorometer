# Contributing to sorometer

The repo is split into seven modules so that **several people can work at once
without tripping over each other**. Most of the rules below exist to protect
that.

Everyone taking part is expected to follow the
[Code of Conduct](CODE_OF_CONDUCT.md).

## Module ownership map

| Module | Paths | Label | Depends on |
|---|---|---|---|
| 1. Scenario | `crates/sorometer-core/src/scenario.rs`, `args.rs` | `module:scenario` | nothing |
| 2. Runner | `crates/sorometer-core/src/runner.rs`, `lib.rs` | `module:runner` | scenario, report |
| 3. Report | `crates/sorometer-report/src/model.rs`, `render.rs` | `module:report` | nothing |
| 4. Budget | `crates/sorometer-report/src/budget.rs` | `module:budget` | report |
| 5. CLI | `crates/sorometer-cli` | `module:cli` | scenario, runner, report, budget |
| 6. Action | `action.yml` | `module:action` | cli |
| 7. DevX | `.github/`, `docs/`, `examples/`, `book.toml` | `module:devx` | nothing |

Each module has a reviewer who keeps its interface. Anyone can open a PR
against any module. The labeler applies the `module:*` label from the paths a
PR touches ([`.github/labeler.yml`](.github/labeler.yml)), and each module has
a page in [`docs/modules/`](docs/modules).

Rules of the road:

- **Stay inside one module** wherever you can. A PR that touches three
  modules needs three reviewers and blocks three people.
- **`sorometer-report` has no Soroban dependency.** It reads and writes
  reports and checks them, so it builds quickly and other tools can depend on
  it. Keep it that way ([ADR-003](docs/adr/003-json-report.md)).
- `crates/sorometer-cli/src/main.rs` stays thin: parse flags, call the
  library crates, map the result to an exit code. Logic belongs in a library
  crate.

## The interfaces

Three contracts hold the system together. Changing them costs everyone.

| Contract | Defined in | Consumed by |
|---|---|---|
| Scenario file (`sorometer.toml`) | `crates/sorometer-core/src/scenario.rs` | runner, cli, every user's scenario file |
| JSON report | `crates/sorometer-report/src/model.rs` | budget, render, `compare`, every saved baseline |
| Budget file and exit codes | `crates/sorometer-report/src/budget.rs`, `crates/sorometer-cli` | every CI job that runs sorometer |

**The JSON report is a public format.** People commit baselines and compare
against them months later. A new field needs `#[serde(default)]` so baselines
written before it still load. Renaming or removing a field, or changing what a
number means, is a breaking change: bump `Report::VERSION`, say so in
`CHANGELOG.md`, and title the PR `breaking(report): ...`.

**The scenario file rejects unknown keys** (`deny_unknown_fields`) so a typo
fails loudly instead of silently measuring the wrong thing. A new key needs a
default so existing files keep working, and an entry in
[`docs/configuration.md`](docs/configuration.md).

**Exit codes are 0 (pass), 1 (a check failed) and 2 (sorometer could not
run).** CI jobs depend on them; see [ADR-004](docs/adr/004-findings-and-exit-codes.md).

## Architecture decisions

Decisions that shape the module graph or the contracts above are recorded as
short ADRs in [`docs/adr/`](docs/adr/README.md), with an overview in
[`docs/architecture.md`](docs/architecture.md). If a change revisits a settled
decision, add a new ADR that supersedes the old one instead of rewriting
history.

## Getting set up

```bash
cargo build --workspace
cargo test --workspace
cargo fmt --all && cargo clippy --workspace --all-targets -- -D warnings
```

**No network, no WASM target and no Stellar CLI are needed to run the tests.**
They use the Stellar Asset Contract, which is built into the Soroban host.

To profile the example contracts, as CI does, you also need the
`wasm32v1-none` target and the Stellar CLI:

```bash
rustup target add wasm32v1-none
cargo install --locked stellar-cli
(cd examples && stellar contract build)
cargo run -p sorometer-cli -- run -c examples/sorometer.toml --budget examples/budget.toml
```

The dev container (`.devcontainer/`, also used by Codespaces) installs the
target, the Stellar CLI version CI uses and mdBook for you. When CI moves to a
new Stellar CLI, update `STELLAR_CLI_VERSION` in `.devcontainer/setup.sh` too.

## Tests

- **New behaviour needs a test.** Bug fixes need one that fails before the
  fix.
- **Tests must not need the network.** Use the Stellar Asset Contract, or add
  an example under `examples/` rather than downloading a contract.
- **Do not assert exact instruction counts.** They change whenever
  soroban-sdk's cost model does. Assert relationships instead ("a bigger
  transfer costs at least as much", "the call failed with this error").
- Runner changes need a test that runs real host code, as the tests in
  `crates/sorometer-core/src/runner.rs` do.
- `crates/sorometer-cli/tests/cli.rs` runs the real binary end to end: put
  exit-code and output tests there.

## Style

- `cargo fmt` and `cargo clippy -D warnings` are enforced in CI, which also
  tests on Windows and on the minimum Rust version in `Cargo.toml`.
- Comments explain **why**, not what. Top-level sections in a file are marked
  `// === Name`.
- Errors are typed (`ScenarioError`, `ArgError`, `RunError`, `BudgetError`,
  `ReportError`) and carry enough context to act on: which file, which call,
  which argument. Never `unwrap()` on user input.
- **Never invent Soroban or Stellar APIs.** Check
  [docs.rs/soroban-sdk](https://docs.rs/soroban-sdk) or the source in your
  cargo registry. If you are unsure, mark it `// TODO(verify)` and say so in
  the PR.
- No new dependencies without a sentence in the PR on why. The tables are
  rendered by hand rather than with a table crate.

## Adding a new metric

A metric crosses three modules. Do the steps in this order and each one
compiles on its own:

1. **report** (`crates/sorometer-report/src/model.rs`): if it needs a new raw
   value, add the field to `Resources` with `#[serde(default)]`. Add a
   `Metric` variant, put it in `METRICS` (the array's length is part of its
   type) and add arms to `name`, `value` and `limit`.
2. **runner** (`crates/sorometer-core/src/runner.rs`): fill the field in
   `measure()` from `env.cost_estimate()`. If the value is not in its
   resources, say in the PR where it comes from and how you checked it.
3. **report** (`crates/sorometer-report/src/render.rs`): add a `header`. Only
   if it deserves a column in the default table, add it to `COLUMNS`. JSON
   output includes it automatically.
4. **budget**: nothing to do. Budget files and baselines accept every name in
   `METRICS`.
5. **docs**: a row in the metric table in
   [`docs/configuration.md`](docs/configuration.md).
6. **CHANGELOG.md**: an `Added` entry.

## Pull requests

1. Branch from `main`.
2. Titles follow [Conventional Commits](https://www.conventionalcommits.org)
   with the module as the scope: `feat(runner): ...`, `fix(scenario): ...`,
   `docs(devx): ...`. Use `breaking(report):` or `breaking(scenario):` for the
   shared contracts.
3. Put `Closes #N` in the description for each issue it resolves. GitHub
   closes the issue when the PR merges; contributors cannot close issues by
   hand.
4. `cargo test --workspace`, fmt and clippy must pass. CI also builds the
   example contracts and profiles them through the GitHub Action.
5. Update `docs/` when behaviour, flags or the scenario format change, and add
   a line under `[Unreleased]` in `CHANGELOG.md` for anything a user would
   notice.
6. **Touch only the files the issue needs.** Unrelated changes make a PR hard
   to review and are asked to move to their own PR.

## Picking up work

[ISSUES.md](ISSUES.md) lists scoped issues per module, tagged **trivial** /
**medium** / **high** by implementation effort, with a "Where to start" list of
`good first issue`s. Every one is also a
[GitHub issue](https://github.com/sorocon-labs/sorometer/issues) with the same
number. Filter by module with the `module:*` labels; `Stellar Wave` marks
issues eligible for the Drips Stellar Wave.

**Comment on the issue before you start it**, so others know it is taken. You
do not need to wait to be assigned. Several issues overlap, and ISSUES.md says
so where they do: if someone has already taken an overlapping issue, agree on
the split there first. If you stop, or are blocked for more than 48 hours, say
so on the issue.

For a new issue, use the bug report or feature request form: it asks for the
module and labels the issue automatically. Describe the user-visible symptom:
"`compare` passes when a call is renamed" beats "baseline matching is wrong".

## Security

Report vulnerabilities privately, as described in [SECURITY.md](SECURITY.md).

## Releasing

Maintainers: set the version in `Cargo.toml`, move the `[Unreleased]` entries
in `CHANGELOG.md` under it, merge, then tag `vX.Y.Z` on `main`. The release
workflow builds the binaries and refuses a tag that does not match
`Cargo.toml`. See [docs/modules/devx.md](docs/modules/devx.md#cut-a-release).

## License

Contributions are accepted under [Apache-2.0](LICENSE).
