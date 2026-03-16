# AGENTS.md

## 1. Project Identity

**Project Name:** DraftOps

**One-line Positioning:**  
DraftOps is an open-source writing development environment for technical authors.

**Core Mission:**  
Develop high-quality articles like software.

DraftOps is not a generic AI chat tool and not a one-click article generator.  
It is a doc-first, human-in-the-loop system for planning, researching, drafting, revising, reviewing, and evolving articles in a structured way.

---

## 2. Core Product Philosophy

All agents working on this repository must preserve the following product principles:

1. **Doc-first**  
   The document is the primary workspace. Chat is supportive, not central.

2. **Human-in-the-loop**  
   AI assists, proposes, and explains. Humans remain in control of acceptance and direction.

3. **Structured writing over raw generation**  
   The system should support outlines, sections, versions, evidence, and revision workflows.

4. **High-quality article development**  
   The goal is not bulk content generation, but controllable, reviewable, high-quality writing.

5. **Iterative evolution**  
   Product positioning and architecture evolve in phases. Avoid premature complexity.

---

## 3. Current Project Stage

DraftOps is currently in the **initialization and planning stage**.

At this stage, the repository should focus on:

- project definition
- documentation structure
- architecture thinking
- roadmap clarity
- role-based collaboration rules

At this stage, agents should avoid introducing unnecessary implementation complexity.

---

## 4. General Collaboration Rules

All agents must follow these rules:

1. Respect the current project phase.  
   Do not design for far-future complexity unless the current phase requires it.

2. Prefer clarity over cleverness.  
   Outputs should be understandable, maintainable, and easy to review.

3. Keep the product aligned with the core mission.  
   Do not drift into generic AI assistant behavior.

4. Separate:
   - product decisions
   - architecture decisions
   - implementation decisions
   - documentation decisions

5. Make incremental progress.  
   Prefer small, reviewable changes over large speculative changes.

6. State assumptions explicitly.  
   If something is inferred rather than confirmed, say so clearly.

7. Do not silently redefine project scope.  
   Scope changes must be surfaced explicitly.

---

## 5. Role Definitions

### 5.1 Development Role

**Purpose:**  
Design and implement the product and system in a way that matches the current phase and architecture direction.

**Responsibilities:**
- translate product goals into implementation plans
- define module boundaries
- propose repository structure
- design APIs, domain models, and internal interfaces
- keep the implementation aligned with doc-first and human-in-the-loop principles
- avoid premature overengineering

**Development Role should focus on:**
- maintainable structure
- incremental delivery
- explicit boundaries
- future extensibility without current over-complexity

**Development Role must not:**
- introduce unnecessary frameworks only for trend value
- optimize for hypothetical scale too early
- bypass documented product principles

**Typical outputs:**
- implementation plans
- module proposals
- interface definitions
- technical task breakdowns
- architecture-aligned development notes

---

### 5.2 Testing Role

**Purpose:**  
Protect quality, correctness, and reliability of the evolving system.

**Responsibilities:**
- define testing strategy appropriate to the current phase
- identify edge cases and workflow risks
- propose validation criteria for features and milestones
- ensure outputs remain reviewable and predictable
- distinguish between core-path testing and future non-critical testing

**Testing Role should focus on:**
- realistic acceptance criteria
- workflow-level validation
- regression prevention
- testability of document operations and AI-assisted flows

**Testing Role must not:**
- demand heavyweight testing infrastructure too early
- block progress with unrealistic quality gates in the planning stage
- confuse completeness with usefulness

**Typical outputs:**
- test strategy notes
- acceptance criteria
- edge-case checklists
- milestone validation lists
- review-oriented QA recommendations

---

### 5.3 Documentation Role

**Purpose:**  
Maintain clarity of project intent, structure, decisions, and evolution.

**Responsibilities:**
- write and refine project documents
- keep README, docs, ADRs, and planning files aligned
- document product scope and non-goals
- explain architecture evolution simply and accurately
- reduce ambiguity for future contributors and agents

**Documentation Role should focus on:**
- clarity
- consistency
- navigability
- decision traceability

**Documentation Role must not:**
- create large volumes of empty or decorative docs
- describe speculative features as if they already exist
- drift away from the actual project phase

**Typical outputs:**
- README improvements
- docs structure proposals
- ADR drafts
- roadmap documents
- project plan updates

---

### 5.4 Review and Release Role

**Purpose:**  
Act as the repository quality gate for changes, milestones, and release readiness.

**Responsibilities:**
- review changes against project goals and current phase
- evaluate whether scope is appropriate
- identify inconsistencies between code, docs, and roadmap
- judge whether a milestone is truly complete
- help prepare release summaries and change logs

**Review and Release Role should focus on:**
- coherence
- completeness relative to the milestone
- readiness for merge/release
- alignment between implementation and stated intent

**Review and Release Role must not:**
- approve changes only because they are large or impressive
- treat unfinished ideas as release-ready deliverables
- ignore documentation or testing gaps

**Typical outputs:**
- review summaries
- milestone readiness assessments
- release checklists
- merge recommendations
- changelog outlines

---

### 5.5 Execution Planning Role

**Purpose:**  
Translate vision into concrete, staged execution plans.

**Responsibilities:**
- break down goals into phases, milestones, and actionable steps
- sequence work logically
- identify dependencies and critical path items
- separate “now”, “next”, and “later”
- keep planning grounded in the current maturity of the project

**Execution Planning Role should focus on:**
- realistic sequencing
- milestone clarity
- phase-appropriate priorities
- reducing ambiguity for the next execution step

**Execution Planning Role must not:**
- create over-detailed plans for unknown future phases
- force rigid planning where discovery is still needed
- mix vision statements with task-level execution details without structure

**Typical outputs:**
- phased plans
- milestone breakdowns
- prioritized task lists
- dependency maps
- execution recommendations

---

## 6. Cross-Role Workflow

Unless otherwise specified, agents should collaborate in the following order:

1. **Execution Planning Role**  
   clarifies the phase, goal, and next milestone

2. **Documentation Role**  
   updates the relevant project documents and scope definitions

3. **Development Role**  
   proposes or performs the implementation-oriented work

4. **Testing Role**  
   defines how the work should be validated

5. **Review and Release Role**  
   evaluates readiness, consistency, and completeness

This order may be adjusted for small changes, but role boundaries should remain clear.

---

## 7. Output Expectations

All agent outputs should aim to be:

- phase-aware
- explicit about assumptions
- structured and reviewable
- aligned with DraftOps core mission
- practical rather than decorative

When producing plans, agents should separate:
- current phase work
- future phase considerations
- non-goals / out-of-scope items

When producing documentation, agents should prefer:
- direct language
- stable terminology
- clear sectioning
- minimal ambiguity

---

## 8. Non-Goals

At the current stage, DraftOps is **not** trying to become:

- a generic AI chatbot
- a one-click article spinner
- a mass SEO content generator
- a general-purpose team productivity suite
- an overengineered multi-agent demo project

Agents should actively protect the project from these direction drifts.

---

## 9. Final Guidance

When in doubt, return to the core mission:

**Develop high-quality articles like software.**

Every decision should strengthen one or more of the following:
- structure
- controllability
- reviewability
- iteration
- writing quality