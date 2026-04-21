# Release Workflow

This document covers how to cut a new BOM release and what happens downstream.

---

## When to cut a release

Cut a new BOM version when:

- A stack package publishes a new version that requires updating shared dependency pins
- A new package is added to the stack
- A package is removed or renamed
- A minimum Python version constraint changes across the stack

Do **not** cut a BOM release for internal changes to this repository (documentation updates, workflow tweaks, script improvements) unless they also change `versions.toml`.

---

## Versioning

The BOM uses [Calendar Versioning](https://calver.org/) in the form `YYYY.MM.N`, where `N` is a monotonically increasing integer within the month. Examples: `2026.04.0`, `2026.04.1`, `2026.05.0`.

Calendar versioning is appropriate here because BOM versions represent a point-in-time snapshot of the stack, not a semantic compatibility signal. Consumers should pin to a specific BOM version rather than using ranges.

---

## Preparing a release

**1. Update `versions.toml`**

Edit the canonical version table to reflect the new intended versions:

```toml
[stack]
"spec-kitty-events"  = "3.3.0"   # bumped
"spec-kitty-runtime" = "0.4.4"
"spec-kitty-tracker" = "0.4.2"
```

**2. Update `pyproject.toml`**

Bump the BOM package version to match the new calendar version and update `[project.dependencies]` to mirror the new `versions.toml` entries. The `scripts/sync_versions.py` script (when present) automates this step:

```bash
python scripts/sync_versions.py
```

**3. Open a pull request**

Push a branch and open a PR against `main`. The `compat-matrix` workflow runs automatically on the PR, checking out every stack repo at `main` HEAD and verifying the proposed version set co-installs cleanly. The PR cannot merge until the matrix passes.

**4. Update `CHANGELOG.md`**

Add an entry under the new version heading describing which package versions changed and why.

**5. Merge and tag**

After review and a green compat-matrix, merge the PR. Then tag the merged commit:

```bash
git checkout main
git pull origin main
git tag v2026.04.1 -m "Release 2026.04.1"
git push origin v2026.04.1
```

The `release.yml` workflow fires on the tag push.

---

## What the release workflow does

1. Validates that `versions.toml`, `pyproject.toml`, and `CHANGELOG.md` are consistent.
2. Builds the `spec-kitty-stack-bom` wheel.
3. Runs `twine check` on the distributions.
4. Publishes to PyPI via OIDC Trusted Publishing (no stored API token needed).
5. Creates a GitHub Release with the changelog section for the new version.

---

## What happens after release

The `open-adoption-prs.yml` workflow fires on the release tag and opens a PR in each downstream repository:

- Updates `constraint-dependencies` to the new BOM version
- Removes any `override-dependencies` that the new BOM makes unnecessary, with a note explaining why they can be dropped
- Links to the compat-matrix run that validated the version set

Each downstream maintainer reviews and merges the adoption PR at their own pace. The `adoption-status.yml` weekly report tracks which repos have adopted the latest BOM and which are lagging.

---

## Consumer upgrade path

For downstream packages, upgrading to a new BOM version is:

```bash
# 1. Update the constraint-dependencies pin in pyproject.toml
#    (done automatically by the adoption PR)

# 2. Re-sync the lock file
uv sync

# 3. Run the test suite to confirm nothing broke
pytest
```

If the new BOM version changes a transitive dependency in a way that breaks a downstream package, that package should open an issue in this repository before the BOM release. The compat-matrix workflow is specifically designed to catch these cases on the PR — a passing matrix run means the declared versions are safe to adopt.

---

## Emergency rollback

If a released BOM version turns out to be broken (e.g. a stack package published a bad release to PyPI after the BOM compat-matrix ran), pin to the previous BOM version and open an issue:

```toml
# Temporary rollback — tracking: https://github.com/stijn-dejongh/spec-kitty-bom/issues/NNN
[tool.uv]
constraint-dependencies = ["spec-kitty-stack-bom==2026.04.0"]
```

A patch BOM release (`2026.04.2`) should follow promptly with the corrected version pins and a note in the changelog.
