# ADR Format

ADRs live in `context/adr/` and use sequential numbering: `0001-slug.md`, `0002-slug.md`, etc.

Create the `context/adr/` directory lazily — only when the first ADR is needed. Prefer `context/adr/`; if the project already uses legacy `docs/adr/`, keep writing there.

## Keep ADRs light

ADRs are decision notes, not design docs. Match short accepted ADRs in the repo (style reference: [ADR 0022](../../../context/adr/0022-extract-catalog-from-azr-infra.md)): one lead paragraph, then only short sections that earn their place.

- Prefer roughly one screen of reading. Cut filler.
- No default Status / Context / Decision / Consequences skeleton.
- Lists beat prose when listing reasons or rejects.
- Do not invent heading taxonomies. When a section is needed, use a plain name: **Why**, **Rejected**, or one concrete shape section (e.g. **Cutover shape**).

## Template

```md
# ADR NNNN — {Short title}

{1-3 sentences: what's the context, what did we decide, and why.}
```

That's the minimum. An ADR can be a single paragraph. The value is recording *that* a decision was made and *why* — not filling out sections.

## Optional sections

Only when they add information the lead does not already say:

- **Why** — short bullets when several independent reasons matter
- **Rejected** — only non-obvious rejects worth stopping from recurring
- One named shape section (e.g. **Cutover shape**) — only for a concrete procedure or layout the decision implies

Most ADRs need none of these. Never pad with empty or restated sections.

## When a decision is obsolete

Active `context/adr/` stays a short list of **current** decisions — not a museum of half-archived siblings.

When a new ADR contradicts or replaces an earlier one:

1. **Write the successor** as the next sequential number. Note briefly that it supersedes ADR-NNNN (title or path is enough).
2. **Prefer retire (delete)** the obsolete file. Git history keeps the old text; do not leave a dead copy "just in case."
3. **Only if** the old rationale is still useful *and* is not restated in the successor: move it to `context/adr/archive/NNNN-slug.md` (create `archive/` lazily). Do **not** leave `*_ARCHIVED.md` in the active directory.
4. Update in-repo links that pointed at the old path.
5. Tell the user what was retired or moved, and which ADR replaces it.

Never edit an obsolete ADR in place to flip its meaning. Never accumulate `_ARCHIVED` clutter next to live ADRs.

When cleaning an existing `*_ARCHIVED.md` sibling: delete it if the successor already carries the decision; otherwise move into `archive/` and drop the `_ARCHIVED` suffix.

## Numbering

Scan top-level `context/adr/` for the highest existing number and increment by one. Ignore the `archive/` subdirectory and any leftover `*_ARCHIVED.md`.

## When to offer an ADR

All three of these must be true:

1. **Hard to reverse** — the cost of changing your mind later is meaningful
2. **Surprising without context** — a future reader will look at the code and wonder "why on earth did they do it this way?"
3. **The result of a real trade-off** — there were genuine alternatives and you picked one for specific reasons

If a decision is easy to reverse, skip it — you'll just reverse it. If it's not surprising, nobody will wonder why. If there was no real alternative, there's nothing to record beyond "we did the obvious thing."

### What qualifies

- **Architectural shape.** "We're using a monorepo." "The write model is event-sourced, the read model is projected into Postgres."
- **Integration patterns between contexts.** "Ordering and Billing communicate via domain events, not synchronous HTTP."
- **Technology choices that carry lock-in.** Database, message bus, auth provider, deployment target. Not every library — just the ones that would take a quarter to swap out.
- **Boundary and scope decisions.** "Customer data is owned by the Customer context; other contexts reference it by ID only." The explicit no-s are as valuable as the yes-s.
- **Deliberate deviations from the obvious path.** "We're using manual SQL instead of an ORM because X." Anything where a reasonable reader would assume the opposite. These stop the next engineer from "fixing" something that was deliberate.
- **Constraints not visible in the code.** "We can't use AWS because of compliance requirements." "Response times must be under 200ms because of the partner API contract."
- **Rejected alternatives when the rejection is non-obvious.** If you considered GraphQL and picked REST for subtle reasons, record it — otherwise someone will suggest GraphQL again in six months.
