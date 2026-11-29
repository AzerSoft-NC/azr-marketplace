# ADR 0022 — Extract agent catalog from azr-infra

The Cursor agent catalog no longer lives in [`azr-infra`](https://github.com/AzerSoft-NC/azr-infra) under `ai/`. Source of truth is this repo ([`azr-marketplace`](https://github.com/AzerSoft-NC/azr-marketplace)): Published pack + publisher scripts ([ADR 0021](./0021-skills-cli-published-pack.md)). `azr-infra` keeps platform docs/CI/services only and links here.

## Why

- Catalog consumers want Skills CLI update (`npx skills update`), not an infra monorepo clone.
- Vendor drift CI and pin bumps are catalog concerns, not platform orchestration.
- ADR 0018 folded `azr-ai` into `azr-infra` for one platform clone; that trade-off no longer fits once the marketplace is a dedicated public install source.

## Cutover shape

1. Machines switch to `npx skills add AzerSoft-NC/azr-marketplace -g -a cursor` + `install-rules.sh` from a marketplace clone.
2. `azr-infra` PR removes in-tree `ai/`, deletes catalog-only `vendor-drift` workflow, replaces `docs/ai/` with a pointer, updates glossary / README / graph.
3. Catalog ADRs that already live here stay authoritative; infra may keep historical ADRs or add a short “moved to marketplace” note.

## Rejected

- Git submodule `ai/` → marketplace — still couples clones and confuses Skills CLI discovery.
- Leave duplicate `ai/` in infra “for convenience” — twin sources drift.
