# ADRs

Architecture decisions for this project are recorded as **ADR (Architecture
Decision Records)** — see the index below for accepted records.

## How ADRs work in CSED

- **Proposal & discussion happen in GitHub Discussions** (category **ADRs**),
  using the MADR discussion template (see
  [discussion-templates/ADR.md](https://github.com/csed-ucm/{project}/blob/main/discussion-templates/ADR.md)
  and the canonical [`kb/templates/adr-template.md`](https://github.com/csed-ucm/kb/blob/main/templates/adr-template.md))
  — status starts at `proposed`.
- After acceptance, materialize the ADR into this directory with
  `scripts/adr-sync.py pull` (kb repo), which generates a `NNNN-slug.md` file
  (MADR format) and regenerates this index.
- **Never hand-edit ADR files** — `docs/adr/` is generated content; edit via
  the Discussion or the sync script.

## How to propose an ADR

1. Open a new Discussion in **ADRs** category with the MADR template.
2. Link it from the PR implementing the decision.
3. After acceptance in the Discussion, run `scripts/adr-sync.py pull` to
   materialize.

## Index

| ADR | Status | Title | Discussion |
|---|---|---|---|
| *(none yet)* | | | |
