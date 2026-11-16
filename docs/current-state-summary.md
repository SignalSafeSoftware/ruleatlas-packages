# ruleatlas-packages current-state summary

Updated 2026-11-08. This checkpoint verifies local source-manifest versions and documentation ownership. It does not establish registry publication, deployment or a new full-package audit.

## Documentation checkpoint — 2026-11-08

The simulator editor follow-up preserves this package's existing package ownership and source metadata. No implementation or dependency change for this package is introduced by the collection layout, row highlight or Delete-spacing work. See the [ecosystem checkpoint](../../docs/current-state-summary.md) for the current host/candidate boundaries. Tests for this package were not rerun in this documentation-only refresh; historical verification remains dated evidence.

## Current role and source metadata

Eight independently versioned Python distributions for contracts, discovery, persistence, extraction, claims, AI, exports and the development demo.

| Distribution | Source version | Source authority |
| --- | --- | --- |
| `ruleatlas-ai` | `0.1.0` | [`ai/pyproject.toml`](../ai/pyproject.toml) |
| `ruleatlas-claims` | `0.1.0` | [`claims/pyproject.toml`](../claims/pyproject.toml) |
| `ruleatlas-contracts` | `0.1.0` | [`contracts/pyproject.toml`](../contracts/pyproject.toml) |
| `ruleatlas-demo` | `0.1.0` | [`demo/pyproject.toml`](../demo/pyproject.toml) |
| `ruleatlas-discovery` | `0.1.1` | [`discovery-core/pyproject.toml`](../discovery-core/pyproject.toml) |
| `ruleatlas-exports` | `0.1.0` | [`exports/pyproject.toml`](../exports/pyproject.toml) |
| `ruleatlas-extraction` | `0.1.0` | [`extraction/pyproject.toml`](../extraction/pyproject.toml) |
| `ruleatlas-persistence` | `0.1.0` | [`persistence/pyproject.toml`](../persistence/pyproject.toml) |

Source versions, installed host versions and staged candidate versions are separate authorities. See the [complete ecosystem inventory](../../docs/package-inventory.md) and [DeliveryPlus consumption summary](../../../DeliveryPlus/docs/ai/signalsafe-packages.md).

## Current integration checkpoint

No implementation, API, dependency, adoption or release change for this package is claimed by the simulator-editor extraction. Only its source metadata and documentation entry points were refreshed here; tests for unrelated packages were not rerun. Current DeliveryPlus local Home/database boundaries are described by the [project context](../../../DeliveryPlus/docs/ai/project-context.md), not by older proposed-tenancy notes.

## Historical inspection record

The preserved material below describes its original dated inspection. Its uses of “current”, version tables, planned tenancy work and test counts are historical; the source snapshot above and current host documentation take precedence. No new verification of those older claims is implied.

**Authority date:** 2026-07-28  
**Audit:** [audit-findings-2026-07-28.md](audit-findings-2026-07-28.md)  
**AST/MCP/AI plan:** [ast-mcp-ai-rule-discovery-plan.md](ast-mcp-ai-rule-discovery-plan.md)

### Purpose

This repository contains the reusable, typed Python packages consumed by the RuleAtlas API. It
owns stable contracts, persistence, discovery utilities, claims, AI validation, exports,
provider-neutral extraction schemas, and a dev-only demo leaf. Application orchestration,
tree-sitter runtime construction, MCP transport, provider credentials, FastAPI, RQ, and Alembic
remain in the monorepo.

### Package status

All eight packages are extracted and independently buildable:

- `ruleatlas-contracts`
- `ruleatlas-discovery`
- `ruleatlas-persistence`
- `ruleatlas-extraction`
- `ruleatlas-claims`
- `ruleatlas-ai`
- `ruleatlas-exports`
- `ruleatlas-demo` (development-only leaf)

AST DTOs and citations, MCP tool contracts, investigation budgets/outcomes, AST persistence
models/repositories/lifecycle, proposal validation, and claim normalization are implemented.
Heuristic business-rule generation has been removed from the package boundary.

### Dependency direction

The package DAG is acyclic and enforced by import-linter. `contracts` is the shared kernel;
`persistence` is the shared ORM layer; `demo` may depend on the production packages, while no
production package may depend on `demo`.

### Validation snapshot

The 2026-07-28 isolated `uv` matrix passed for every package:

| Gate | Observed result |
| --- | --- |
| Ruff / strict mypy | All eight packages clean |
| Pytest | 229 tests |
| Build | 8 wheels and 8 sdists |
| Import contract | 1 kept; 0 broken |
| Twine | All 16 artifacts valid |
| Dependency audit | No known vulnerabilities |
| Consumer smoke | Built wheels installed in a fresh environment; README examples passed |
| Release workflow | Pinned actions, package-tag validation, and pre-publish gates |

Current package repository commit consumed by the monorepo:
`f0e3beee27dfbca651d64b700f3315a0bc8bcf80`.

### Development

```bash
cd packages/<name>
uv sync --all-extras
uv run --all-extras ruff check src tests
uv run --all-extras mypy src
uv run --all-extras pytest
uv build
```

### Readiness

The packages are release-ready at the repository boundary. Customer-production readiness still
depends on application-level production-scale evaluation, live-provider evidence, and operational
sign-off in the RuleAtlas monorepo.

### DeliveryPlus planning note — 2026-10-15

Local source versions: `ruleatlas-ai` 0.1.0; `ruleatlas-claims` 0.1.0; `ruleatlas-contracts` 0.1.0; `ruleatlas-demo` 0.1.0; `ruleatlas-discovery` 0.1.1; `ruleatlas-exports` 0.1.0; `ruleatlas-extraction` 0.1.0; `ruleatlas-persistence` 0.1.0. These values come from package manifests/version authorities and do not certify registry publication or current production deployments. The July audit and feature details above retain their original evidence date.

No change to these RuleAtlas package contracts is required by DeliveryPlus customer subdomains. Keep their existing RuleAtlas boundaries and domain behavior; add no DeliveryPlus Company models, tenant database selection or authentication dependencies. Application-specific routing/security stays in its host. See the DeliveryPlus [feature plan](../../../DeliveryPlus/docs/features/customer-subdomains.md) and [ecosystem summary](../../../DeliveryPlus/docs/ai/signalsafe-packages.md). This refresh does not rerun the July checks or certify readiness for a new release.
