<div align="center">
    <img src="docs/assets/logo_small.webp" alt="Spec Kitty Logo"/>
    <h1>spec-kitty-bom</h1>
    <h2>Stack Bill of Materials for the Spec Kitty ecosystem</h2>
</div>

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](https://opensource.org/licenses/MIT)
[![PyPI version](https://img.shields.io/pypi/v/spec-kitty-stack-bom?style=flat-square&logo=pypi)](https://pypi.org/project/spec-kitty-stack-bom/)

`spec-kitty-bom` is the central version authority for the Spec Kitty package stack.
It plays the same role as a Maven BOM (`<dependencyManagement>`) or a Gradle platform: a single repository that declares the canonical, co-installable versions of every package in the stack, so individual packages never independently drift out of sync with each other.

---

## Why this exists

The Spec Kitty ecosystem consists of several independently-released Python packages:

| Package | Role |
|---|---|
| `spec-kitty-events` | Shared event schema and contract library |
| `spec-kitty-runtime` | Agent runtime loop |
| `spec-kitty-tracker` | Task tracker client |
| `spec-kitty-cli` | End-user CLI (`spec-kitty`) |

When each package pins its own version of a shared dependency (e.g. `spec-kitty-events==2.9.0` in runtime vs `==3.2.0` in cli), the result is cascading build failures, silent `override-dependencies` workarounds, and hard-to-diagnose runtime errors.

This repository solves that by being the one place where compatible version sets are declared, validated, and propagated.

---

## How to use it

Packages in the stack declare the BOM as a `constraint-dependency` in their `pyproject.toml`:

```toml
[tool.uv]
constraint-dependencies = ["spec-kitty-stack-bom==<version>"]
```

This tells uv to apply the BOM's version pins as constraints without adding the BOM itself as a runtime dependency — the Python equivalent of Maven's `import` scope.

The canonical version table is in [`versions.toml`](versions.toml) at the root of this repository.

---

## Repository contents

```
spec-kitty-bom/
├── versions.toml          # Single source of truth: canonical package versions
├── pyproject.toml         # BOM package published to PyPI as spec-kitty-stack-bom
├── docs/
│   ├── approach.md        # Why this approach; how it maps to Maven BOM
│   ├── workflows.md       # CI/CD workflows and cross-repo automation
│   └── release-workflow.md  # How to cut a BOM release and propagate it
└── .github/workflows/
    ├── drift-check.yml    # Scheduled: verify all stack repos are on canonical versions
    ├── compat-matrix.yml  # On BOM bump: install full stack, run smoke tests
    ├── open-adoption-prs.yml  # On release tag: open PRs in downstream repos
    └── release.yml        # On version tag: publish to PyPI
```

---

## Contributing

To propose a version bump for a stack package, open a PR that updates `versions.toml`. The `compat-matrix` workflow runs automatically on that PR to verify the proposed version set co-installs cleanly before merge.

---

## License

MIT — see [LICENSE](LICENSE).
