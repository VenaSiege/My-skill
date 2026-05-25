---
name: generate-project-context
description: Generate or refresh a repository-level CONTEXT.md by analyzing the current codebase structure, inferring the active technology stack, and identifying architecture constraints. Use when Codex needs to understand an unfamiliar project before planning changes, writing ADRs, reviewing architecture, onboarding into a repo, or documenting module boundaries and runtime assumptions.
---

# Generate Project Context

## Overview

Analyze the repository first, then write or update `CONTEXT.md` as a concise working document for future engineering tasks.
Prefer evidence from the repo itself over assumptions, and mark non-obvious conclusions as inference.

## Workflow

1. Inspect the repository root and identify the real source of truth.
Read top-level manifests, entry points, framework configs, environment files, docs, ADRs, and the main source directories.
Treat `README.md` as helpful but non-authoritative if it disagrees with code.

2. Filter noise before drawing conclusions.
Ignore dependency caches, virtual environments, build outputs, generated artifacts, and editor metadata unless they materially affect runtime behavior.
Typical low-signal directories include `.git/`, `node_modules/`, `venv/`, `dist/`, `build/`, `.next/`, `.idea/`, and `__pycache__/`.

3. Build a structural map of the codebase.
Identify:
- primary entry points
- major source directories or packages
- infrastructure and config locations
- docs that define intended architecture
- output directories where the project writes artifacts

4. Infer the technology stack from evidence.
Use dependency manifests and code imports to determine:
- primary language and version clues
- framework or SDK choices
- package managers and runtime tools
- external services and APIs
- data formats, storage choices, and automation tools

5. Identify architecture constraints.
Look for constraints in:
- ADRs and docs
- deployment and runtime files
- environment-variable usage
- synchronous vs asynchronous execution style
- plugin or tool registration patterns
- explicit warnings, TODOs, or comments around boundaries
- user-facing operational assumptions such as local-only execution, single-process design, fixed providers, or manual testing expectations

6. Distinguish facts from inference.
State direct facts plainly.
Prefix weaker conclusions with `Inference:` when the repo implies a pattern but does not state it directly.
If the evidence is conflicting, say so instead of normalizing it away.

7. Write or refresh `CONTEXT.md`.
Follow the structure in [references/context-template.md](references/context-template.md).
Keep the document concise, operational, and architecture-oriented.
Do not paste large code blocks.

## Reading Order

Use this priority order unless the repo suggests otherwise:

1. Root manifests and lockfiles
2. Main entry points
3. Core source directories
4. Configuration and environment files
5. ADRs and docs
6. Supporting scripts and output folders

## Evidence Checklist

Capture enough evidence to support each part of `CONTEXT.md`:

- Code structure: what files or directories own the main flow
- Stack: what language, libraries, frameworks, and tools are actually in use
- Runtime model: CLI, server, worker, browser automation, batch job, library, or hybrid
- Integration points: external APIs, databases, filesystems, queues, browsers, or cloud services
- Constraints: decisions that narrow future implementation choices
- Gaps: mismatches between docs and code, partial refactors, or planned architecture changes

## Output Standard

Write `CONTEXT.md` for engineers and agents, not for marketing.
Prefer short sections and direct statements.
Use bullets when enumerating modules, constraints, or risks.
Avoid detailed code snippets and avoid implementation trivia that will age quickly.

If `CONTEXT.md` already exists:
- preserve valid project-specific language
- update stale sections
- remove claims no longer supported by the repo
- avoid duplicating content already covered elsewhere unless it is needed for orientation

## Project-Specific Adaptation

Adapt the document shape to the repo:
- For small scripts or utilities, focus on entry points, dependencies, and operational assumptions.
- For application repos, focus on modules, boundaries, runtime flows, and integration points.
- For monorepos, include workspace layout and shared contracts.
- For repos with ADRs, align the constraints section with those decisions and note any code drift.

## Deliverable

Produce a `CONTEXT.md` that at minimum covers:
- project purpose
- repository structure
- inferred technology stack
- runtime and integration model
- architecture constraints
- current risks, inconsistencies, or likely next refactor boundaries

When the evidence is thin, keep the document short and explicitly note the uncertainty.
