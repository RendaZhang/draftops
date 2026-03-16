# DraftOps Docs

Welcome to the DraftOps documentation hub.

DraftOps is an open-source writing development environment for technical authors.  
Its core mission is:

> **Develop high-quality articles like software.**

This `docs/` directory exists to keep product direction, architecture evolution, execution planning, and key decisions aligned as the project grows.

---

## Current Status

DraftOps is currently in the **initialization and planning stage**.

At this stage, the documentation is primarily focused on:

- clarifying the product direction
- defining MVP boundaries
- documenting architecture principles
- recording key early decisions
- preparing for phased execution

This means the docs are currently more strategy- and structure-oriented than implementation-oriented.

---

## Recommended Reading Order

If you are new to DraftOps, read the documents in this order:

### 1. Project Plan
[`project-plan.md`](./project-plan.md)

Start here if you want the highest-level view of the project.  
This document explains:

- what DraftOps is
- why it exists
- what the current phase is
- what the current goals and non-goals are
- how product and architecture will evolve

### 2. Product Positioning
[`product-positioning.md`](./product-positioning.md)

Read this next to understand:

- who DraftOps is for
- what user problems it is trying to solve
- how it differs from generic AI writing tools
- what its current market entry focus is
- how its positioning may expand over time

### 3. Architecture Overview
[`architecture-overview.md`](./architecture-overview.md)

Read this to understand:

- why DraftOps uses iterative architecture evolution
- why it starts with a modular monolith
- what the key module boundaries are
- what architecture complexity is intentionally delayed
- how the system is expected to evolve over time

### 4. Roadmap
[`roadmap.md`](./roadmap.md)

Read this to understand:

- what the project phases are
- what each phase should and should not include
- how the project decides when to move to the next stage
- what is “now”, “next”, and “later”

### 5. ADRs
[`adr/`](./adr/)

Read these to understand the most important early project decisions and why they were made.

---

## Document Map

### Core Planning Documents

#### [`project-plan.md`](./project-plan.md)
The main project plan and execution framing document.

Use this document to understand:
- the core mission
- current phase priorities
- non-goals
- MVP framing
- product and architecture evolution strategy

#### [`product-positioning.md`](./product-positioning.md)
Defines who DraftOps is for and what it is trying to become.

Use this document to understand:
- target users
- target scenarios
- value proposition
- product boundaries
- positioning evolution

#### [`architecture-overview.md`](./architecture-overview.md)
Defines the high-level architecture direction.

Use this document to understand:
- architecture principles
- modular monolith reasoning
- AI integration philosophy
- versioning direction
- long-term architecture evolution

#### [`roadmap.md`](./roadmap.md)
Defines how the project is expected to move phase by phase.

Use this document to understand:
- project sequencing
- milestone logic
- phase boundaries
- execution priorities

---

## ADR Index

The `adr/` directory contains architecture and product decision records.

These records exist to answer:

- what decision was made
- why it was made
- what alternatives were considered
- what consequences follow from the decision

### Current ADRs

#### [`adr/0001-doc-first-product.md`](./adr/0001-doc-first-product.md)
Decision: DraftOps is a **doc-first** product.

This ADR explains why the document is the primary workspace and why chat is only a supporting interaction model.

#### [`adr/0002-modular-monolith-first.md`](./adr/0002-modular-monolith-first.md)
Decision: DraftOps starts as a **modular monolith**.

This ADR explains why the project avoids early microservices and instead prioritizes clear internal boundaries.

#### [`adr/0003-single-agent-with-tools.md`](./adr/0003-single-agent-with-tools.md)
Decision: DraftOps starts with a **single agent layer with explicit tools/actions**.

This ADR explains why DraftOps does not begin as a complex multi-agent system.

#### [`adr/0004-version-snapshots-before-block-patches.md`](./adr/0004-version-snapshots-before-block-patches.md)
Decision: DraftOps starts with **version snapshots** before adopting a more complex block/patch model.

This ADR explains why simple, recoverable versioning is prioritized over early fine-grained diff systems.

---

## How the Docs Relate to the Rest of the Repository

The docs in this directory work together with the following root-level files:

### [`../README.md`](../README.md)
The repository homepage.

This is the best entry point for first-time visitors who want a quick overview of the project.

### [`../AGENTS.md`](../AGENTS.md)
Defines role-based AI collaboration rules.

This is especially useful when working with DraftOps using agent-assisted planning, implementation, testing, review, or documentation workflows.

### [`../CONTRIBUTING.md`](../CONTRIBUTING.md)
Defines how contributors should participate in the project, especially during the current early stage.

---

## Documentation Principles

DraftOps documentation should follow these principles:

### 1. Clarity over decoration
Documents should be useful, readable, and specific.  
Avoid writing documents that look complete but do not guide real decisions.

### 2. Phase awareness
Every document should be aware of the current maturity of the project.  
Do not describe future ambitions as if they are already implemented.

### 3. Consistency across documents
README, project plan, positioning, roadmap, ADRs, and contribution rules should not contradict one another.

### 4. Stable terminology
Prefer consistent terms for key ideas such as:
- doc-first
- human-in-the-loop
- technical authors
- writing development environment
- modular monolith
- version snapshots
- AI actions

### 5. Explicit boundaries
Documents should clearly say both:
- what the project is doing
- what the project is not doing right now

---

## Suggested Future Docs

The current docs set is intentionally small and foundational.

As DraftOps evolves, the following documents may be added later:

- `mvp-scope.md`
- `phase-1-execution-plan.md`
- `data-model.md`
- `api-overview.md`
- `module-boundaries.md`
- `testing-strategy.md`
- `release-strategy.md`
- `prompt-design.md`
- additional ADRs

These documents should only be added when they become useful, not just to make the repository look more complete.

---

## How to Use These Docs During Execution

When planning or reviewing work in DraftOps, use the docs in the following way:

- use `project-plan.md` to check overall alignment
- use `product-positioning.md` to protect product focus
- use `architecture-overview.md` to protect system boundaries
- use `roadmap.md` to determine whether something belongs to the current phase
- use ADRs to avoid reopening already-settled foundational decisions without reason

If a proposed change conflicts with existing docs, the conflict should be made explicit rather than ignored.

---

## Current Documentation Priority

At the current stage, the highest-value documentation work is:

- improving clarity
- tightening scope
- reducing ambiguity
- documenting decisions
- preparing for clean execution

The goal is not to create a huge docs tree immediately.

The goal is to create a documentation system that keeps DraftOps focused while it begins to grow.

---

## Final Reminder

These docs are here to protect the core mission of DraftOps:

> **Develop high-quality articles like software.**

When in doubt, the documentation should help answer:

- does this strengthen structure?
- does this improve controllability?
- does this improve reviewability?
- does this support iterative writing?
- does this still serve technical authors well?

If not, the project may be drifting.
