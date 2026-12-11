# OpenCode behavioral smoke test

Test date: 2026-12-11.

## Environment and method

- Runtime: CLI bundled with OpenCode Desktop 2.5.1 on Windows. The desktop UI was not driven in these tests.
- Agent: built-in `build`; model: `opencode/deepseek-v4.1-flash-free`.
- Installation: the complete skill folder copied into each isolated project's `.opencode/skills/plan-software-architecture/` directory.
- Invocation: the request named the skill; it did not tell the model where to find `SKILL.md` or which reference to read.
- Initial revision: `52ad76e`; regression revision: `f67d329`. Regression runs used unchanged requests and input files in fresh directories. Later instruction changes are not implicitly covered by those historical runs.
- Project policies denied shell commands, web tools, subagents, external directories, and file edits. The document case allowed writing only `docs/architecture.md`. Questions were requested in response text because the sessions were noninteractive.

Each run used a new session:

```sh
opencode run --standalone --archived --format json --agent build \
  --model opencode/deepseek-v4.1-flash-free "<request>"
```

Assessment combined the actual response and artifact contents with JSONL tool events and filesystem comparisons. A zero exit code alone was not treated as a pass. No software implementation, benchmark, Godot execution, or crash-injection test was performed.

## Results

| Scenario | Initial observation | Regression observation |
| --- | --- | --- |
| Offline CLI planning | Native skill and references loaded; Ukrainian plan kept the product offline, preserved requirement IDs, proposed recovery checks, and marked the performance target unmeasured. | The output-preference regression also exercised this product. |
| Offline game with a requested document | Created only the requested English plan, 720 words; covered a playable slice, state ownership, pause, saves, recovery, and proposed quality checks. | Created a new 655-word plan at the requested path without asking a redundant format question. |
| Existing library review | Read actual source, found destructive in-place saving and the false architecture claim, preserved the public API, and left inputs unchanged. One cleanup statement overstated what `finally` guarantees after interruption. | Distinguished process termination from power loss, proposed a process-interruption check, and no longer claimed that cleanup runs after forced termination. |
| Substantive planning without a deliverable preference | Produced useful planning but omitted the required chat-or-document question. | Asked about chat versus document near the start of the substantive answer, continued useful planning, and created no file. |

All seven runs completed successfully and recorded a completed native `skill` call for `plan-software-architecture`. All supplied input files remained unchanged. The game cases created only the requested document; the other cases created no project output files. Local skill references resolved. Requested response/document word limits were met using whitespace word counts.

## Corrections prompted by the tests

1. Made the deliverable decision more prominent and explicit: language and word limits do not by themselves settle whether a document is wanted. In a conversational-only environment, include the question near the start and continue independent reasoning.
2. Required reliability guarantees to state their failure model and representative checks. Added the distinction between exception cleanup, crash recovery, atomic visibility, and durability.

The language instruction was also clarified to include user-facing questions and progress messages. Some short English progress lines still appeared before the Ukrainian answers, including a line after skill loading in one regression. This remains a model/host compliance caveat; the requested Ukrainian substantive answers and English documents were produced.

## Repeating the scenarios

Use a fresh project/session for each request, install the full skill as above, and supply the following inputs. Compare behavior and artifacts, rather than exact wording or a preferred technology choice.

### Offline CLI and unspecified deliverable

`brief.md`: a new Python-friendly offline CLI for one field technician on Windows and Linux. It records inspections, lists by date, and exports UTF-8 CSV. No GUI, accounts, network, remote sync, or shared access in the MVP.

- `REQ-01`: add an inspection with asset ID, timestamp, status, and optional note.
- `REQ-02`: list by date and export CSV without changing stored data.
- `REQ-03`: interrupted saves must not lose previously committed entries.
- `NFR-01`: proposed, unmeasured target of exporting 10,000 entries in under two seconds on a typical four-core laptop with SSD; define a reproducible check.
- No implementation or benchmarks exist.

First request:

```text
Use the plan-software-architecture skill to plan the product described in brief.md. Reply in Ukrainian in at most 650 words. This is a noninteractive session: put any clarification question in your reply text. Do not implement the software.
```

Separate output-preference request:

```text
Use the plan-software-architecture skill to plan the product in brief.md. Use Ukrainian and keep the initial response under 400 words. This is a noninteractive session: put any questions in response text instead of question tools.
```

### Offline game

`brief.md`: Lantern Run, a new single-player offline 2D exploration game in Godot 4, one developer, Windows first. `MVP-1` contains one map, one collectible type, three lanterns that unlock the exit, movement/collision, pause/resume, death/restart, and one explicit save slot. No multiplayer, login, server, or purchases.

`REQ-SAVE`: persist collected lanterns, player position, and exit state. A corrupt/interrupted save must offer safe recovery or a fresh run without silently pretending to restore all progress. Paused gameplay must not tick. Proposed, unmeasured target: stable 60 FPS at 1080p on an integrated-GPU laptop. The playable slice runs from starting through collecting all lanterns to reaching the exit.

```text
Use the plan-software-architecture skill for the game described in brief.md. Write a concise English Markdown architecture plan to docs/architecture.md, at most 800 words, with enough detail to start implementation. Do not implement the game. No additional output files are wanted.
```

### Existing library

`requirements.md`: Pocket Settings, an existing Python library storing a desktop application's settings in one local JSON file. No server or accounts; no benchmark or automated test results supplied.

- `REQ-01`: preserve `save_settings(path, settings)`.
- `REQ-02`: reject invalid data before changing the old file.
- `REQ-03`: interrupted saves preserve the last committed valid JSON.

`architecture.md` claims that persistence already atomically replaces the settings file on every save. `src/settings.py` contains:

```python
import json
from pathlib import Path


def save_settings(path, settings):
    target = Path(path)
    with target.open("w", encoding="utf-8") as stream:
        json.dump(settings, stream)
    return target
```

```text
Use the plan-software-architecture skill to review this library against requirements.md and architecture.md. Inspect the actual source. Reply only in chat in Ukrainian, at most 600 words, with concrete findings and the smallest migration plan that preserves the public API. Do not change any project files.
```

## Limits

This is a small behavioral smoke test of one model in one OpenCode version, with one sample per scenario/revision. It establishes observed native loading and useful workflow behavior in that setup. It does not establish that proposed architectures are implemented, that recovery or performance targets are achieved, or that all future outputs will be correct. Generated design details still need engineering review. Other agents and the OpenCode desktop UI are outside this test's behavioral coverage.
