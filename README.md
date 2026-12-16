# CSED Repository Template

> **Stack-agnostic minimum conventions** for every [CSED (UC Merced)](https://github.com/csed-ucm) project.

This is the generic starting point for new CSED repositories — no language or
framework assumptions. Stack-specific extras live in the dedicated templates
(`angular-app`, `nextjs-app`, `fastapi-beanie-example`, `fastapi-beanie-template`).

## What this template gives you

- A **thin README** (this file) — just a front door, no project duplication.
- A standard **`docs/` page set** rendered by [Zensical](https://zensical.org) to `https://csed-ucm.github.io/<repo>/`.
- **`zensical.toml`** site config.
- **Copilot instructions** encoding CSED conventions (anti-reinvention, ADRs via Discussions, thin README).
- **Issue / PR templates**, minimum **CI**, and **docs deployment** workflows.
- **Discussion template** for ADR proposals (MADR).

## Using this template

1. **Create a repo from this template:** GitHub → *Use this template* →
   *Create a new repository*, or:
   ```sh
   gh repo create csed-ucm/<repo-name> --template csed-ucm/template --public
   ```
   (or `--private` as appropriate).
2. **Rename placeholders:** replace `{Project Name}`-style placeholders in
   `docs/`, `zensical.toml`, and `.github/copilot-instructions.md`.
3. **Fill in `docs/`** — the page skeletons describe what belongs in each page;
   the README stays thin.
4. **Add stack specifics** at your own pace (CI templates are placeholders).

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the PR flow and commit conventions.

## Links

- Docs site: <https://csed-ucm.github.io/template/>
- Repository: <https://github.com/csed-ucm/template>
- Wiki: <https://github.com/csed-ucm/template/wiki>
- Discussions: <https://github.com/csed-ucm/template/discussions>
- Standard templates (kb): <https://github.com/csed-ucm/kb/tree/main/templates>
- ADRs: <https://github.com/csed-ucm/template/discussions/categories/adrs>
