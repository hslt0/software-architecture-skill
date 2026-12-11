---
name: plan-software-architecture
description: "Plan or review software architecture by connecting product goals, requirements, system boundaries, design decisions, implementation slices, and verification. Use for new projects, architecture evolution, and consistency reviews across existing project materials. Do not use for routine code fixes without a design request."
---

# Plan Software Architecture

Produce an implementation-oriented plan whose scope, requirements, architecture, and verification agree. Adapt the method to the product, its maturity, and the question being asked. A small game, a library, an offline tool, and a distributed service do not need the same architecture or documentation.

## Choose the scope and depth

- For a broad planning task, read [planning-workflow.md](references/planning-workflow.md) and use the relevant sections. They describe decision dependencies, not a mandatory set of documents.
- Read [artifact-contract.md](references/artifact-contract.md) when creating or reviewing requirements, traceability, estimates, or coverage claims.
- Read [deliverables.md](references/deliverables.md) when output expectations are unspecified for substantive planning, or when a document, report, diagram package, or repository file is requested.

For a focused question or review, work only on the relevant part. Default to concise decisions, short contracts, meaningful quality targets, and enough traceability to explain the plan. Do not turn a small MVP into a complete software requirements specification. Expand details when they affect boundaries, technology choices, state, acceptance, or an explicit request for a full specification. Do not invent extra stories or diagrams to meet a fixed count.

Use the user's requested language, otherwise the conversation language, for user-facing explanations, questions, progress messages, and handoff. Apply any separately requested document language to that document. These English instructions do not require English output.

## Work in the available agent environment

Resolve supporting file paths relative to the directory containing this `SKILL.md`, regardless of its installation location. Use the host's available file, search, question, document, and diagram capabilities; no particular vendor, tool name, or external service is required. `agents/openai.yaml` is optional Codex interface metadata and is not needed to follow this workflow.

If asynchronous questions are unavailable, ask in the normal conversation. Complete independent reasoning in the current response where useful, then wait for any required answer. Do not claim to continue background work without an actual capability to do so.

Inspect local files and generate artifacts only when the environment supports those operations. If a source, format, renderer, or integration is unavailable, state the limitation and provide the useful analysis possible from accessible evidence. Do not invent source inspection, generated files, or verification results. Offer an alternative format when needed rather than silently substituting it.

## Establish context and output expectations

For substantive planning, first resolve the deliverable. Reuse an explicit chat-only or document request. Otherwise, ask once: "Would you like the plan only in chat or also as a document?" A language or word limit alone does not resolve this choice. If questions are only possible in conversation, put this question near the start of the response and then provide useful independent planning. Do not wait silently or create an unrequested file.

If a document is wanted, clarify only the missing format, language, destination, and required template or structure in one short question. Do not repeat settled choices or ask a document-preference question for a brief explanation or focused review. Read [deliverables.md](references/deliverables.md) for the relevant artifact workflow.

Use supplied requirements, existing project documents, and the available repository before asking for information they already contain. For an existing codebase, inspect its actual structure and local instructions. Treat reference documents as evidence; distinguish a binding brief from a sample that may be incomplete.

Identify the intended outcome, users or callers, main flow, target platform, project stage, and consequential constraints. Ask about missing facts that materially change the design, such as offline operation, hardware limits, data residency, or a required integration. Continue independent work while waiting. Record less consequential unknowns as assumptions with their consequences.

Preserve established IDs, goals, metrics, release boundaries, and technology constraints. Flag contradictions and propose the smallest explicit change. Do not silently replace the user's product or expand the MVP.

## Design for the actual software

Let scenarios, data, quality requirements, deployment conditions, and risks drive the architecture. Start with the simplest structure that meets them. Justify additional processes, services, brokers, replicas, and external dependencies with concrete needs.

Do not assume every product needs a web server, accounts, a database, or cloud hosting. Use commands and file contracts for a CLI, public API contracts for a library, device interfaces and timing constraints for embedded software, and gameplay/state/content boundaries for a game. Use wireframes where a user interface needs them. A C4 container is a runtime or data-storage unit, not necessarily a Docker container.

Show component responsibilities, data ownership, important contracts, and behavior under relevant failures. Qualify reliability guarantees by the failure model, such as exceptions, forced process termination, or power loss, and pair them with representative checks. Compare alternatives when uncertainty or a costly decision warrants it; avoid technology catalogs. Distinguish the architecture being proposed from the system that exists and from a migration plan.

## Keep decisions and evidence connected

Maintain consistent references between goals, requirements, scenarios, design, components, and checks. A small plan may use a compact mapping rather than separate registers and diagrams. When both an RTM and a graph are supplied, they must represent the same dependencies, including background work and external systems.

Define measurable nonfunctional requirements (NFRs) with conditions and verification. Proposed targets, documented links, and architecture diagrams are not evidence of achieved performance or test success. Separate functional verification from checks of product or operational outcomes.

Distinguish proposed, agreed, implemented, and verified work. Do not invent interviews, approvals, benchmarks, cost savings, or completed tests. Reference code only through existing, verified paths and symbols; otherwise use explicitly planned modules or containers.

## Finish with an actionable result

Check that the main MVP flow reaches a useful result, important requirements have a responsible design/component and a way to verify them, and IDs, releases, assumptions, units, and totals agree. State real gaps instead of filling them with fictitious links.

Deliver the decisions, rationale, implementation sequence, and material open questions at the requested level of detail. For a review, distinguish findings from changes actually made. Planning does not by itself request implementation, external issue creation, messages, service purchases, deployment, or publication.
