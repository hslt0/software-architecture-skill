# Software Architecture Planning Skill

A reusable Codex skill for planning and reviewing software architecture. It connects goals, requirements, scenarios, design decisions, implementation slices, and verification without imposing a particular stack or documentation process.

The method adapts to web applications, services, desktop and mobile software, games, command-line tools, libraries, and embedded systems. It can start from an idea or work with existing requirements and source code.

## What it helps with

- Define scope, assumptions, constraints, and a useful MVP or vertical slice.
- Turn important flows into scenarios, contracts, and acceptance criteria.
- Set measurable quality requirements and identify responsible components.
- Explain system boundaries, state ownership, interfaces, and architectural tradeoffs.
- Connect requirements to design and verification through lightweight mappings or an RTM.
- Plan implementation and assess consequential changes, estimates, and costs.

The skill scales its output to the request. It does not require a business canvas, a fixed number of stories, every diagram notation, or a full specification for a small project. It does not assume cloud hosting, accounts, microservices, or a graphical UI.

## Repository layout

```text
skills/
  plan-software-architecture/
    SKILL.md
    agents/openai.yaml
    references/
      planning-workflow.md
      artifact-contract.md
      deliverables.md
```

The skill is self-contained and contains no project-specific source documents or personal report templates.

## Install

Copy the `skills/plan-software-architecture` directory into your Codex skills directory:

- `$CODEX_HOME/skills/` when `CODEX_HOME` is configured.
- Otherwise, `~/.codex/skills/`.

The resulting skill directory should contain `SKILL.md` directly. The repository's README is not part of the installed skill payload.

## Use

Invoke `$plan-software-architecture` and describe the product, its constraints, and the decision you need help with.

Examples:

```text
Use $plan-software-architecture to plan a small offline inventory tool.
Keep the MVP focused and explain persistence, failure handling, and verification.
```

```text
Use $plan-software-architecture for a single-player 2D game.
Focus on the gameplay loop, state ownership, saves, and a playable vertical slice.
```

```text
Use $plan-software-architecture to review this repository's current design
and propose an incremental migration. Preserve its public API.
```

```text
Use $plan-software-architecture to write a concise architecture plan
in English Markdown at docs/architecture.md. Do not implement the system.
```

The instructions are in English, but the output follows the user's requested language or the conversation language.

## Output behavior

For substantive planning with no specified deliverable, the skill asks once whether a document is wanted. If so, it clarifies missing format, language, destination, and template preferences. It continues independent planning while waiting and can deliver useful work in chat.

Already-specified preferences are reused. Short questions do not trigger a document questionnaire. There are no mandatory academic sections, fonts, page counts, or personal formatting rules.

Planning does not itself request implementation, deployment, external issue creation, messages, purchases, or publication. Proposed requirements and tests are kept distinct from agreed scope, implemented behavior, and actual verification results.

## Validation

If the Skill Creator tools are available in your environment, run their `quick_validate.py` against `skills/plan-software-architecture` to check the skill's frontmatter and basic structure. Structural validation does not establish the correctness of an architecture proposal.

For behavioral checks, try a realistic brief in an isolated workspace and review the actual result: scope, platform assumptions, output preferences, traceability, and evidence labels. The installed skill itself requires no bundled executable scripts or third-party packages.
