# Contributing

CSED (UC Merced) — minimum conventions for every project, stack-agnostic.

## Using this template

Create a new repository from this template:

```sh
# GitHub UI: "Use this template" → Create a new repository
# or CLI:
gh repo create csed-ucm/<repo> --template csed-ucm/template --public
```

Then:

1. Replace `{Project Name}` / `{project}` placeholders in `README.md`,
   `docs/**`, `zensical.toml`, `.github/copilot-instructions.md`.
2. Fill in the `docs/` page set — each page has guidance in place.
3. Configure Pages: repository **Settings → Pages → Source: GitHub Actions**
   (the `docs.yaml` workflow deploys there).

## Workflow

1. Branch off `main`: `git switch -c feat/my-change`.
2. Commit with [Conventional Commits](https://www.conventionalcommits.org/):
   `type(scope): subject` — subject ≤ 80 chars (`docs:`, `feat:`, `fix:`, …).
3. Open a PR (`.github/PULL_REQUEST_TEMPLATE.md`).
4. Merge after review; CI + docs build run automatically.

## Conventions (from `.github/copilot-instructions.md`)

- **Thin README** — link to `docs/` and the wiki; no duplication.
- **ADRs via GitHub Discussions** (category *ADRs*, MADR template in
  `discussion-templates/ADR.md`, status `proposed`); materialize to `docs/adr/`
  with `scripts/adr-sync.py pull` (kb repo) after acceptance. Never hand-edit
  `docs/adr/`.
- **Anti-reinvention** — adopt best-of-breed open tools; build only the thin
  contract layer.
- **No student data** anywhere — use placeholders in docs, issues, and PRs.
