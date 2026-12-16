# Architecture

> **Template skeleton** — replace `{...}` with real design content and
> diagrams. Prefer Mermaid sources in-page; keep reusable `.mmd` files under
> `docs/` (see the [diagrams page](diagrams.md)).

## System context (C4, level 1)

```mermaid
graph LR
    User["{User / Actor}"] --> Sys["{Project}\n{one-line description}"]
    Sys --> Dep["{External dependency}"]
```

## Containers (C4, level 2)

```mermaid
graph TB
    subgraph project["{Project}"]
        App["{Container, e.g. Web App}"]
        API["{Container, e.g. API server}"]
        DB["{Data store, e.g. Postgres}"]
    end
    User["{User}"] --> App
    App --> API
    API --> DB
```

## Data flow

1. {step}
2. {step}

## Deployment topology

{Where it runs, pods/containers, ingress, external services. See
[infrastructure.md](infrastructure.md).}

## Key decisions

Architecture decisions are recorded as ADRs — see
[`adr/index.md`](adr/index.md). Start here before proposing changes.
