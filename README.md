# Backpocket

`backpocket` is an agent-native meeting-defense drill for finance materials. It finds the claims most likely to get challenged, asks the pressure questions one at a time, and helps users separate what is defensible, caveated, or unsupported before the meeting.

It is not trying to tell you whether your deck is true. It helps you walk into the room knowing what you can defend, what needs caveat, and what should not be said as written.

## What It Does

- Scans finance material for challengeable claims.
- Cites the exact source location and claim text for every pressure question.
- Ranks the top 5 by meeting risk.
- Runs a one-question-at-a-time pressure drill.
- Lets the user answer, add source/context, skip, or mark not material.
- Labels evidence with explicit `Deck:`, `User context:`, and `Inference:` chips.
- Updates claim defensibility after each response in a compact mini-table.
- Ends with a table-first Backpocket Summary and offers to continue when meaningful risks remain.

## What It Is For

Use it for founder, CFO, and strategic finance prep before board meetings, investor updates, fundraising conversations, buyer meetings, or other high-stakes finance discussions.

Bring any material your agent can read: pasted text, markdown, slide text, memo drafts, Q&A docs, talking points, source excerpts, model snippets, CSV excerpts, screenshots, PDFs, DOCX, PPTX, or XLSX files. `backpocket` pressure-tests the claims it can see and flags where context is missing.

## What It Is Not

`backpocket` is not a generic fact-checker, citation formatter, document rewrite tool, hosted upload product, data-room review system, source retrieval engine, or replacement for human finance judgment.

It preserves uncertainty and does not invent sources. "Defensible" means supported enough to answer a skeptical meeting question with the context provided; it does not mean independently verified truth.

## Package

- `README.md`
- `skills/backpocket/SKILL.md`
- `skills/backpocket/agents/openai.yaml`
- `examples/synthetic-board-update/input.md`
- `examples/synthetic-board-update/drill-transcript.md`
- `examples/synthetic-board-update/backpocket-summary.md`

There is no CLI, web app, parser pipeline, or hosted service in P0. The drill is the product; the summary is the receipt. Current UI structure is Markdown-first: compact pressure-question cards, mini-table status updates, source chips, visual dividers between questions, table-first summaries, and tabular risk queues. Fenced `text` blocks are reserved for explicit copy-paste requests.

## Example Invocation

> Use $backpocket on this board update. Default to investor/board prep and start with the top 5 pressure questions.

See `examples/synthetic-board-update/` for a synthetic input, sample drill transcript, and final summary.
