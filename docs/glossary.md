Glossary

Purpose

This document defines the canonical terminology used throughout the Agentic Memory Project.

The goal of this glossary is to:

* establish stable vocabulary,
* reduce ambiguity,
* improve communication between humans and agents,
* and maintain conceptual consistency across architecture, prompts, schemas, and implementation.

Unless explicitly overridden, these definitions should be treated as authoritative within the repository.

⸻

Core Concepts

Memory

A persistent record of information captured or derived by the system.

Memory may include:

* raw captures,
* tasks,
* ideas,
* events,
* reflections,
* summaries,
* relationships,
* and contextual metadata.

Memory is broader than notes or documents.

⸻

Raw Memory

Immutable or minimally modified captured information originating from a source.

Examples:

* Slack messages,
* voice transcripts,
* uploaded files,
* meeting notes,
* pasted text,
* screenshots,
* links,
* and direct user input.

Raw memory is considered canonical historical data.

⸻

Derived Understanding

Agent-generated interpretations created from raw memory.

Examples include:

* summaries,
* embeddings,
* tags,
* classifications,
* entity extraction,
* prioritization scores,
* and synthesized reflections.

Derived understanding may evolve over time and should remain distinguishable from raw memory.

⸻

Capture

The act of ingesting information into the system.

Capture should prioritize:

* speed,
* low friction,
* and minimal interruption.

Capture does not require immediate organization or perfect structure.

⸻

Ingestion

The technical pipeline responsible for processing captured information.

Ingestion may include:

* transcription,
* normalization,
* enrichment,
* classification,
* metadata extraction,
* and storage.

Capture is user-facing.
Ingestion is system-facing.

⸻

Event

A timestamped occurrence recorded by the system.

Examples:

* idea captured,
* task created,
* task completed,
* meeting occurred,
* reflection generated,
* relationship inferred.

Events are foundational units of historical continuity.

⸻

Artifact

A stored unit of information produced or managed by the system.

Artifacts may include:

* markdown documents,
* structured records,
* reflections,
* summaries,
* embeddings,
* or generated outputs.

Artifacts may represent either raw memory or derived understanding.

⸻

Cognitive Concepts

Reflection

A process that analyzes accumulated memory to generate:

* summaries,
* insights,
* patterns,
* priorities,
* and synthesized understanding.

Reflection is considered a first-class system capability.

⸻

Synthesis

The process of combining multiple pieces of information into higher-order understanding.

Examples:

* connecting related ideas,
* summarizing recurring themes,
* generating strategic insights,
* identifying long-term patterns.

⸻

Serendipity

The resurfacing of unexpected but contextually valuable information.

Examples:

* forgotten ideas,
* related concepts,
* recurring themes,
* historical parallels,
* or unresolved opportunities.

Serendipity is considered a desired system behavior.

⸻

Contextual Recall

The ability to retrieve information relevant to the current situation, activity, or conversation.

Contextual recall extends beyond keyword search into:

* semantic similarity,
* temporal relevance,
* relationship awareness,
* and situational context.

⸻

Unresolved Loop

An unfinished commitment, decision, task, idea, or concern that remains cognitively active.

Examples:

* uncompleted tasks,
* unanswered questions,
* deferred decisions,
* abandoned projects,
* recurring concerns.

The system should help surface unresolved loops over time.

⸻

Organizational Concepts

Entity

A meaningful object identified within memory.

Examples:

* people,
* companies,
* projects,
* places,
* technologies,
* concepts,
* products.

Entities may be linked across memories and events.

⸻

Relationship

A meaningful connection between entities, memories, events, or artifacts.

Examples:

* person associated with project,
* idea related to meeting,
* task dependent on decision.

Relationships help enable contextual retrieval and synthesis.

⸻

Project

A bounded collection of goals, tasks, memories, discussions, and artifacts associated with a broader effort.

Projects may evolve over time and may contain multiple subprojects or workflows.

⸻

Task

A discrete actionable item intended for completion.

Tasks may contain:

* status,
* priority,
* dependencies,
* deadlines,
* contextual relevance,
* and associated entities or projects.

Tasks are a subset of memory, not a separate system.

⸻

Commitment

A promise, obligation, or responsibility inferred or explicitly stated by the user.

Commitments may or may not be formal tasks.

The system should prioritize preserving and resurfacing commitments.

⸻

System Concepts

Agent

An AI-driven process or workflow that performs reasoning or operational tasks within the system.

Examples:

* ingestion agents,
* reflection agents,
* prioritization agents,
* retrieval agents.

Agents are collaborators rather than authoritative decision-makers.

⸻

Workflow

A structured sequence of operations performed by humans, agents, or system components.

Examples:

* ingestion workflows,
* nightly reflection workflows,
* retrieval workflows,
* review pipelines.

⸻

Pipeline

A technical execution path that processes information through multiple stages.

Examples:

* capture → transcription → enrichment → storage,
* retrieval → ranking → summarization.

Pipelines are implementation-oriented.
Workflows are behavior-oriented.

⸻

Canonical Storage

The authoritative persistent storage layer for system memory.

Canonical storage should be:

* durable,
* inspectable,
* portable,
* and versionable.

Examples may include:

* markdown repositories,
* append-only logs,
* structured databases.

⸻

Embedding

A vector representation of information used for semantic similarity and contextual retrieval.

Embeddings are derived artifacts, not canonical memory.

⸻

Index

A derived structure optimized for retrieval or lookup.

Examples:

* vector indexes,
* metadata indexes,
* relationship graphs,
* search indexes.

Indexes may be regenerated from canonical storage.

⸻

Philosophy Terms

Cognitive Infrastructure

The combined architecture of:

* memory,
* retrieval,
* reflection,
* prioritization,
* and agent collaboration.

The project is fundamentally an effort to build cognitive infrastructure rather than a traditional productivity application.

⸻

Human-in-the-Loop

A design philosophy where humans retain final authority and oversight over important decisions and actions.

Agents assist rather than replace human judgment.

⸻

Compression

The reduction of large amounts of information into:

* abstractions,
* summaries,
* priorities,
* patterns,
* and actionable understanding.

Compression is considered a core source of long-term system value.

⸻

Repository Concepts

Decision Record

A lightweight historical document describing:

* a significant decision,
* the rationale behind it,
* alternatives considered,
* and consequences.

Decision records preserve architectural continuity across time.

⸻

Prompt

A reusable instruction template used by agents or workflows.

Prompts are treated as operational system components and should be versioned alongside code and schemas.

⸻

Schema

A formal definition of data structure and meaning.

Schemas define the shape and semantics of:

* events,
* tasks,
* artifacts,
* entities,
* and other system objects.

Schemas should evolve carefully over time.