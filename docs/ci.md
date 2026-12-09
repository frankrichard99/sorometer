# CI workflow

A complete workflow to copy into `.github/workflows/sorometer.yml`. It has two jobs:

- **baseline**, on every push to `main`: builds the contracts, runs sorometer and uploads the JSON report as the `sorometer-baseline` artifact.
- **check**, on every pull request: builds the contracts, downloads the report from the last successful run on `main` and runs sorometer against it. The job fails when a call goes over its budget or a network limit, or grows more than `tolerance` percent over `main`.

The first pull request before `main` has a baseline still runs: a missing baseline file is skipped, so only budgets and network limits are checked.

```yaml
name: sorometer

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read
  actions: read # to download the baseline from main's last run

jobs:
  # On main: measure and keep the report as the baseline for pull requests.
  baseline:
    if: github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: dtolnay/rust-toolchain@stable
        with:
          targets: wasm32v1-none
      - uses: stellar/stellar-cli@v30.0.1
      - run: stellar contract build
      - uses: sorocon-labs/sorometer@main
        with:
          config: sorometer.toml
          budget: sorometer-budget.toml
          output: sorometer-report.json
      - uses: actions/upload-artifact@v7
        with:
          name: sorometer-baseline
          path: sorometer-report.json

  # On pull requests: measure again and compare with main's report.
  check:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: dtolnay/rust-toolchain@stable
        with:
          targets: wasm32v1-none
      - uses: stellar/stellar-cli@v30.0.1
      - run: stellar contract build
      - name: Download the baseline from main
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          run_id=$(gh run list --repo "$GITHUB_REPOSITORY" --workflow sorometer.yml \
            --branch main --event push --status success --limit 1 \
            --json databaseId --jq '.[0].databaseId // empty')
          if [ -n "$run_id" ]; then
            gh run download "$run_id" --repo "$GITHUB_REPOSITORY" \
              --name sorometer-baseline --dir base
          else
            echo "No baseline on main yet: checking budgets and network limits only."
          fi
      - uses: sorocon-labs/sorometer@main
        with:
          config: sorometer.toml
          budget: sorometer-budget.toml
          baseline: base/sorometer-report.json # skipped when missing
          tolerance: "5"
```

## Adapting it

- **Paths.** `config` and `budget` are relative to the repository root. If the contracts are in a subdirectory, put `stellar contract build` in that directory (`working-directory:` on the step) and point `config` and `budget` at it.
- **Workflow name.** The download step looks for runs of `sorometer.yml`. Rename it there too if you save the file under another name.
- **Artifact retention.** Artifacts expire after 90 days by default. A repository with no push to `main` for longer has no baseline until the next push.
- **Without a budget.** Remove the `budget` lines; baseline and network limit checks still run.

Every input is described in [the action module](modules/action.md).
