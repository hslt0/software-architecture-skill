# Artifact consistency contract

Use only the artifact types that serve the requested plan. This reference defines consistency, not a required collection of registers, tables, or diagrams.

## Identity and minimal records

Preserve the project's naming scheme. If none exists, examples include:

| Artifact | Example | Useful fields |
| --- | --- | --- |
| Product or operational goal | GOAL-01 or BR-01 | Outcome, metric, baseline/target, horizon, verification |
| Rule or invariant | RULE-01 | Condition and required behavior |
| Capability or epic | E1 | Scope, result, dependencies |
| Story or requirement | US-01 or REQ-01 | Role/caller, behavior, value, priority, release |
| Scenario or use case | UC-01 | Preconditions, trigger, flow, alternatives, result |
| Acceptance criterion | US-01 AC-1 | Conditions and observable expected result |
| Nonfunctional requirement | NFR-01 | Metric/condition, target, environment, verification |
| Design | DESIGN-01 or WF-01 | Screen/state, command/API/file contract, protocol, or model |
| Architecture unit | C4-API or MOD-CORE | Responsibility, owned state, interfaces, dependencies |
| Verification | TC-01 | Subject, conditions, action, expected result, status |
| Outcome verification | TC-G01 | Measurement of the corresponding goal |
| Change request | CR-01 | Reason, affected IDs, impact, estimate, decision status |

Do not reuse an ID for different meanings. If older documents use the same prefix for requirements and rules, record an explicit mapping without silently changing the original meaning. Distinguish a screen identifier from a storage technology or similarly named module. Count aliases as the same artifact unless they represent genuinely separate records.

A separate machine-readable registry is optional. Existing tables or project tools may already hold IDs, sources, statuses, and relationships adequately.

## Status and evidence

Keep these concepts separate:

- Assumed or proposed.
- Agreed requirement or design.
- Implemented behavior.
- Planned, executed, passed, or failed verification.
- Achieved product or operational outcome.

Writing a document does not establish approval or implementation. A component diagram does not demonstrate an NFR. A successful integration call does not establish the outcome it is intended to support.

For persistence and recovery, distinguish exception cleanup, crash recovery, atomic visibility, and durability. A `finally` block does not run after forced termination or power loss; atomic replacement alone does not prove power-loss durability. Define the intended failure model, platform assumptions, restart behavior, and a check that exercises that failure, rather than claiming a stronger guarantee from a weaker mechanism or test.

## Relationships

A traceability row can connect a goal/requirement, story or scenario, design, responsible component, and verification with a short expected result. Include epics or code references if they exist. Relationships may be many-to-many; do not link every requirement to every goal merely to fill the table.

Technical work can be justified by an NFR, rule, risk, or supported capability. It does not need a fabricated revenue target. When a lightweight plan has no formal epic/story taxonomy, trace the actual requirements and scenarios rather than manufacturing one.

Check that:

1. Every referenced artifact exists with the stated meaning.
2. The design supports the actual behavior or component contract.
3. Relevant dependencies and background work have responsible components.
4. Verification checks the claimed result, not just the presence of a screen or endpoint.
5. Links can be followed backward and forward for impact analysis.

For a goal expressed as an outcome metric, add an outcome check when functional tests only verify mechanisms. Transferring a document does not measure the time required to complete the surrounding workflow. Ratios need a defined denominator and period; before/after timing needs comparable measurement boundaries.

Without a graphical UI, reference a real command/API/file/protocol contract or state model. If a design or check is missing, identify the gap and how to close it rather than inventing an identifier.

Code references must point to existing paths and symbols. A proposed module name is a planning artifact, not a verified repository location.

## Coverage

Define the scope before reporting a percentage: selected release requirements, NFRs, or the nodes of an explicitly defined graph.

- Requirement coverage: requirements with the necessary complete links / requirements in scope.
- Artifact coverage: linked nodes / all nodes in the defined graph model.
- Passed-test coverage: calculated separately using actual execution results.

Count unique, typed IDs with explicit aliases resolved. Repeating a container in several rows does not create several nodes. Count screen variants separately only if they are defined as separate artifacts.

Complete documentation links do not mean complete implementation. Do not claim full coverage while in-scope requirements lack a design or verification, or while relevant dependencies lack an owner. A small plan can state its concrete gaps without calculating a percentage at all.

## Estimates and totals

Keep story points relative to a reference item. Do not add story points, person-hours, and calendar duration into one total.

Define included work and units: analysis, interface, implementation, integration, verification, migration, or content creation as applicable. Calendar duration depends on staffing, availability, and dependencies; it is not simply total effort.

Check line items, release totals, reserves, and periods. For changes, distinguish moved work from additional work and avoid counting already-budgeted scope twice.

RICE comparisons need the same reach period, declared impact/confidence scales, and equivalent effort scope. ROI needs defensible benefits and costs. Label assumptions and uncertainty instead of presenting invented savings as observed facts.

For provider costs, state checked-price dates, currency, billing period, configuration, and excluded services. Keep baseline estimates, estimates with contingency, and actual spending distinct. Do not sum different currencies without an explicit conversion basis.
