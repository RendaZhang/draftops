# Contributing to DraftOps

Thank you for your interest in DraftOps.

DraftOps is an open-source writing development environment for technical authors.  
Its core mission is:

> **Develop high-quality articles like software.**

This project is currently in the **initialization and planning stage**, so the most valuable contributions right now are those that improve:

- product clarity
- architecture clarity
- writing workflow design
- documentation quality
- execution framing

At this stage, DraftOps is not yet optimizing for feature volume.  
It is optimizing for **direction, boundaries, and a strong foundation**.

---

## 1. Before You Contribute

Before contributing, please read the following documents first:

- [`README.md`](./README.md)
- [`AGENTS.md`](./AGENTS.md)
- [`docs/project-plan.md`](./docs/project-plan.md)
- [`docs/product-positioning.md`](./docs/product-positioning.md)
- [`docs/architecture-overview.md`](./docs/architecture-overview.md)
- [`docs/roadmap.md`](./docs/roadmap.md)
- [`docs/adr/`](./docs/adr/)

These documents define the current scope, direction, and decision boundaries of the project.

If your proposed contribution conflicts with them, the contribution should first be discussed before implementation.

---

## 2. Current Project Stage

DraftOps is currently in:

> **Initialization and planning**

This means the repository is currently focused on:

- defining the product clearly
- framing the MVP correctly
- documenting architecture boundaries
- recording key decisions
- preparing for phased execution

This also means the project is **not yet** prioritizing:

- broad implementation work
- advanced infrastructure
- feature expansion for its own sake
- premature complexity

---

## 3. What Kind of Contributions Are Most Helpful Right Now

The most helpful contributions at the current stage include:

### 3.1 Documentation improvements
Examples:
- clarifying wording
- improving structure
- fixing inconsistencies
- sharpening product language
- improving readability of plans and ADRs

### 3.2 Product framing feedback
Examples:
- identifying scope drift
- improving the definition of the target user
- refining MVP boundaries
- strengthening non-goals
- improving the explanation of why DraftOps exists

### 3.3 Architecture clarity feedback
Examples:
- improving module boundaries
- identifying premature complexity
- strengthening evolution plans
- clarifying contracts and responsibilities

### 3.4 Execution planning improvements
Examples:
- refining milestone order
- improving phase sequencing
- identifying missing dependencies
- improving milestone acceptance thinking

### 3.5 Small, well-scoped foundational proposals
Examples:
- repository structure proposals
- docs organization proposals
- naming consistency proposals
- low-risk planning artifacts

---

## 4. Contributions That Should Usually Wait

At the current stage, the following types of contributions should usually be discussed before being implemented:

- large-scale feature additions
- complex infrastructure setup
- microservices architecture proposals
- multi-agent orchestration systems
- collaboration systems
- plugin systems
- enterprise auth / permissions
- speculative future abstractions
- broad product repositioning

This does not mean these ideas are bad.  
It means they may be **too early** relative to the current stage.

---

## 5. Core Principles for Contributions

All contributions should respect the following principles.

### 5.1 Protect the core mission
DraftOps exists to help users **develop high-quality articles like software**.

Contributions should strengthen one or more of the following:

- structure
- controllability
- reviewability
- iteration
- writing quality

### 5.2 Respect the current phase
Do not optimize for a much later phase unless the current phase clearly requires it.

### 5.3 Prefer clarity over cleverness
Clear and maintainable proposals are preferred over impressive but hard-to-reason-about designs.

### 5.4 Keep scope explicit
If a contribution expands scope, that expansion should be named clearly.

### 5.5 Avoid turning DraftOps into a generic AI writing tool
DraftOps is not intended to become:
- a generic chatbot
- a one-click content generator
- a bulk SEO machine
- a vague “AI writer” product

### 5.6 Favor incremental progress
Small, reviewable contributions are preferred over large, speculative changes.

---

## 6. How to Propose Changes

For now, contributions should follow a lightweight process.

### 6.1 For documentation or small structural fixes
You can usually open a PR directly if the change is:

- small
- clearly aligned with current documents
- non-disruptive
- easy to review

### 6.2 For directional, architectural, or scope changes
Please open an issue or discussion first if the change affects:

- product positioning
- architecture direction
- roadmap sequencing
- ADR-level decisions
- MVP boundaries
- repository-wide conventions

These changes should be discussed before implementation.

---

## 7. How to Write Useful Proposals

A useful proposal should usually answer these questions:

1. What problem does this solve?
2. Why is this important now?
3. Which current phase does it belong to?
4. What existing document or ADR does it relate to?
5. Does it expand project scope?
6. What is explicitly out of scope?

If these are unclear, the proposal will be harder to review well.

---

## 8. Pull Request Expectations

If you open a pull request, try to keep it:

- focused
- phase-aware
- easy to review
- aligned with current documentation

A good PR description should include:

- what changed
- why it changed
- which document / issue / ADR it relates to
- whether scope changed
- what still remains out of scope

---

## 9. Commit Message Suggestions

You do not need a complex commit style right now, but these prefixes are recommended:

- `docs:` documentation updates
- `docs(adr):` ADR additions or updates
- `chore:` repository setup / housekeeping
- `plan:` planning or roadmap-related updates
- `refactor:` structural improvement without behavior change
- `feat:` new user-facing capability
- `test:` testing-related additions or changes

Examples:

```bash
docs: refine product positioning language
docs(adr): add single-agent-with-tools decision
chore: initialize repository structure
plan: update roadmap milestone descriptions
````

---

## 10. Role-Based Collaboration

DraftOps includes an [`AGENTS.md`](./AGENTS.md) file that defines role-oriented collaboration for AI-assisted project work.

Current roles include:

* Development Role
* Testing Role
* Documentation Role
* Review and Release Role
* Execution Planning Role

Contributors working with AI are encouraged to keep these role boundaries clear when preparing plans, docs, reviews, and implementation proposals.

---

## 11. When in Doubt

When unsure whether a contribution is a good fit, ask:

1. Does this help DraftOps remain a writing development environment?
2. Does this improve structure, control, reviewability, or iteration?
3. Is this useful for the current phase?
4. Is this grounded in the current roadmap?
5. Does this keep the project focused on technical authors?

If the answers are mostly “no,” the contribution is probably too early, too broad, or off-track.

---

## 12. Early Contribution Priorities

If you want a simple way to help right now, these are especially valuable:

* improve wording in core docs
* tighten scope and non-goals
* identify inconsistencies across README/docs/ADR
* improve roadmap clarity
* improve architecture boundary clarity
* suggest better execution sequencing
* help make the project easier for future contributors to understand

---

## 13. Code of Collaboration

Please contribute with:

* respect
* patience
* clarity
* good faith
* willingness to discuss tradeoffs

DraftOps is being built iteratively.
A contribution can be valuable even if it is small, as long as it improves clarity and direction.

---

## 14. Final Reminder

DraftOps is not trying to become everything at once.

It is being built step by step, with deliberate scope control.

The best contributions help the project become:

* clearer
* more focused
* more structured
* more reviewable
* more useful to technical authors

Thank you for helping shape DraftOps.
