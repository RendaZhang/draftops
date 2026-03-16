# ADR 0002: Modular Monolith First

- Status: Accepted
- Date: 2026-03-16

## Context

DraftOps is in its initialization and early planning stage.

A key architecture decision is whether the project should begin with:

1. a **microservices-oriented architecture**, or
2. a **modular monolith** with clear internal boundaries.

DraftOps is expected to evolve over time and may later include:

- document management
- AI actions
- versioning
- export pipelines
- research workspace
- async processing
- collaboration features
- workflow orchestration

Because of this future scope, there is a temptation to optimize early for scale and separation.

However, DraftOps is still validating its core product direction and first MVP.

## Decision

DraftOps will start as a **modular monolith**.

This means:

- one repository
- one primary application boundary in the early phase
- one primary database
- clear internal domain/module boundaries
- no early microservice split

## Rationale

A modular monolith is the best fit for the current phase for the following reasons:

1. **The core product is still being validated**
   The project first needs to prove that the writing workflow is valuable before optimizing for scale or service independence.

2. **Early iteration speed matters more than distributed scaling**
   Product direction, AI action patterns, and document model details will likely change. A monolith supports faster iteration.

3. **The current problem is domain clarity, not service scaling**
   DraftOps needs to define boundaries such as:
   - documents
   - outlines
   - AI actions
   - versions
   - export
   - research
   These can be modeled cleanly within a monolith.

4. **Microservices would add complexity too early**
   Early service decomposition would increase:
   - deployment complexity
   - local development cost
   - debugging overhead
   - data consistency concerns
   - operational burden

5. **A modular monolith does not block future evolution**
   If internal boundaries are kept clean, later extraction of async workers or dedicated services remains possible.

## Consequences

### Positive

- faster local development
- easier debugging
- lower operational burden
- simpler data consistency model
- better fit for MVP iteration
- clear path toward later extraction

### Negative

- fewer hard runtime boundaries
- some risk of module leakage if discipline is weak
- future extraction work may still be needed if product scope grows substantially

## Implications

DraftOps should enforce modularity in code and documentation even while remaining a monolith.

This implies:

1. domain modules must be explicit
2. module contracts should be clear
3. internal coupling should be minimized
4. shared code should not become an unstructured dumping ground
5. async capabilities, when needed, should first be introduced as workers within the same system

## Initial Module Candidates

The modular monolith should evolve around early domain boundaries such as:

- documents
- outlines
- ai actions
- versions
- export
- shared

Later modules may include:

- research
- comments
- collaboration
- workflow

## Alternatives Considered

### Alternative A: Microservices from Day One
Rejected because it introduces high operational and architectural complexity before product validation.

### Alternative B: Unstructured Monolith
Rejected because it would make later evolution difficult and blur product/domain boundaries.

## Follow-Up

This ADR should guide:

- repository structure
- package/module naming
- MVP scope decisions
- future worker introduction strategy
- future ADRs about async evolution and collaboration
