# Contributing to sorometer

Thanks for helping. sorometer is small on purpose: a scenario parser, a runner around the Soroban host, and a report with checks. Changes stay easy to review when they stay inside one module.

## Setup

```bash
git clone https://github.com/sorocon-labs/sorometer
cd sorometer
cargo test --workspace
```

To profile the example contracts you also need the WASM target and the Stellar CLI:

```bash
rustup target add wasm32v1-none
cargo install --locked stellar-cli
(cd examples && stellar contract build)
cargo run -p sorometer-cli -- run -c examples/sorometer.toml --budget examples/budget.toml
```

Or open the repository in a dev container (VS Code "Reopen in Container", or a GitHub Codespace). [`.devcontainer/`](.devcontainer) installs Rust with the `wasm32v1-none` target, the Stellar CLI version CI uses and mdBook, so the commands above work as they are. When CI moves to a new Stellar CLI, update `STELLAR_CLI_VERSION` in `.devcontainer/setup.sh` too.

## Modules

Every issue and PR carries one `module:*` label. The labeler adds it to PRs from the paths they touch ([`.github/labeler.yml`](.github/labeler.yml)).

| Label | Paths | What it covers |
|---|---|---|
| `module:scenario` | `crates/sorometer-core/src/scenario.rs`, `args.rs` | The scenario file format, validation, `type:value` arguments |
| `module:runner` | `crates/sorometer-core/src/runner.rs` | Setting up the Soroban host, deploying, invoking and metering calls |
| `module:report` | `crates/sorometer-report/src/model.rs`, `render.rs` | The report model and JSON format, table and Markdown output |
| `module:budget` | `crates/sorometer-report/src/budget.rs` | Network limit, budget and baseline checks |
| `module:cli` | `crates/sorometer-cli` | Commands, flags and exit codes |
| `module:action` | `action.yml` | The GitHub Action |
| `module:devx` | `.github`, `docs`, `examples`, `book.toml` | CI, docs site, examples, contributor tooling |

Module docs live in [`docs/modules/`](docs/modules).

## Picking an issue

1. Browse [open issues](https://github.com/sorocon-labs/sorometer/issues) or the index in [ISSUES.md](ISSUES.md), grouped by module and effort. Labels:
   - `module:*`: which part of the code
   - `trivial` / `medium` / `high`: estimated effort, not importance
   - `bug` / `enhancement`: the kind of change
   - `good first issue`: one or two files and an obvious finished state
   - `Stellar Wave`: eligible for the Drips Stellar Wave
2. **Comment on the issue to say you are taking it, then start.** You do not need to wait to be assigned. If someone is already assigned or has said they are working on it, pick another issue so work is not duplicated, and comment again if you stop.
3. **Check for overlap.** Some issues touch the same code; ISSUES.md and the issue itself say so. Agree on who does what on the issue first.
4. **One issue per PR.** Put `Closes #N` in the description: GitHub closes the issue when the PR merges, and contributors cannot close issues by hand.
5. If you are blocked for more than 48 hours, post an update on the issue.

## Before you open a PR

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

- New behaviour has tests. Runner changes need a test that runs real host code (the Stellar Asset Contract needs no WASM; see `crates/sorometer-core/src/runner.rs`).
- A change to the scenario format or a flag updates `docs/configuration.md`.
- A change to the JSON report bumps `Report::VERSION` and is called out in `CHANGELOG.md`.
- Add a line under `[Unreleased]` in `CHANGELOG.md` for anything a user would notice.
- Commit titles follow Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `chore:`).

## Security

Report vulnerabilities privately, as described in [SECURITY.md](SECURITY.md).

## Code of conduct

Please follow the [code of conduct](CODE_OF_CONDUCT.md).
