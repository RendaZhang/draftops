# DraftOps

> Status: Initialization and planning stage

**Develop high-quality articles like software.**

DraftOps is an open-source writing development environment for technical authors.

It is a **doc-first**, **human-in-the-loop** system for planning, structuring, drafting, revising, versioning, and exporting high-quality articles with AI-assisted editorial workflows.

---

## Why DraftOps

Most AI writing tools today fall into one of two categories:

- **chat-first tools**, where writing happens indirectly through conversation
- **one-click generators**, where speed is prioritized over control, structure, and reviewability

For technical authors, the real challenge is usually not “generate a lot of text quickly.”  
The real challenge is to develop an article in a structured, controllable, and repeatable way.

DraftOps is built for that workflow.

It aims to help technical authors:

- turn an idea into a workable outline
- write section by section
- revise specific parts instead of rewriting everything
- preserve meaningful versions
- keep writing grounded in structure and future research context
- export articles in formats suitable for technical publishing

---

## What DraftOps Is

DraftOps is:

- a **writing development environment**
- a **doc-first article workspace**
- a **human-in-the-loop AI writing system**
- a **structured workflow for article development**
- a project focused on helping users **develop articles like software**

In practice, DraftOps is being designed as a combination of:

- **Writing IDE**
- **Research Workspace**
- **Editor Agent**

---

## What DraftOps Is Not

DraftOps is **not**:

- a generic AI chatbot
- a one-click article generator
- a bulk SEO content machine
- a marketing copy factory
- a general-purpose productivity suite

The goal is not to automate authors away.

The goal is to help authors produce better long-form writing with more structure, control, iteration, and reviewability.

---

## Current Positioning

DraftOps is currently positioned as:

> **An open-source writing development environment for technical authors**

The initial focus is intentionally narrow and strong.

Current primary users include:

- engineers who write technical blogs
- tutorial authors
- architecture/article writers
- technical note organizers
- project retrospective writers

This focus may expand later, but the first phase is centered on **technical writing**.

---

## Core Product Principles

DraftOps is built around the following principles:

### 1. Doc-first
The document is the main workspace.  
AI interactions should support the document, not replace it as the center of the experience.

### 2. Human-in-the-loop
AI assists with planning, drafting, rewriting, and refinement.  
Humans stay in control of direction, judgment, and final decisions.

### 3. Structured writing over raw generation
DraftOps prioritizes:
- outlines
- sections
- revisions
- versions
- exportable writing artifacts

### 4. Section-based progress
Long-form writing should move forward section by section, not through repeated full rewrites.

### 5. Iterative evolution
Both product positioning and architecture are designed to evolve in phases.

---

## Initial MVP Direction

The first MVP is intentionally focused on the smallest useful writing loop.

### Planned MVP capabilities

- document creation and editing
- outline generation
- section-based AI writing assistance
- local rewrite actions
- version snapshots
- Markdown export

### Explicit non-goals for the current phase

- real-time collaboration
- complex review threads
- multi-agent orchestration
- advanced fact-check automation
- plugin marketplace
- bulk publishing pipelines
- enterprise permissions
- multi-tenant SaaS scope

---

## Architecture Direction

DraftOps follows an **iterative architecture evolution** strategy.

The early system is planned as a:

> **modular monolith with clear domain boundaries**

Early domain/module boundaries include:

- documents
- outlines
- ai actions
- versions
- export
- shared

The current direction is:

- keep runtime simple
- keep boundaries clear
- avoid premature microservices
- avoid premature workflow complexity
- evolve architecture only when real product needs justify it

---

## AI Direction

DraftOps does not start as a multi-agent demo project.

The initial AI approach is:

> **single agent layer with explicit writing tools/actions**

Examples of early writing actions include:

- generate outline
- rewrite selection
- expand section
- compress paragraph
- refine tone
- summarize notes

The system is intended to make AI behavior more understandable, reviewable, and easier to control.

---

## Versioning Direction

DraftOps treats article development as an iterative process.

Early versioning is planned around:

- meaningful document snapshots
- simple before/after comparison
- rollback-friendly writing checkpoints

The first goal is not perfect editorial diffing.

The first goal is to make article evolution visible and recoverable.

---

## Roadmap

DraftOps is planned to evolve in stages.

### Phase 0
Repository initialization and project definition

### Phase 1
MVP framing and architecture grounding

### Phase 2
Core writing flow MVP

### Phase 3
Research workspace and async evolution

### Phase 4
Collaboration and stateful editorial workflows

More details are documented in [`docs/roadmap.md`](./docs/roadmap.md).

---

## Documentation

Project documentation lives in [`docs/`](./docs).

Suggested reading order:

- [`docs/project-plan.md`](./docs/project-plan.md)
- [`docs/product-positioning.md`](./docs/product-positioning.md)
- [`docs/architecture-overview.md`](./docs/architecture-overview.md)
- [`docs/roadmap.md`](./docs/roadmap.md)

Architecture decisions are recorded in [`docs/adr/`](./docs/adr/).

Initial ADRs include:

- ADR 0001: Doc-First Product
- ADR 0002: Modular Monolith First
- ADR 0003: Single Agent with Tools First
- ADR 0004: Version Snapshots Before Block Patches

---

## Collaboration Model

DraftOps is designed to work well with role-based AI-assisted collaboration.

The repository includes an [`AGENTS.md`](./AGENTS.md) file defining the following collaboration roles:

- Development Role
- Testing Role
- Documentation Role
- Review and Release Role
- Execution Planning Role

These roles help keep planning, implementation, validation, and review aligned as the project evolves.

---

## Project Status

DraftOps is currently in the **initialization and planning stage**.

At this stage, the repository is focused on:

- project direction
- documentation structure
- architecture evolution
- roadmap clarity
- execution framing

The implementation phase comes after the project boundaries and initial documents are stabilized.

---

## Contributing

DraftOps is still in an early stage.

Early contributions are most useful in the following areas:

- product framing
- writing workflow design
- architecture clarity
- documentation refinement
- ADR review
- MVP scope sharpening

Please see [`CONTRIBUTING.md`](./CONTRIBUTING.md) once it is available and updated.

---

## Long-Term Vision

DraftOps begins as:

> **an open-source writing development environment for technical authors**

Over time, it may evolve into a broader platform for:

- structured knowledge writing
- research-backed long-form authoring
- collaborative editorial workflows
- reusable article development pipelines

But the long-term expansion should always remain consistent with the core mission:

> **Develop high-quality articles like software.**

---

## Repository Philosophy

When in doubt, DraftOps should favor:

- clarity over cleverness
- structure over chaos
- controllability over blind generation
- iteration over one-shot output
- writing quality over content volume

---

## License

MIT
