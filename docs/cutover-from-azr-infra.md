# Cutover: azr-infra `ai/` → azr-marketplace

Procedure to stop using the in-tree agent catalog in [`azr-infra`](https://github.com/AzerSoft-NC/azr-infra) and use this repo instead ([ADR 0022](../context/adr/0022-extract-catalog-from-azr-infra.md), [ADR 0021](../context/adr/0021-skills-cli-published-pack.md)).

**Status of this repo:** Published pack on `main` is ready for consumers.  
**Status of azr-infra:** Still contains `ai/` + `docs/ai/` + `.github/workflows/vendor-drift.yml` until the infra PR below lands. This VM could not open that PR (no git write to `azr-infra`); apply the checklist on a machine/agent with access.

---

## Phase 0 — Preconditions

- [x] `azr-marketplace` `main` has `skills/` (Published pack) and ADR 0021
- [ ] Operators can run Node 22+ (`npx skills`)
- [ ] Each machine will keep a **shallow clone** of this repo only for `ai/install-rules.sh` (rules are not installed by the Skills CLI)

---

## Phase 1 — Machine migration (do before deleting infra `ai/`)

On each developer / Cloud Agent image that today runs `azr-infra/ai/install-skills.sh`:

```bash
# 1. Skills (global, Cursor)
npx skills add AzerSoft-NC/azr-marketplace -g -a cursor
npx skills update -g

# 2. Rules (from a clone of THIS repo)
git clone --depth 1 https://github.com/AzerSoft-NC/azr-marketplace.git ~/src/azr-marketplace
~/src/azr-marketplace/ai/install-rules.sh
```

Checks:

- [ ] `ls ~/.cursor/skills` (or `~/.agents/skills`) shows house + Matt + Superpowers skills (e.g. `commit`, `grill-with-docs`, `test-driven-development`)
- [ ] `using-superpowers` absent
- [ ] `ls ~/.cursor/rules` has `caveman-default.mdc`, `skill-router.mdc`, …
- [ ] Optional: remove old pin clones under `~/.cursor/vendor/` if unused

Ongoing updates:

```bash
npx skills update -g
# if rules changed on marketplace main:
git -C ~/src/azr-marketplace pull && ~/src/azr-marketplace/ai/install-rules.sh
```

Stop documenting or scripting `azr-infra/ai/install-skills.sh` on those machines.

---

## Phase 2 — azr-infra PR (catalog extract)

Open a branch on `azr-infra` (suggested name: `cursor/retire-ai-catalog-<suffix>`).

### 2.1 Delete catalog tree

Remove the entire directory:

- `ai/` (install-skills, vendor-config, skills sources, rules, overlays, scripts, global-config)

### 2.2 Remove catalog-only CI

Delete:

- `.github/workflows/vendor-drift.yml`  
  (drift lives in marketplace: `.github/workflows/vendor-drift.yml`)

### 2.3 Replace docs pointer

Replace `docs/ai/README.md` content with a short pointer, e.g.:

```markdown
# Agent catalog (moved)

The Cursor skills marketplace lives in
[AzerSoft-NC/azr-marketplace](https://github.com/AzerSoft-NC/azr-marketplace).

Install:

```bash
npx skills add AzerSoft-NC/azr-marketplace -g -a cursor
npx skills update -g
# rules: clone marketplace, then ai/install-rules.sh
```

Cutover procedure: [azr-marketplace docs/cutover-from-azr-infra.md](https://github.com/AzerSoft-NC/azr-marketplace/blob/main/docs/cutover-from-azr-infra.md).
```

### 2.4 README / layout

In root `README.md`:

- Remove `ai/` from the layout tree (or mark as removed)
- Change “Catalogue agents” link to the marketplace repo (keep `docs/ai/README.md` as local pointer)

### 2.5 CONTEXT.md glossary

Update **Infra** so it no longer owns `ai/`.

Replace **Agent catalog** / **Vendor pin** / **Skill allowlist** with pointers, e.g.:

```markdown
**Agent catalog**:
Cursor skills marketplace — repository `azr-marketplace` (Published pack + Skills CLI). Not in-tree here.
_Avoid_: `ai/` path in azr-infra, `azr-ai`, install-skills.sh on this repo
```

Remove or shorten Vendor pin / Skill allowlist here (full definitions stay in marketplace `CONTEXT.md`).

### 2.6 Architecture graph

In `context/architecture-graph.json`, retarget or remove nodes such as `ai.catalog` / `docs.ai` so they reference the external marketplace (or drop edges that implied in-tree ownership). Follow infra’s `map-architecture` skill/process if present.

### 2.7 CHANGELOG (infra)

Under Unreleased → Removed / Changed:

- Agent catalog moved to `azr-marketplace`; removed in-tree `ai/` and `vendor-drift` workflow
- Link ADR 0022 on marketplace

### 2.8 Historical ADRs in infra

Leave skill ADRs already in `context/adr/` as history, **or** add one-line “authoritative copy: azr-marketplace” on 0002/0004/0010/0011/0015/0020. Do not renumber. Prefer not rewriting long ADR bodies in the cutover PR.

### 2.9 Verify infra PR

- [ ] `rg 'ai/install-skills|ai/vendor-config|ai/scripts/check-vendor' ` returns nothing actionable (except changelog / archived notes)
- [ ] No workflow still calls `ai/scripts/check-vendor-drift.sh`
- [ ] Docs “Sommaire” still reaches the pointer page
- [ ] Platform `ci/` / `services/` untouched

---

## Phase 3 — After merge

- [ ] Announce: install path = marketplace; infra clone no longer installs skills
- [ ] Cloud Agent environments / snapshots that baked `azr-infra/ai/install-skills.sh` → rebuild with Phase 1 commands
- [ ] Marketplace maintainers only: pin bumps via `ai/sync-vendors.sh` in **this** repo
- [ ] Optional follow-up: publish rules via a Skills-CLI-compatible path so the rules clone is unnecessary

---

## Rollback

1. Revert the azr-infra cutover PR (restores `ai/`).
2. Machines can temporarily run restored `ai/install-skills.sh` again.
3. Keep marketplace repo; dual-running both installers risks skill overwrite — prefer one path.

---

## Ownership after cutover

| Concern | Repo |
|---------|------|
| Published skills pack, pins, sync, vendor-drift CI | `azr-marketplace` |
| Cursor rules (`.mdc`) sources + `install-rules.sh` | `azr-marketplace` |
| Platform CI, K3s, services, app onboarding docs | `azr-infra` |
| Install UX for humans/agents | Skills CLI + rules script (marketplace) |
