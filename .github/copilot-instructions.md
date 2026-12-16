# CSED Template — Copilot Instructions

> Generic CSED conventions for every project (stack-agnostic). Customize
> `{Project Name}`; keep the rules — they are the CSED standard.

## Sources of truth (read before proposing changes)

*   **Docs / specs:** [`docs/index.md`](docs/index.md) and the page set under
    `docs/` (rendered by Zensical); [`zensical.toml`](zensical.toml).
*   **Wiki:** the project wiki (clone at `wiki/`, remote `csed-ucm/<repo>.wiki.git`)
    — thin front door for humans and agents.
*   **ADRs:** [`docs/adr/index.md`](docs/adr/index.md) — MADR format; **read
    before proposing architecture changes**; decisions are proposed/accepted
    in GitHub Discussions (category *ADRs*), then materialized via
    `scripts/adr-sync.py` (kb repo).
*   **Templates:** [`kb/templates/`](https://github.com/csed-ucm/kb/tree/main/templates)
    — the canonical template set for all csed-ucm projects.

## Rules

*   **Anti-reinvention rule (never strafe):** adopt best-of-breed open tools
    per modality (Docling, GROBID, Trafilatura, WhisperX, Monolith, …) as
    *dependencies* — never rebuild an engine. What we build is the **thin
    contract layer** only: schema + adapters + ingestion/sync service. External
    note/task tools (AppFlowy, Docmost, SiYuan, Logseq, Joplin, Vikunja, Plane,
    …) are replaceable *surfaces* and are never the source of truth — the
    fabric (ArangoDB + vector index + ledger) stays canonical.
*   Do **not** duplicate project info into the README — it stays thin; point
    to `docs/` and the wiki.
*   New ADR: create a Discussion (MADR template in
    `discussion-templates/ADR.md`, status `proposed`); after acceptance, run
    `scripts/adr-sync.py pull` to materialize to `docs/adr/`.
*   `docs/adr/` is generated content — never hand-edit ADR files; edit via the
    Discussion or the sync script.
*   Diagrams: Mermaid; keep sources in `docs/`.
*   **No student data** in the repo, docs, or issues — use placeholders.
*   Commits follow **Conventional Commits** (see `CONTRIBUTING.md`).

## Conventions

*   Keep the README thin — links, not content.
*   Frontmatter per docs page (see `docs/index.md`).
*   Stack-specific setup lives in the project, not in this template.
