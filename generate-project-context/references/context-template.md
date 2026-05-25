# CONTEXT.md template

Use this structure as a starting point and trim sections that do not add value.

## Project Overview

- What the project does
- Who or what uses it
- Current maturity or scope if visible from the repo

## Repository Structure

- Main entry points
- Core source directories or modules
- Config and environment files
- Docs or ADR locations
- Output or artifact directories that matter operationally

## Technology Stack

- Primary language and runtime
- Main frameworks or SDKs
- Dependency management approach
- Tooling and automation
- External services or third-party APIs

## Runtime Model

- CLI, server, job runner, browser automation, library, or mixed model
- Main execution flow from input to output
- Persistence and file I/O behavior

## Architecture Constraints

- Explicit ADR decisions
- Strong coupling points
- Provider lock-in or fixed integrations
- Process model constraints such as single-process or sync-first
- Operational constraints such as manual testing, local env dependence, or generated outputs

## Current Risks And Drift

- Docs/code mismatches
- Partial refactors or unstable boundaries
- Areas likely to grow or require modularization

## Working Notes

- Short list of practical cautions for future changes
- Mark uncertain claims with `Inference:`
