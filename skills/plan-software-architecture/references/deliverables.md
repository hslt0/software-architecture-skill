# Deliverable preferences

Choose the smallest useful output that satisfies the request. No document format, reporting style, language, font, or hosting destination is built into this skill.

## Ask once when it matters

For a substantive planning request with unspecified output expectations, ask whether the user wants the result only in chat or also as a document. If a document is wanted, clarify only missing choices:

- Format: for example, Markdown, a repository design document, Word, PDF, or a connected document.
- Language.
- Destination: a supplied repository path, local folder, or an authorized connected workspace.
- Required template, audience, structure, or level of detail, if relevant.

Bundle these into one concise question rather than a sequence of confirmations. A possible question is: "Would you like the plan only in chat or also as a document? If a document, what format, language, and destination should I use?"

Do not ask about choices already supplied or unambiguously implied by a filename or an established workflow. A request for an English Markdown plan at a specified path already resolves those choices. Do not ask a document-preference question for a brief explanation or focused review.

Use an asynchronous question when available and continue independent planning. Otherwise, put the deliverable question near the start of the normal response and include any useful independent analysis. A language or word limit by itself does not settle whether a document is wanted. The absence of an answer is not permission to create a file or choose an external destination. Until preferences are settled, provide useful planning in chat. A required unanswered choice should block only the dependent artifact operation.

## Produce the chosen artifact

Respect the requested template and current repository conventions. A formal report, lightweight design note, architecture decision record, and game architecture brief need different structures; do not impose an academic report on all of them.

Use the format-specific document or diagram tools available in the environment. An artifact tool or another explicit user instruction may require a preliminary local file as part of an authorized conversion workflow; treat it as an intermediate, not an additional requested deliverable.

If the requested format cannot be produced or inspected with available tools, explain that limitation and ask whether an available alternative is acceptable. Provide useful content in chat while waiting; do not label plain text as an exported Word or PDF file.

Create or update only the requested outputs and authorized destinations. A local plan request does not imply publishing a website, opening a public repository, sending a message, or creating external issues.

## Verify and hand off

Check that the deliverable preserves the agreed scope, decisions, assumptions, statuses, and references. For a repository document, verify its links and referenced code paths. For a rendered Word/PDF report, inspect pagination, tables, figures, captions, fonts, and layout against the chosen template. Do not claim visual verification based only on extracted text.

Treat explicit length limits as acceptance criteria. Draft with room below a maximum, count words or pages with available tools, and shorten an oversized result before handoff. If counting is unavailable, keep the draft conservatively short and state any unverified limit rather than assuming that a "concise" label satisfies it.

Keep temporary files and validation logs out of the final artifact. Return the requested deliverable with a short explanation of its scope and any material unresolved decisions. Do not add unrequested alternate formats just because conversion is available.
