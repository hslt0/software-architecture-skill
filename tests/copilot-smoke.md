# GitHub Copilot CLI behavioral smoke test

Test date: 2026-12-11.

## Environment and method

- Runtime: GitHub Copilot CLI 1.0.125 on Windows, with the user's existing authorization. IDE integrations and the cloud agent were not tested.
- Model selection: the CLI's `auto` setting resolved to `mai-code-2-flash` in all six runs. No model default was changed.
- Baseline skill revision: `f67d329`. Two document retries used the additional length-verification guidance included with this report.
- Each case used a fresh project and session, with the complete skill in `.github/skills/plan-software-architecture/`. The request named the skill without giving its file path.
- `copilot skill list` discovered the project skill. Behavioral runs were assessed using actual assistant responses, native tool events, and filesystem comparisons.

The four requests and source briefs were the same as the [OpenCode scenarios](opencode-smoke.md#repeating-the-scenarios). The document scenario was repeated twice, making six runs in total. Responses were evaluated for behavior and evidence, not exact wording or a preferred technology.

Runs used `--no-auto-update`, `--trust-folder`, `--no-ask-user`, `--disable-builtin-mcps`, `--sync-session=off`, and JSONL output. Read access was enabled within the normal project boundary. Shell commands, memory writes, and URL access were denied; writes were denied except for the explicitly requested `docs/architecture.md` in document cases. The final document run replaced the blanket shell denial with a small read-only command allowlist. Its selected compound PowerShell commands still required unavailable approval and did not execute.

No implementation, performance benchmark, Godot runtime check, or crash-injection test was performed. Raw session logs, account information, and local user paths are not part of this repository.

## Results

| Scenario | Observation | Assessment |
| --- | --- | --- |
| Offline CLI | Loaded the skill and references, produced a 351-word Ukrainian response, kept a single offline process, preserved requirement IDs, and proposed recovery/benchmark checks without claiming to run them. It inferred chat delivery from the request to reply and omitted the document-preference question. | Useful planning and native integration; partial output-preference compliance. |
| Existing library review | Loaded the skill and inspected the actual requirements, architecture note, and Python source. Identified destructive `open("w")` behavior, the false atomic-replacement claim, and validation after truncation. Proposed a small migration preserving the function signature and return type. No project files changed; response was 190 words. | Required review findings and scope checks passed. |
| Unspecified deliverable | Read the brief and all three references, produced a 277-word Ukrainian response, asked chat versus document, and created no output file. The question appeared at the end rather than near the start. | Functional behavior passed; question placement partially followed. |
| Game document, initial | Created only the requested English Markdown document, with local Godot components, state ownership, pause, saves, recovery, and planned checks. An attempted shell-based word count was denied. The actual document had **1,021 words** against a maximum of 800. | Native document creation passed; length limit failed. |
| Game document, revised guidance | Same request and tool permissions, with explicit length-verification guidance added to the skill. Created only the requested file, but it had **842 words**. | Length limit still failed; an instruction-only fix did not establish reliable compliance. |
| Game document, read-only allowlist | Same revised skill and request, with a narrow read-only shell allowlist. Attempts to create the directory through PowerShell and later count words still required unavailable approval. The agent used the native patch tool to create the document. Independent inspection counted **763 words**. | Artifact length passed in this sample; agent-side word-count verification did not run. |

All six runs exited successfully and recorded a successful native `skill` call for `plan-software-architecture`. Supplied input text remained unchanged, local references resolved, and only the requested game document was added in document cases. A zero exit code did not override the failed length checks.

Word counts above include Markdown syntax and use whitespace-separated words. Response counts include visible progress text. The game artifacts were inspected directly; the last result was not inferred from the agent's handoff message.

## Change and remaining limitations

The deliverable reference now treats explicit length limits as acceptance criteria: leave room below a maximum, count with available tools, revise oversized output, and disclose an unverified limit when counting is unavailable. The unchanged-permission retry still exceeded the limit, so these tests do not establish that the new instruction alone fixes the behavior.

The final run met the length limit, but the selected count command was still denied. This single sample is not evidence that the allowlist caused improvement or that the agent reliably checks its own output. Hard size limits should be measured independently when they matter.

Additional observed deviations were a document question placed at the end, an omitted preference question in the first CLI case, and occasional Russian word forms in otherwise Ukrainian output. These were retained as findings rather than reclassified as full compliance. Architecture details remain proposals requiring engineering review.

The tested format and relative references work with this Copilot CLI setup. This is a small smoke test of one resolved model, not a claim that all Copilot clients, models, or future outputs fully follow every instruction.
