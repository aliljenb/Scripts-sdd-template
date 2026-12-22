# Design

## Overview

<!-- One paragraph: the technical approach. Reference proposal.md and the specs
     for why and what; don't restate them. -->

## Decisions

<!-- Key choices with rationale and alternatives considered (why X over Y). -->

## Domain Model

> Pure business logic, no framework or I/O imports.
> Lives under `src/<python_module>/domain/<aggregate_name>/`.
> Delete any subsection this change doesn't need.

- Bounded context:
- Capability (spec) implemented:

### Aggregates

<!-- Only if a real consistency boundary is needed. One aggregate = one
     transactional boundary. -->

- **[AggregateName]** - root: `[EntityName]`

### Entities

| Entity | Identity | Key attributes | Invariants | Requirement |
|--------|----------|----------------|------------|-------------|
|        |          |                |            |             |

### Value Objects

| Value Object | Attributes | Validation rules | Requirement |
|--------------|------------|------------------|-------------|
|              |            |                  |             |

### Domain Events

| Event (past tense) | Raised when | Carries |
|--------------------|-------------|---------|
|                    |             |         |

### Domain Exceptions

| Exception | Raised when |
|-----------|-------------|
|           |             |

### Repository Interfaces (ports)

- `[AggregateName]Repository`: `get(id)`, `add(entity)`, ...

## Application Layer (Use Cases)

> Orchestrates domain objects; no business rules, no direct I/O.
> Lives under `src/<python_module>/application/<aggregate_name>/`.

### Commands

| Command | Input DTO | Domain objects touched | Output |
|---------|-----------|------------------------|--------|
|         |           |                        |        |

### Queries

| Query | Input | Output DTO |
|-------|-------|------------|
|       |       |            |

### DTOs

## Infrastructure

> Lives under `src/<python_module>/infrastructure/`.

### Persistence

### Repository Implementations (adapters)

## API Layer

> Lives under `src/<python_module>/api/`.

| Method | Path | Command/Query | Request schema | Response schema |
|--------|------|---------------|----------------|-----------------|
|        |      |               |                |                 |

## Frontend Design

<!-- Only if this change has UI. -->

| Component | Responsibility | Consumes (API/state) |
|-----------|----------------|----------------------|
|           |                |                      |

## Single Responsibility Check

<!-- One row per new or changed module/class. One sentence, no "and"/"or". -->

| Module/Class | Single responsibility |
|--------------|-----------------------|
|              |                       |

## Testing Strategy

<!-- Mirrors src/ under tests/. Domain tests need no mocks or infrastructure. -->

## Risks / Trade-offs

<!-- [Risk] -> Mitigation -->

## Open Questions

<!-- Only unknowns that won't change the specs, approach or tasks. Omit if none. -->
