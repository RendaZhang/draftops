# ADR 0003: Single Agent with Tools First

- Status: Accepted
- Date: 2026-03-16

## Context

DraftOps will include AI-assisted writing capabilities such as:

- generate outline
- rewrite selection
- expand section
- compress paragraph
- refine tone
- summarize notes
- later research and editorial support

A design choice must be made about whether DraftOps should begin with:

1. a **multi-agent system**
   with specialized agents handing off work to one another,

or

2. a **single coordinating agent layer**
   with a defined set of tools / actions.

Because DraftOps is AI-enabled, a multi-agent architecture may appear attractive early. However, the product is still in its early phase and values controllability, clarity, and reviewability.

## Decision

DraftOps will begin with a **single agent with tools** approach.

In practice, this means DraftOps will model AI capabilities as explicit writing actions, coordinated by one primary execution layer rather than a network of specialized agents.

## Rationale

1. **The current product needs predictable behavior**
   Early users need AI actions to feel understandable and stable.

2. **Writing workflows are easier to reason about as actions**
   Users think in terms of:
   - generate outline
   - rewrite this section
   - compress this paragraph
   not in terms of agent routing.

3. **Debugging is much easier**
   A single-agent-with-tools model is easier to inspect, test, and refine than multi-agent delegation.

4. **The project is still discovering its action model**
   DraftOps should first learn what the right writing actions are before introducing richer agent topology.

5. **Human-in-the-loop editing is easier to preserve**
   Tool-shaped writing actions make it easier to expose explanation, scope, and proposed changes.

6. **Future evolution remains possible**
   If later phases truly need research agents, review agents, or workflow agents, they can be added from a stronger foundation.

## Consequences

### Positive

- simpler execution model
- easier reasoning about AI behavior
- easier testing and logging
- clearer mapping between UI actions and AI behavior
- better support for structured, reviewable outputs

### Negative

- less flexibility for highly autonomous workflows in early phases
- some later refactoring may be needed if complex orchestration becomes valuable
- fewer opportunities for early experimentation with specialized agent delegation

## Implications

DraftOps should model AI as explicit actions, not vague prompting.

Examples include:

- generateOutline
- rewriteSelection
- expandSection
- compressParagraph
- refineTone
- summarizeNotes

Each action should ideally support structured outputs such as:

- summary
- proposed_content
- explanation
- confidence
- scope

## Alternatives Considered

### Alternative A: Multi-Agent from the Beginning
Rejected because it increases complexity before the product’s action model is mature.

### Alternative B: Direct Model Calls Everywhere
Rejected because it would scatter AI behavior across the codebase and weaken consistency.

## Follow-Up

This ADR should influence:

- AI action contract design
- logging and tracing design
- prompt organization
- UI/UX mapping for writing actions
- future ADRs about workflow evolution
