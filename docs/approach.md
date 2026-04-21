# Dependency Management Approach

## The incident that motivated this repository

### What happened

During the `3.2.0a1` pre-release cycle of `spec-kitty-cli`, a full-stack CI run
([`Priivacy-ai/spec-kitty` actions/runs/24705188394](https://github.com/Priivacy-ai/spec-kitty/actions/runs/24705188394))
failed across every job that installed Python dependencies. The failure message was:

```
The conflict is caused by:
    spec-kitty-cli 3.2.0a1 depends on spec-kitty-events==3.2.0
    spec-kitty-cli[test] 3.2.0a1 depends on spec-kitty-events==3.2.0
    spec-kitty-runtime 0.4.3 depends on spec-kitty-events==3.0.0
```

`spec-kitty-events` had no distribution satisfying both constraints simultaneously,
so pip/uv could not build a valid environment. The failure cascaded to 15 jobs:
`lint`, all `fast-tests-*` matrix jobs, `kernel-tests`, `sonarcloud`, and the final `quality-gate`.

### Root cause

`spec-kitty-runtime 0.4.3` used an exact pin `spec-kitty-events==3.0.0`. When
`spec-kitty-events` was advanced to `3.2.0` and `spec-kitty-cli` updated its own pin
to match, the runtime's stale exact pin created an unsatisfiable resolution. Because
each package in the stack is released independently, no shared mechanism existed to
catch the mismatch before CI.

### Remediation

The fix required coordinated changes across two repositories, in order:

1. **[`Priivacy-ai/spec-kitty-runtime` #13](https://github.com/Priivacy-ai/spec-kitty-runtime/pull/13)**
   — Updated the `spec-kitty-events` pin from `==3.0.0` to `==3.2.0` and bumped the
   runtime to `0.4.4`. This is the upstream fix; it must be merged and released before
   the downstream workaround can be removed.

2. **[`Priivacy-ai/spec-kitty` #731](https://github.com/Priivacy-ai/spec-kitty/pull/731)**
   — Added a `[tool.uv] override-dependencies` entry in `spec-kitty-cli` to force
   `spec-kitty-events==3.2.0` regardless of what the (then-unpatched) runtime requested.
   This unblocked CI while waiting for runtime #13 to be merged.

The `override-dependencies` entry is a workaround, not a fix. It papers over the
conflict in the one consuming project that applied it, while every other project in the
stack that depends on both `spec-kitty-runtime` and `spec-kitty-events` remained
silently vulnerable to the same conflict.

### Why a BOM is the right structural response

The incident exposed that the stack had no shared mechanism for:

- Declaring which version combinations are known to co-install cleanly
- Detecting drift before it causes a CI failure
- Propagating a version bump to all affected repositories at once

A one-off `override-dependencies` comment pointing at "an upstream packaging bug"
is the symptom of a missing policy, not a solution. This repository is the policy.

---

## The problem

The Spec Kitty stack is a set of independently-released Python packages that share upstream dependencies. When two packages in the same installation target different versions of a shared library — for example `spec-kitty-runtime` pinning `spec-kitty-events==2.9.0` while `spec-kitty-cli` requires `spec-kitty-events==3.2.0` — the result is an unresolvable environment. The consuming project ends up carrying an `override-dependencies` workaround with a comment labelling it as an upstream bug, and the actual root cause (no canonical version authority) remains unaddressed.

This pattern surfaces whenever a library package uses an exact pin (`==X.Y.Z`) rather than a compatible range (`>=X.Y,<X+1`). Exact pins in library packages are a Python packaging antipattern; the correct fix is to relax them upstream. But until all packages in the stack apply compatible ranges consistently, a central authority for co-installable version sets is needed to prevent drift.

---

## The Maven BOM analogy

In the Java/Maven ecosystem, a Bill of Materials (BOM) is a POM file imported under `<dependencyManagement>` with `<scope>import</scope>`. It declares a curated set of dependency versions. Any project that imports the BOM can omit version numbers from its own `<dependencies>` block; the BOM supplies the resolved version. Spring Boot, Quarkus, and most major Java platforms publish BOMs so consumers don't have to manage cross-library compatibility themselves.

The key properties of a BOM:

- **Single source of truth**: one file, one place, one version table.
- **Import scope**: the BOM is not a runtime dependency; it only influences resolution.
- **Validated set**: the BOM publisher is responsible for proving that the declared versions co-install and interoperate.

---

## The Python/uv equivalent

Python has no native BOM concept, but uv provides the tooling to approximate it.

### `constraint-dependencies`

uv's `[tool.uv] constraint-dependencies` accepts a list of packages whose versions act as upper/lower bounds during resolution. Unlike `dependencies`, they are not installed into the environment — they only constrain what the resolver picks. A package that declares `constraint-dependencies = ["spec-kitty-stack-bom==3.2.0"]` tells uv to apply the BOM's transitive pins without making `spec-kitty-stack-bom` a runtime dependency.

```toml
# In any stack package's pyproject.toml
[tool.uv]
constraint-dependencies = ["spec-kitty-stack-bom==3.2.0"]
```

### `override-dependencies`

uv also supports `[tool.uv] override-dependencies`, which forces a specific version regardless of what transitive dependencies request. This is the correct emergency escape hatch when an upstream package uses an exact pin that conflicts with the environment. It is not a substitute for fixing the upstream pin, and should carry a tracking comment pointing at the upstream issue.

```toml
# Emergency workaround — remove once spec-kitty-runtime relaxes its pin
# Tracked: https://github.com/owner/spec-kitty-runtime/issues/NNN
[tool.uv]
override-dependencies = [
    "spec-kitty-events==3.2.0",
]
```

### `versions.toml` as single source of truth

Rather than duplicating version numbers across `pyproject.toml`, `override-dependencies`, and CI scripts, this repository maintains a single `versions.toml` at its root:

```toml
[stack]
"spec-kitty-events"  = "3.2.0"
"spec-kitty-runtime" = "0.4.4"
"spec-kitty-tracker" = "0.4.2"

[stack.python]
min = "3.11"
```

All tooling — the BOM package itself, drift-check scripts, and adoption-PR generators — reads from this file. A version change requires updating exactly one line.

---

## What this repository does and does not own

**This repository owns:**
- The canonical version table (`versions.toml`)
- The `spec-kitty-stack-bom` PyPI package (generated from `versions.toml`)
- CI workflows that validate the declared version set and propagate it to downstream packages
- Documentation of the stack compatibility model

**This repository does not own:**
- The actual package implementations (each package lives in its own repository)
- Event schemas or API contracts (owned by `spec-kitty-events`)
- Application logic or CLI commands (owned by `spec-kitty-cli`)
- The decision of *when* to release a new version of any package — only the decision of *which version combinations are valid together*

---

## Long-term direction

Once all stack packages consistently use compatible version ranges rather than exact pins, the `override-dependencies` escape hatches across the stack can be removed. At that point, the BOM's role shifts from "conflict resolution authority" to "validated compatibility matrix publisher" — a lighter and more sustainable position.

If the stack ever moves to a uv workspace monorepo, the workspace's shared lock file makes the BOM redundant, since uv resolves all members jointly. The BOM approach is the right solution for a multi-repository stack; the workspace approach is the right solution for a monorepo.
