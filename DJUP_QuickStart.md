# DJUP — Quick Start

## What DJUP is

DJUP is a protocol for fixing the narrative of work (what was done, what was found out, what was discarded, what remains), with the ability to transfer it to another chat. Transfer is a consequence, not the goal.

DJUP is not active by default. It is activated only by a mode marker on a separate line: `[DJUP: Start]` or `[DJUP: Hybrid]`. Without a marker — normal mode, no deltas. To turn it off — write `[DJUP: off]` on a separate line.

## Steps: how to start work in a new chat

**Step 1.** Open a new chat. Paste nothing. Just open it.

**Step 2.** Paste DJUP as a document. Copy the text of `DJUP.md` into the chat as one message and add the phrase: "Here is the DJUP protocol for reference. Do not activate it until I give the marker". The model will read it, but the mode will not turn on.

**Step 3.** Paste your profile. If you have one. If not — the model will form it itself. Examples:

- Psychiatrist. I work with VBA parsers. Programs for automating routine tasks.
- Writing a book about human–AI interaction.
- I like to philosophize about life and find new ideas inside AI.

**Step 4.** Paste the checklist. If you already have one. If not — start in Hybrid (the checklist will be formed). A checklist is a hierarchy: stage → item → sub-item.

**Step 5.** Paste the journal and the last snapshot (if any). The journal is the accumulated deltas from the previous chat. The snapshot is a brief summary of the state at the moment of stopping. If you are starting from scratch — leave it empty.

**Step 6.** Write the mode marker on a separate line.

`[DJUP: Start]` — if the checklist is ready, strict work.
`[DJUP: Hybrid]` — if ideas are still being formed, the checklist is not ready.

**Step 7.** Work. The model records deltas when items are closed and outputs `[DJUP_LOG]` at the end of each response (while logging is enabled).

## Transitions between modes

- **Hybrid → Start** — when the checklist is formed and you have decided to move to strict work. A snapshot is recommended, but not mandatory.
- **Start → Hybrid** — when strict work lacks data or new ideas have appeared. A snapshot is recommended, but not mandatory.

At the prototype stage, transitions are made **manually**, by marker. The model does not suggest transitions and does not activate them itself.

## What is important to remember

- DJUP is not activated without a marker.
- The marker is on a separate line, not inside a quote.
- `[DJUP_LOG]` is output by the model, not by you.
- "Extra" is not recorded as a delta until you explicitly confirm that it is part of the work.
- If something is lost during transfer — the model marks `[MEANING_LOST: <what>]`.
- `[DJUP: pending]` is a service line, not a delta. It can be calibrated.
- `[DJUP: off]` turns off the mode and disables pending for the session.

## Where what is

- `DJUP.md` — the full protocol (pasted into the chat as a document).
- Quick Start (this file) — **for you**, not for the chat.
