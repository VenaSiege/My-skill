---
name: adr-keeper
description: Keep Architecture Decision Records updated during code changes.
---

# ADR Keeper

Use this skill whenever a coding task may affect architecture.

## Workflow

1. Read `CONTEXT.md`.
2. Read all existing ADR files under `docs/adr/`.
3. Complete the requested code or architecture task.
4. Decide whether the change requires an ADR.
5. Create a new ADR if the change affects:
   - framework choice
   - database choice
   - module boundaries
   - data flow
   - deployment model
   - AI agent workflow
   - external dependency
   - compatibility constraints
6. Do not create ADRs for small bug fixes or local refactoring.
7. If replacing an old decision:
   - mark the old ADR as `Superseded`
   - create a new ADR referencing the old one
8. End with:
   - Code changes summary
   - ADR changes summary
   - Whether any architecture decision still needs human confirmation