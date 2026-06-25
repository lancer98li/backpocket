# Backpocket

`backpocket` is an agent-native number-and-claim defense drill for finance materials. It finds the numbers, calculations, forecasts, KPI definitions, valuation statements, timing claims, and evidence-backed assertions most likely to get challenged, asks the pressure questions one at a time, and helps users separate what is defensible, caveated, or unsupported before the meeting.

It is not trying to tell you whether your deck is true, and it is not a general strategy coach. It helps you walk into the room knowing which claims you can defend, which need caveat, and which should not be said as written.

## What It Does

- Scans finance material for challengeable numbers and claims.
- Cites the exact source location and claim text for every pressure question.
- Ranks the top 5 by claim-defense risk.
- Runs a one-question-at-a-time pressure drill.
- Lets the user answer, add source/context, skip, or mark not material.
- Splits status-update provenance into `Original File Evidence`, `User Context`, and `Inference` rows.
- Shows pressure questions as compact table cards.
- Updates claim defensibility after each response in a compact mini-table.
- Writes in a calm investor voice: judgment first, source-grounded, specific, and useful for the next meeting move.
- Stops cleanly when the user says "stop here" and offers an optional Final Backpocket Summary.
- Produces readable rendered Markdown summaries by default.
- Produces fenced raw Markdown only when the user explicitly asks for raw Markdown, copy-paste Markdown, or a code block.
- Applies safe Markdown rendering so approximate figures do not accidentally become strikethrough.
- After question 5, uses a polished `Choose Next Step` menu to continue, show the risk queue, generate a Final Backpocket Summary, or stop.
- After question 10, makes the Final Backpocket Summary the primary next action instead of extending the drill by default.

Every pressure question is anchored to a specific claim in the material. `backpocket` may ask strategic-sounding questions only when the document itself makes a strategic claim that needs evidence, calculation, definition, or caveat. It should ask, "You made this claim. What backs it up?" not "What should your strategy be?"

## What It Is For

Use it for founder, CFO, and strategic finance prep before board meetings, investor updates, fundraising conversations, buyer meetings, or other high-stakes finance discussions.

Bring any material your agent can read: pasted text, markdown, slide text, memo drafts, Q&A docs, talking points, source excerpts, model snippets, CSV excerpts, screenshots, PDFs, DOCX, PPTX, or XLSX files. `backpocket` pressure-tests the numbers and claims it can see and flags where context is missing.

## What It Is Not

`backpocket` is not a generic fact-checker, citation formatter, document rewrite tool, hosted upload product, data-room review system, source retrieval engine, or replacement for human finance judgment.

It preserves uncertainty and does not invent sources. "Defensible" means supported enough to answer a skeptical claim-defense question with the context provided; it does not mean independently verified truth. The writing should sound like a careful senior associate or VP: plain, commercially aware, candid about what is not yet proven, and calm enough to use in real meeting prep.

## Install

Install Backpocket with the Agent Skills CLI:

```bash
npx skills add -g lancer98li/backpocket --skill backpocket
```

Project-scoped install:

```bash
npx skills add lancer98li/backpocket --skill backpocket
```

Preview the skill before installing:

```bash
npx skills add lancer98li/backpocket --list
```

Update later:

```bash
npx skills update
```

Remove:

```bash
npx skills remove backpocket
```

Backpocket follows the Agent Skills package layout: the installable skill lives at `skills/backpocket/SKILL.md`. There is no separate npm package or publish step for the skill itself; users install it from this GitHub repo through the `skills` CLI.

## Package

- `README.md`
- `skills/backpocket/SKILL.md`
- `skills/backpocket/agents/openai.yaml`
- `examples/synthetic-board-update/input.md`
- `examples/synthetic-board-update/drill-transcript.md`
- `examples/synthetic-board-update/backpocket-summary.md`

There is no web app, parser pipeline, or hosted service in P0. The drill is the product; the summary is the receipt. Distribution is CLI-installable through `npx skills add`. Current UI structure is Markdown-first: compact table-card pressure questions, mini-table status updates, source labels, provenance rows, visual dividers between questions, polished next-step menus, stop closeout offers, safe Markdown rendering, readable rendered final summaries by default, raw fenced Markdown only on explicit request, and tabular risk queues. Fenced `text` blocks are reserved for explicit copy-paste plain-text requests.

## Example Invocation

> Use $backpocket on this board update. Default to investor/board prep and start with the top 5 claim-defense questions.

See `examples/synthetic-board-update/` for a synthetic input, sample drill transcript, and final summary.
