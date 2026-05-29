Development Workflow

Purpose

This document defines the standard development workflow for the Agentic Memory Project.

The goals of this workflow are to:

* maintain architectural coherence,
* support effective human-agent collaboration,
* encourage thoughtful iteration,
* reduce unnecessary complexity,
* and preserve long-term project continuity.

The workflow is intentionally lightweight and adaptable.

The objective is disciplined iteration rather than rigid process.

⸻

Core Development Philosophy

Development should prioritize:

* learning velocity,
* architectural clarity,
* incremental progress,
* and reflection-driven refinement.

The project should evolve through:

* observation,
* experimentation,
* synthesis,
* and iterative improvement.

The workflow should support both:

* exploratory prototyping,
* and durable long-term system evolution.

⸻

Primary Development Cycle

All significant work should generally follow this lifecycle:

Research
→ Plan
→ Execute
→ Review
→ Ship
→ Reflect

The process is iterative rather than strictly linear.

⸻

1. Research

Purpose

The research phase exists to:

* understand the problem space,
* identify constraints,
* evaluate alternatives,
* and gather relevant context before implementation.

⸻

Research Activities

Examples include:

* reviewing existing architecture,
* exploring comparable systems,
* investigating technologies,
* evaluating tradeoffs,
* examining prior decisions,
* and clarifying desired outcomes.

⸻

Research Outputs

Research may produce:

* notes,
* design sketches,
* tradeoff analysis,
* technical explorations,
* or implementation recommendations.

Not all research requires formal documentation.

⸻

2. Plan

Purpose

The planning phase translates understanding into a proposed implementation strategy.

Planning should:

* define scope,
* identify affected components,
* evaluate risks,
* and clarify execution sequencing.

⸻

Planning Expectations

Plans should generally answer:

* What problem is being solved?
* Why is this approach preferred?
* What components are affected?
* What assumptions exist?
* What tradeoffs are being accepted?
* How will success be evaluated?

⸻

Planning Artifacts

Depending on complexity, planning artifacts may include:

* lightweight implementation plans,
* technical design documents,
* architectural sketches,
* schema proposals,
* or decision records.

Small changes may only require brief written context.

⸻

3. Execute

Purpose

The execution phase implements the planned changes.

Execution should prioritize:

* clarity,
* modularity,
* maintainability,
* and alignment with project principles.

⸻

Execution Principles

Implementation should:

* preserve architectural boundaries,
* avoid premature optimization,
* remain understandable,
* and favor incremental progress.

Whenever practical:

* preserve traceability,
* maintain testability,
* and minimize hidden complexity.

⸻

Agent Collaboration During Execution

Agents may assist with:

* implementation,
* refactoring,
* documentation,
* testing,
* summarization,
* and code generation.

Human review remains important for:

* architectural decisions,
* safety-sensitive changes,
* strategic direction,
* and value judgments.

⸻

4. Review

Purpose

The review phase validates:

* correctness,
* architectural alignment,
* maintainability,
* and conceptual consistency.

Review is considered a critical part of the development process.

⸻

Review Questions

Review should consider:

* Does the implementation align with project principles?
* Does the design introduce unnecessary complexity?
* Are responsibilities clearly separated?
* Is the implementation understandable?
* Are naming and terminology consistent?
* Are important tradeoffs documented?
* Can future agents reason about this clearly?

⸻

Review Scope

Review may include:

* code review,
* architectural review,
* schema review,
* prompt review,
* workflow review,
* or operational review.

⸻

5. Ship

Purpose

Shipping makes completed work available for use, experimentation, or further iteration.

Shipping should occur incrementally and continuously whenever practical.

⸻

Shipping Philosophy

The project favors:

* small iterative releases,
* operational feedback,
* and evolutionary refinement.

Large irreversible rewrites should generally be avoided unless clearly justified.

⸻

Deployment Philosophy

Early deployments should prioritize:

* simplicity,
* observability,
* and iteration speed.

Operational complexity should grow gradually and intentionally.

⸻

6. Reflect

Purpose

Reflection evaluates:

* what worked,
* what failed,
* what was learned,
* and how the system should evolve.

Reflection is considered a first-class development activity.

⸻

Reflection Questions

Examples:

* Did the implementation solve the intended problem?
* Did the design increase or reduce complexity?
* What friction emerged?
* What assumptions proved incorrect?
* What patterns are recurring?
* What should be simplified?
* What should be automated later?
* What architectural lessons were learned?

⸻

Reflection Outputs

Reflection may produce:

* follow-up tasks,
* revised principles,
* architecture adjustments,
* implementation improvements,
* or new decision records.

⸻

Development Artifacts

Documentation Hierarchy

The repository distinguishes between several types of documents:

Vision Documents

Define:

* long-term goals,
* philosophy,
* and system intent.

Examples:

* vision.md
* principles.md

⸻

Architecture Documents

Define:

* system topology,
* subsystem boundaries,
* and conceptual structure.

Examples:

* system architecture
* retrieval architecture
* memory architecture

⸻

Design Documents

Define:

* implementation approaches,
* component designs,
* interfaces,
* and technical tradeoffs.

⸻

Decision Records

Capture:

* important architectural decisions,
* rationale,
* alternatives,
* and consequences.

Decision records preserve historical continuity.

⸻

Workflow Documents

Define:

* operational processes,
* development lifecycle,
* and collaboration patterns.

⸻

Branching and Change Management

Incremental Development

Development should favor:

* small focused changes,
* isolated experiments,
* and iterative refinement.

⸻

Branching Philosophy

Branches should generally represent:

* a focused feature,
* architectural experiment,
* or bounded implementation effort.

Long-lived divergent branches should generally be avoided unless strategically necessary.

⸻

Commit Philosophy

Commits should:

* remain understandable,
* communicate intent clearly,
* and preserve meaningful implementation history.

Small logical commits are preferred over large ambiguous commits.

⸻

Human-Agent Collaboration Model

Agents as Collaborative Contributors

Agents are treated as:

* implementation collaborators,
* reasoning assistants,
* documentation assistants,
* and synthesis tools.

Agents are not treated as authoritative decision-makers.

⸻

Human Responsibilities

Humans remain responsible for:

* strategic direction,
* values,
* prioritization,
* architectural judgment,
* and final approval.

⸻

Agent Responsibilities

Agents may assist with:

* coding,
* summarization,
* planning,
* documentation,
* architecture analysis,
* testing,
* and reflection generation.

⸻

Collaboration Principles

Effective collaboration requires:

* explicit context,
* stable terminology,
* clear constraints,
* and structured documentation.

The repository itself functions as shared cognitive context between humans and agents.

⸻

Architectural Decision Guidance

The project should generally favor:

* simplicity over sophistication,
* composability over coupling,
* transparency over opacity,
* iteration over perfection,
* and durability over convenience.

When uncertain:

* prefer reversible decisions,
* preserve optionality,
* and avoid unnecessary complexity.

⸻

Project Evolution Philosophy

The system is expected to evolve continuously over time.

The architecture should support:

* replacement of components,
* experimentation,
* changing technologies,
* and evolving workflows.

No individual implementation detail should be treated as permanently fixed.

The long-term goal is not static completion.

The goal is sustained improvement of the cognitive system over time.