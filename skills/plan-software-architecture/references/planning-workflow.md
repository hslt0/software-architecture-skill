# Planning workflow

Use the sections that change the decision or satisfy the requested deliverable. They are not a fixed checklist of documents. Keep a small project small, and deepen the plan around real uncertainty and risk.

## Outcomes and boundaries

Identify the problem, intended users or callers, useful outcome, environment, and scope exclusions. Summarize the product vision in a few sentences when needed.

Define important goals through observable outcomes. Where useful, include a baseline, proposed target, measurement method, and time horizon. Do not fabricate a baseline or savings claim. Goals need not be commercial: developer usability, a playable game loop, device reliability, or reduced operational effort can be appropriate outcomes.

Identify outcomes that depend on an external system, human process, or organization. A successful integration call does not prove that the end-to-end outcome has improved.

## Evidence, stakeholders, and unknowns

Identify roles, interests, authority, conflicts, and sources of domain knowledge. Use a stakeholder matrix or personas only if they explain consequential differences. Distinguish research findings from hypothetical users and proposed interviews.

Inspect relevant existing artifacts and code. Separate current behavior, agreed requirements, proposed changes, and assumptions. Ask about missing constraints that would change the solution; keep minor unknowns as explicit assumptions rather than blocking all work.

## Scenarios and scope slices

Describe the path from a user need or caller request to a useful result. A journey map or story map can help with a product flow; a request/data flow may be more useful for a library or background process.

Group capabilities into coherent areas or epics when useful. User stories should identify a role, action, and benefit; keep technical tasks and NFRs distinct but connected. A short project does not need artificial epics or a fixed number of stories.

Define a usable MVP or vertical slice. Check the prerequisites, core behavior, result, and failure handling needed to complete it. A disconnected set of screens is not a complete slice. Preserve agreed release boundaries and identify changed scope explicitly.

Detail key scenarios with preconditions, triggers, success results, alternatives, and material exceptions. Use concise acceptance criteria or Given/When/Then examples where they clarify behavior. Consider authorization, conflicting updates, retries, cancellation, and integration failures only when relevant.

Keep entity identity and state transitions consistent across the flow. A retry or recovery path must not silently create a duplicate entity or reopen a completed operation.

## Design and communication models

Choose a model for the question:

- User flow or wireframes for interface structure and interactions.
- Sequence diagrams for exchanges between actors or components.
- State machines for lifecycle, gameplay, workflow, or device behavior.
- Data-flow diagrams for transformations and trust boundaries.
- BPMN for substantial business processes with distinct roles and handoffs.

Do not create every notation. Each diagram should resolve an uncertainty or communicate a decision. Label future-release elements so that a proposed design is not mistaken for implemented functionality.

For software without a graphical UI, use a real design artifact such as a command contract, public API, file format, protocol, or state model. Do not invent a screen to fill a traceability column.

## Quality requirements

Select the quality attributes that matter to this product. State a metric, threshold or acceptance condition, workload/environment, measurement boundary, and verification method. Label unvalidated thresholds as proposed targets.

Examples of relevant dimensions:

- Interactive services: latency percentiles under a stated load, availability boundary and period, recovery objectives.
- Local tools: startup time, memory, offline operation, filesystem integrity, platform compatibility.
- Games: frame time or turn-response budget on defined hardware, simulation/state consistency, save integrity, loading, and content constraints.
- Libraries: API compatibility, correctness, supported runtimes, resource usage, cancellation, and error semantics.
- Embedded systems: deadlines, memory and power limits, device failure behavior, and recovery.

Do not copy targets from unrelated projects. Verify the applicability and current edition of a standard before making a specific compliance claim. A design mechanism is not proof that a quality target has been met.

## Architecture, state, and interfaces

Describe the system boundary, actors/callers, and external dependencies. Use C4 context/container views when useful. A small application may honestly contain one process and local files, with internal modules shown separately; do not turn modules into fictional network services.

Assign responsibilities and state ownership. Identify important entities and relationships, sources of truth, persistence boundaries, and operations requiring atomicity or consistency. Add an ERD or schema only when it clarifies the design.

For consequential interfaces, define direction, data, invocation mechanism or protocol, access requirements, and failure behavior. Distinguish enqueueing work, execution, acknowledgment, and actual delivery. Include background processing, file/object storage, external providers, and trust boundaries when present.

For a game, connect the core loop to simulation rules, input, presentation, progression, saves, and content. Decide who owns authoritative state; multiplayer architecture is relevant only when multiplayer is in scope. Do not assume an engine, an entity-component system, or an online backend without justification.

Connect each important NFR to a design choice and verification. Explain alternatives for costly or difficult-to-reverse choices. Record concise decision notes when useful; avoid a formal ADR for every detail.

For existing software, distinguish current architecture, target architecture, compatibility requirements, and migration steps. Verify referenced repository paths and symbols.

## Priorities, estimates, and cost

Use the planning vocabulary already used by the project. If MoSCoW is useful, declare its horizon and justify priorities through outcomes and dependencies. Won't means outside that horizon, not necessarily permanent rejection. Other prioritization approaches are acceptable when better suited to the task.

Estimate the work that helps the user make a decision. If using story points, choose a reference item and explain relative effort, complexity, and risk; do not convert points into hours using a universal rate. Do not extrapolate an estimated subset to the entire backlog without a stated method.

Keep effort, staffing, and calendar duration separate. Define the work included in an estimate, its units, uncertainty, and dependencies. Specify hours per person-week when using that conversion.

Add a cost model only when requested or consequential. Distinguish implementation, operations, support, and external services. Verify current provider prices when they inform a real choice. State the currency, period, configuration, assumptions, and exclusions. No cloud bill does not imply zero development or support cost.

Use RICE or ROI when suitable data makes it useful. Comparisons require the same horizon, units, and work scope; do not compare one feature's full implementation with only another feature's backend effort. Do not invent benefits to fill a formula.

## Traceability and change

Use a compact mapping or RTM that connects outcomes/requirements to scenarios, design, components, and checks. Add epics, stories, rules, code references, or cross-cutting NFR links when those artifacts exist. See [artifact-contract.md](artifact-contract.md) for IDs, statuses, estimates, and coverage.

If a graph is also requested, reconcile it with the mapping rather than simplifying away real dependencies. Keep proposed tests distinct from executed tests.

For a change-impact request, follow the affected goals, requirements, state/data, interfaces, designs, components, and checks. Estimate additional work, scheduling effects, cost, and risk. Moving already-budgeted work between releases need not increase the total budget; distinguish relocation from added work or replanning. A proposed approval decision is not an approval already received.

## Implementation sequence and review

Order the work around consequential unknowns, a useful end-to-end slice, MVP acceptance, and later scope. Include experiments or benchmarks where the architecture depends on an untested assumption.

Before delivery, walk the main flow and important failure paths through the design. Reconcile names, IDs, dependencies, releases, estimates, and totals. Confirm that important NFRs and outcomes have appropriate checks. Identify remaining gaps and the decision or evidence needed to resolve each material one.
