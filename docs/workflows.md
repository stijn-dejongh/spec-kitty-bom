# CI/CD Workflows

This document describes the GitHub Actions workflows that make `spec-kitty-bom` useful beyond a static version table.

---

## Cross-repository mechanics

### Multiple checkouts in one job

`actions/checkout` accepts a `repository` parameter and a `path` parameter. A single workflow job can check out every stack repository into named subdirectories, then install all packages from source and run cross-package tests:

```yaml
steps:
  - uses: actions/checkout@v4                           # BOM repo itself

  - uses: actions/checkout@v4
    with:
      repository: stijn-dejongh/spec-kitty-events
      token: ${{ secrets.STACK_READ_TOKEN }}
      path: stack/events

  - uses: actions/checkout@v4
    with:
      repository: stijn-dejongh/spec-kitty-runtime
      token: ${{ secrets.STACK_READ_TOKEN }}
      path: stack/runtime

  - uses: actions/checkout@v4
    with:
      repository: stijn-dejongh/spec-kitty-cli
      token: ${{ secrets.STACK_READ_TOKEN }}
      path: stack/cli

  - name: Install full stack from source
    run: uv pip install stack/events stack/runtime stack/cli
```

### Cross-repo triggering via `repository_dispatch`

A repository can fire an event into another repository's workflow using the GitHub REST API. Stack packages use this to notify the BOM whenever they push to `main`:

```yaml
# In spec-kitty-events/.github/workflows/notify-bom.yml
- name: Trigger BOM compat check
  run: |
    curl -X POST \
      -H "Authorization: Bearer ${{ secrets.BOM_DISPATCH_TOKEN }}" \
      -H "Accept: application/vnd.github.v3+json" \
      https://api.github.com/repos/stijn-dejongh/spec-kitty-bom/dispatches \
      -d '{"event_type":"stack-push","client_payload":{"repo":"spec-kitty-events","sha":"${{ github.sha }}"}}'
```

The BOM workflow listens on the `repository_dispatch` event type:

```yaml
on:
  repository_dispatch:
    types: [stack-push]
```

### Reusable workflows

The BOM can publish workflows that individual stack packages call on their own PRs. This is useful for the drift check — each package verifies itself against the BOM without duplicating the check logic:

```yaml
# In spec-kitty-events/.github/workflows/ci.yml
jobs:
  bom-alignment:
    uses: stijn-dejongh/spec-kitty-bom/.github/workflows/check-alignment.yml@main
    with:
      package-name: spec-kitty-events
    secrets:
      stack-read-token: ${{ secrets.STACK_READ_TOKEN }}
```

### Token requirements

The default `GITHUB_TOKEN` only has access to the repository where the workflow runs. Cross-repository access requires one of:

| Method | Notes |
|---|---|
| Fine-grained PAT as org/repo secret | Simple; expires; tied to a person |
| GitHub App with `contents: read` | Best for production — machine identity, auditable, no expiry |
| Per-repo deploy keys | Lowest privilege per repo; verbose to manage across a stack |

A single org-level secret `STACK_READ_TOKEN` (fine-grained PAT, `contents: read` on all stack repos) is sufficient for getting started. A GitHub App is the right upgrade once the stack stabilises.

---

## Workflow descriptions

### `drift-check.yml`

**Trigger:** Pull requests touching `versions.toml`; nightly schedule; manual dispatch.

**Purpose:** Verify that every stack repository's `pyproject.toml` pins the canonical versions declared in `versions.toml`. Fetch each repo's `pyproject.toml` via the GitHub API, extract the relevant pins, and compare against the table.

**Output:** A step summary table showing pass/fail per package per repo:

```
Package                 | Expected | cli    | saas   | runtime | tracker
spec-kitty-events       | 3.2.0    | ✓      | ✓      | ✗ 2.9.0 | ✓
spec-kitty-runtime      | 0.4.4    | ✓      | ✓      | —       | ✓
```

Fails the workflow run (and, on a PR, blocks merge) when any repo is out of sync.

This workflow generalises the existing `check-spec-kitty-events-alignment.yml` in `spec-kitty-cli` to cover the full stack. Once this workflow is in place, the per-package alignment checks in individual repos become redundant and can be removed.

---

### `compat-matrix.yml`

**Trigger:** Pull requests touching `versions.toml`; `repository_dispatch` with type `stack-push`; nightly schedule.

**Purpose:** Install all stack packages at their current `main` HEAD — not from PyPI — in a single virtual environment, and verify they resolve and import cleanly. Run a minimal smoke test suite covering public API surfaces that cross package boundaries.

**Matrix axes:** Python 3.11, 3.12, 3.13.

**What it catches:**
- Packages that add a conflicting transitive dependency without updating the BOM
- New versions that introduce an import-time error before being published to PyPI
- Incompatible `requires-python` constraints across the stack

---

### `open-adoption-prs.yml`

**Trigger:** Push of a `v*.*.*` release tag.

**Purpose:** After a new BOM version is published to PyPI, automatically open a pull request in each downstream stack repository updating their `constraint-dependencies` reference to the new BOM version and removing any `override-dependencies` that are now resolved.

Each PR includes:
- A summary of what changed in `versions.toml` relative to the previous BOM version
- A link to the `compat-matrix` run that validated the new version set
- Suggested removal of any `override-dependencies` that the new BOM makes unnecessary

---

### `adoption-status.yml`

**Trigger:** Weekly schedule; manual dispatch.

**Purpose:** Report adoption lag across the stack — which repos are on the current BOM, which are one version behind, and which have `override-dependencies` that contradict the BOM (the signal that a conflict exists but has been papered over). Posts the report as a GitHub step summary.

---

### `release.yml`

**Trigger:** Push of a `v*.*.*` tag.

**Purpose:** Build and publish the `spec-kitty-stack-bom` package to PyPI, then create a GitHub Release with a changelog entry. Follows the same structure as `spec-kitty-cli`'s release workflow: validate metadata → build wheel → twine check → publish via Trusted Publishing → create GitHub Release.
