# Diagrams

> **Template skeleton** — gallery of project diagrams. Prefer Mermaid sources
> in-page; keep reusable `.mmd` files under `docs/`.

## Use Case Diagram (UCD)

```mermaid
flowchart LR
    User{{"{User}"}} --> UC1("{Use case 1}")
    User --> UC2("{Use case 2}")
```

## Context / C4

See [architecture.md](architecture.md#system-context-c4-level-1).

## ERD (if data model exists)

```mermaid
erDiagram
    ENTITY1 {
        int id PK
    }
    ENTITY2 {
        int id PK
    }
    ENTITY1 ||--o{ ENTITY2 : "relates"
```

## Sequence

See [use-cases.md](use-cases.md).

## State

```mermaid
stateDiagram-v2
    [*] --> StateA
    StateA --> StateB : event
    StateB --> [*]
```
