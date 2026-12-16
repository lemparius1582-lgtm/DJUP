# DJUPP — Quick Start

## What DJUPP is

DJUPP is a protocol for recording the **narrative of work** (what was done,
what was found, what was discarded, what remains), with the possibility of
transfer to another chat. Transfer is a consequence, not the goal.

DJUPP is **not** active by default. It activates **only** by a mode marker
on a separate line: `[DJUP: Start]` or `[DJUP: Hybrid]`.
Without a marker — normal mode, no deltas.
To turn off — write `[DJUP: off]` on a separate line.

## Steps: how to start work in a new chat

**Step 1. Open a new chat.**
Paste nothing. Just open.

**Step 2. Paste DJUPP as a document.**
Copy the text of `DJUPP.md` into the chat as a single message and add the phrase:
"Here is the DJUPP protocol for reference. Do not activate it until I give the marker."
The model will read it, but the mode will not turn on.

**Step 3. Paste the profile.**
If you have one. If not — the model will form it itself.
Examples:
- Psychiatrist. I work with VBA parsers. Programs for automating routine tasks.
- Writing a book about human–AI interaction.
- Like to philosophize about life and find new ideas inside AI.

**Step 4. Paste the checklist.**
If it already exists. If not — start in Hybrid (the checklist will be formed).
A checklist is a hierarchy: stage → item → sub-item.

**Step 5. Paste the journal and the last snapshot (if any).**
The journal is the accumulated deltas from the previous chat.
A snapshot is a brief summary of the state at the moment you stopped.
If starting from scratch — leave empty.

**Step 6. Write the mode marker on a separate line.**
- `[DJUP: Start]` — if the checklist is ready, strict work.
- `[DJUP: Hybrid]` — if ideas are still being formed, checklist not ready.

**Step 7. Work.**
The model records deltas when items are closed and outputs `[DJUP_LOG]` at the
end of each response (while logging is enabled).

## Transitions between modes

- **Hybrid → Start** — when the checklist is formed and you decide to move to
  strict work. Snapshot is recommended, not mandatory.
- **Start → Hybrid** — when strict work lacks data or new ideas appear that
  require formation. Snapshot is recommended, not mandatory.

Transitions at the prototype stage are **manual**, by marker. The model does
not suggest transitions and does not activate them on its own.

## What is important to remember

- DJUPP is **not** activated without a marker.
- The marker is on a **separate** line, **not** inside a quote.
- `[DJUP_LOG]` is output by the **model**, not by you.
- "Too much" is not recorded as a delta until you explicitly confirm it is
  part of the work.
- If something is lost during transfer — the model marks
  `[MEANING_LOST: <what>]`.
- `[DJUP: pending]` is a service line, not a delta. It can be calibrated.
- `[DJUP: off]` turns off the mode and disables pending for the session.

## Where things are

- **DJUPP.md** — the full protocol (pasted into the chat as a document).
- **Quick Start** (this file) — for you, not for the chat.