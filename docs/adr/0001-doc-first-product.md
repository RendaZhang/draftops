# ADR 0001: Doc-First Product

- Status: Accepted
- Date: 2026-03-16

## Context

DraftOps is positioned as an open-source writing development environment for technical authors.

A key early product decision is whether the system should be primarily:

1. **chat-first**  
   where conversation is the main workspace and the document is secondary,

or

2. **doc-first**  
   where the document is the main workspace and conversational interactions only assist document progress.

This decision affects:

- user interaction model
- editor design
- AI action design
- versioning behavior
- research integration
- future collaboration model

For DraftOps, the core mission is:

> Develop high-quality articles like software.

This implies a writing workflow centered around structure, revision, versioning, and incremental improvement, rather than purely conversational generation.

## Decision

DraftOps will adopt a **doc-first** product model.

The document is the primary workspace.  
Chat, prompts, and AI interactions are supportive interfaces that operate on the document, its structure, and its current writing goals.

## Rationale

A doc-first model better supports the DraftOps mission for the following reasons:

1. **Long-form writing is document-centered**
   High-quality technical articles are developed around outlines, sections, revisions, and editorial structure. These are more naturally represented in a document than in a chat thread.

2. **Document structure must remain visible**
   Technical authors need to see and manipulate headings, sections, code blocks, notes, and article flow directly.

3. **Local editing is more important than generic conversation**
   Users often want to:
   - rewrite a section
   - expand one paragraph
   - compress a subsection
   - improve a heading
   rather than ask for a brand-new full article.

4. **Versioning is more natural in a document workflow**
   If DraftOps is to support article development like software, it must preserve document revisions, not just chat history.

5. **Research and evidence should attach to writing**
   Future research, evidence cards, and editorial workflows should connect to the document and its sections, not float independently in conversation.

6. **Human-in-the-loop is stronger in a doc-first system**
   The user remains in control when AI produces proposals against explicit document ranges or sections.

## Consequences

### Positive

- clearer writing workflow
- stronger support for long-form technical writing
- better alignment with section-based revision
- easier future support for versions, review, and export
- more natural fit for structured editorial workflows

### Negative

- requires a stronger editor and document model earlier
- conversational UX becomes secondary, which may feel less familiar to chat-oriented users
- some simple “ask and get text” interactions may need extra product design effort to feel smooth

## Implications

The following product and architecture implications follow from this decision:

1. The editor is a first-class system component.
2. AI actions should target document scope:
   - whole document
   - section
   - block
   - selection
3. Versioning should be centered on document changes.
4. Future research workflows should connect to document context.
5. Chat must not become the primary source of truth for writing state.

## Alternatives Considered

### Alternative A: Chat-First Writing Tool
Rejected because it makes long-form article development less controllable and less structured.

### Alternative B: Hybrid with Equal Priority
Rejected for the current phase because it weakens focus and creates ambiguity in product direction.

## Follow-Up

This ADR should influence:

- editor and document model design
- AI action contract design
- versioning strategy
- README and product documentation language
