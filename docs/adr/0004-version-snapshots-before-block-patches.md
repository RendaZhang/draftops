# ADR 0004: Version Snapshots Before Block Patches

- Status: Accepted
- Date: 2026-03-16

## Context

DraftOps aims to help users develop articles like software.

This implies that document changes should be:

- visible
- reviewable
- recoverable
- incrementally managed

A key early design question is how DraftOps should represent editable history and AI-assisted changes.

Two main options are:

1. **Version snapshots first**
   Store document-level snapshots for important changes, with simple diff/revert support.

2. **Block-level patch model first**
   Represent changes as structured patches against sections, blocks, or ranges from the beginning.

A patch-based system may eventually provide more precise editing and review capabilities. However, it also introduces significantly more implementation complexity.

## Decision

DraftOps will start with **version snapshots** as the primary versioning model.

More granular block/range/patch-based editing may be introduced later if real product needs justify it.

## Rationale

1. **Snapshots are much simpler to implement correctly**
   They provide immediate value for recovery, comparison, and history without requiring a complex patch engine.

2. **The project first needs version awareness, not perfect editorial diffing**
   Early-stage users mainly need:
   - save important changes
   - compare before/after
   - revert if necessary

3. **Snapshots align well with MVP goals**
   They are sufficient to support:
   - AI-assisted rewrite proposals
   - checkpoint-style history
   - export and rollback confidence

4. **Patch systems add early complexity**
   A patch-first approach would require deeper investment in:
   - document range modeling
   - patch application semantics
   - merge rules
   - conflict handling
   - richer review UI

5. **Snapshots do not prevent later evolution**
   Patch-level editing can still be introduced after the document model and user workflows are more mature.

## Consequences

### Positive

- faster implementation
- clearer recovery behavior
- easier reasoning about history
- easier support for early revert and comparison
- good fit for MVP and early AI-assisted editing

### Negative

- less precise change tracking
- potentially heavier storage use than patch-only approaches
- limited fine-grained review capabilities in early phases

## Implications

DraftOps should treat snapshots as meaningful writing checkpoints.

Examples of when a snapshot may be created:

- after a major AI rewrite
- after accepting a section expansion
- before export
- after a user-triggered save checkpoint

A snapshot record should ideally capture:

- document identity
- version number
- content snapshot
- change summary
- timestamp

## Alternatives Considered

### Alternative A: Patch-First Versioning
Rejected for the current phase because implementation complexity is too high relative to immediate value.

### Alternative B: No Formal Version Model in Early Stages
Rejected because it conflicts with the core mission of developing articles like software.

## Follow-Up

This ADR should influence:

- document version schema
- AI action handling
- diff/revert UX
- future ADRs on review workflows and collaborative editing
