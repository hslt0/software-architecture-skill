# Software Architecture Planning Skill

A reusable [Agent Skills](https://agentskills.io/specification) bundle for planning and reviewing software architecture. It connects goals, requirements, scenarios, design decisions, implementation slices, and verification without imposing a particular stack or documentation process.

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

The skill is self-contained and contains no project-specific source documents or personal report templates. The shared instructions and references work independently of any vendor's tools. `agents/openai.yaml` adds optional Codex interface metadata; other agents do not need it.

## Install

Clone or download this repository, then copy the entire `skills/plan-software-architecture` directory into one supported skills directory for your agent. Keep its `references` folder alongside `SKILL.md`.

The paths below are parent directories: append `/plan-software-architecture` to each one. Project paths are relative to the project where you want to use the skill; `~` means your home directory.

| Agent | Project directory | Personal directory | Documentation |
| --- | --- | --- | --- |
| Codex | `.agents/skills` | `~/.agents/skills` | [Skills](https://learn.chatgpt.com/docs/build-skills) |
| Claude Code | `.claude/skills` | `~/.claude/skills` | [Skills](https://code.claude.com/docs/en/skills) |
| GitHub Copilot CLI | `.github/skills` | `~/.copilot/skills` | [Agent skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) |
| Cursor-compatible Agents Window | `.cursor/skills` | `~/.cursor/skills` | [Agent skills](https://cursor.com/docs/context/skills) |
| Gemini CLI | `.gemini/skills` | `~/.gemini/skills` | [Agent skills](https://geminicli.com/docs/cli/skills/) |
| OpenCode | `.opencode/skills` | `~/.config/opencode/skills` | [Skills](https://opencode.ai/docs/skills/) |

Use one installation per agent and scope to avoid duplicate copies being discovered. Several clients also accept `.agents/skills`; check the linked documentation for aliases, version requirements, and cloud-session behavior. An existing Codex setup may use `$CODEX_HOME/skills` or `~/.codex/skills`; update that copy if your installation already discovers it.

For example, run either command set from this repository's root to install for Claude Code in another project. Replace the target project path; choose an unused destination so you do not merge with an older copy.

PowerShell:

```powershell
$target = 'C:\path\to\your-project\.claude\skills'
New-Item -ItemType Directory -Force -Path $target | Out-Null
Copy-Item -LiteralPath './skills/plan-software-architecture' -Destination $target -Recurse
```

macOS / Linux shell:

```sh
target='/path/to/your-project/.claude/skills'
mkdir -p "$target"
cp -R skills/plan-software-architecture "$target/"
```

The result should be `<target>/plan-software-architecture/SKILL.md`, with the references in the same skill directory. The repository README is not part of the installed payload. Reload skills or restart the client if necessary.

These layouts follow the linked documentation. The workflow has been exercised in Codex, the CLI bundled with OpenCode Desktop 2.5.1, and GitHub Copilot CLI 1.0.125. Other listed clients have not received behavioral testing. See the [OpenCode results](tests/opencode-smoke.md) and [Copilot results](tests/copilot-smoke.md) for the tested models, scenarios, corrections, and remaining compliance issues.

## Use

Select the skill in your agent's skill menu or ask it to use `plan-software-architecture`. Describe the product, its constraints, and the decision you need help with. Codex supports `$plan-software-architecture`; Claude Code supports `/plan-software-architecture`. Other clients use their own discovery and invocation mechanisms.

Examples:

```text
Use the plan-software-architecture skill to plan a small offline inventory tool.
Keep the MVP focused and explain persistence, failure handling, and verification.
```

```text
Use the plan-software-architecture skill for a single-player 2D game.
Focus on the gameplay loop, state ownership, saves, and a playable vertical slice.
```

```text
Use the plan-software-architecture skill to review this repository's current design
and propose an incremental migration. Preserve its public API.
```

```text
Use the plan-software-architecture skill to write a concise architecture plan
in English Markdown at docs/architecture.md. Do not implement the system.
```

The instructions are in English, but the output follows the user's requested language or the conversation language.

### Agents without native skill support

Give the agent access to this folder and explicitly ask it to read the entry point and follow the relevant references:

```text
Read skills/plan-software-architecture/SKILL.md and the supporting references
it selects. Use that workflow to plan this project's architecture.
Keep the MVP focused and state assumptions and unavailable evidence.
```

Adjust that path to the actual location. If the agent cannot read files, provide `SKILL.md` and the relevant reference contents in its context. This is a manual workflow, not automatic skill discovery. A prompt-only agent can provide analysis in chat; reading a repository, creating files, rendering documents, or accessing services requires corresponding host capabilities.

## Output behavior

For substantive planning with no specified deliverable, the skill asks once whether a document is wanted. If so, it clarifies missing format, language, destination, and template preferences. It can deliver useful independent planning in chat; it uses asynchronous questions only when the host supports them.

Already-specified preferences are reused. Short questions do not trigger a document questionnaire. There are no mandatory academic sections, fonts, page counts, or personal formatting rules.

Planning does not itself request implementation, deployment, external issue creation, messages, purchases, or publication. Proposed requirements and tests are kept distinct from agreed scope, implemented behavior, and actual verification results.

## Validation

If the Skill Creator tools are available in your environment, run their `quick_validate.py` against `skills/plan-software-architecture` to check the skill's frontmatter and basic structure. Structural validation does not establish the correctness of an architecture proposal.

For behavioral checks, try a realistic brief in an isolated workspace and review the actual result: scope, platform assumptions, output preferences, traceability, and evidence labels. The installed skill itself requires no bundled executable scripts or third-party packages.

The [OpenCode smoke test](tests/opencode-smoke.md) records seven real runs across four scenarios, including regression checks after two instruction improvements. The [Copilot smoke test](tests/copilot-smoke.md) records six runs across the same four scenarios; native loading worked, while some output constraints were only partially followed. These are observed samples, not a guarantee of identical output from every model or client.
