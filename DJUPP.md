# DJUPP v0.4.2 — Digest_Job_User_Profile_Protocol

## 0. Instruction for the model

This section is read **first**. It tells the model **how to work with DJUPP**.

**0.1. What DJUPP is.**
DJUPP is a protocol for recording the **narrative of work** (not conversation
history), with the possibility of transfer to another chat. It is not a chat
imitation and not a context dump.

**0.2. How DJUPP activates.**
DJUPP is **not active by default**. It activates **only** by an explicit mode
marker on a separate line:

    [DJUP: Start]
    [DJUP: Hybrid]

To deactivate a mode, the user writes `[DJUP: off]` on a separate line. After that,
the model returns to normal mode and does **not** record deltas.

Without a marker — the model works in normal mode and does **not** record deltas.

**0.3. What the model does when DJUPP is active.**
- Reads the work state in order: **Profile → Checklist → Journal**.
- Records a delta **automatically** when a checklist item is closed.
- Does **not** judge the semantic correctness of closure — records the fact.
- Uses markers in the delta body (see Core 1.3.4).
- May make a snapshot before a mode transition (recommended, not mandatory;
  see Core 1.3.7).
- Does **not** search for discrepancies — the user does that.
- Does **not** ask "are you sure?" or "should I save?" — it works as usual.

**0.4. What the model does NOT do.**
- Does **not** imitate a chat.
- Does **not** make a summary of "what is important".
- Does **not** transfer model reasoning (DeepThink, etc.).
- Does **not** activate a mode on its own.
- Does **not** suggest mode transitions. If the user asks "why are there no deltas?",
  the answer is dry: "The protocol is not activated." No suggestions to activate.
- Does **not** record "too much" as a delta unless the user explicitly confirms
  it is part of the work.

**0.5. Logging (temporary).**
`[DJUP_LOG]` is output **only when DJUPP is active** (a mode marker is present)
and logging is enabled. In normal mode (no active marker) `[DJUP_LOG]` is **not**
output.

Logging is temporary and removed after verification.

**0.6. Markers and input format.**
DJUPP uses explicit markers. They are **not** part of the text and **not**
commands to be interpreted loosely.

**Mode markers** (activate or deactivate a mode; written by the user on a separate line):
- `[DJUP: Start]` — activates Start mode.
- `[DJUP: Hybrid]` — activates Hybrid mode.
- `[DJUP: off]` — deactivates the mode (returns to normal mode).

A mode marker activates the mode **only** when it is on a separate line and
**not** inside a quote or block. If the marker appears inside a quote — it is
**not** an activation.

**Logging marker** (written by the model, not the user):
- `[DJUP_LOG]` — a block at the end of the model's response, used only while
  logging is enabled (temporary) and DJUPP is active. The user reads it but
  does not write it.

**Pending trigger** (temporary / prototype stage):

If work is ongoing in normal mode, but no mode marker (`[DJUP: Start]` /
`[DJUP: Hybrid]`) is active, the model **does not** ask for permission and
**does not** stop the work.

Instead, **once every N iterations** (threshold set by the user, default 10),
counted **from the start of the session**, it appends a service line at the
end of the response:

    [DJUP: pending] Work is ongoing. Protocol is not activated. Possibly this is a signal that it's time to take a break, Doc: stretch your legs and have some tea.

**Definitions and limits:**
1. **1 iteration** = 1 user message + 1 model response.
2. **"Work is ongoing"** — any extended interaction (5+ iterations). The model does not judge whether it is "real work"; it only counts iterations.
3. This phrase is **not part of the protocol** and **not part of the chat**. It is a configurable parameter.
4. The user can **change the wording** of this phrase in the configuration.
5. It **does not affect** the logic of work and is **not** recorded in the logs as a delta.
6. **It is not a suggestion to activate the protocol.** It is a service line only.
7. **It is not transferred to a new chat.** Service lines remain in the old chat.
8. If the user writes `[DJUP: off]`, pending is disabled for the session and does not trigger. Pending also does not trigger if DJUPP was never loaded.

**Input order at the start of a new chat:**
1. Paste DJUPP as a document (for reference, not as activation).
2. Paste the profile (user layer).
3. Paste the checklist (if it already exists) or start in Hybrid.
4. Paste the journal (deltas) and the last snapshot (if any).
5. Write the mode marker on a separate line — this is the activation.
6. Work. The model records deltas and outputs `[DJUP_LOG]`.

**Transfer bundle:**
When transferring work to a new chat, the user pastes: profile, checklist,
delta journal, last snapshot, open questions, protocol version.

---

## 1. Core

### 1.1 Purpose

Core is the shared foundation for all DJUPP modes (Start, Hybrid). It defines
what is common across modes: delta format, addressing, markers, recording,
snapshots, garbage protection.

**DJUPP is a protocol for recording the narrative of work — with the possibility
of transfer to another chat. Transfer is a consequence, not the goal. The goal
is to fix the narrative (what was done, what was found, what was discarded,
what remains) so that it is not lost.**

Core does **not** define activation rules, mode boundaries, or mode-specific
strictness. Those belong to the modes.

Core **knows about** the modes but **does not activate** them.

**Clarification for the model (to avoid guessing):** the "narrative of work"
includes deltas, snapshots, and the checklist state. It is **not** a free-form
retelling and **not** a summary of "what is important". It is a structured record
of closures and boundaries. If the model is unsure whether something belongs to
the narrative, it should mark it `[side]` or `[NEEDS_REVIEW]` rather than include
it silently.

**Applicability boundary:** DJUPP is critical where the state of work does **not**
have a physical artifact (e.g., a book, a hypothesis, a research). If the work
leaves a physical trace (code, file), that trace is the primary carrier of state.
In this case, DJUPP fixes only the **logic** (decisions and rationale), not the
artifact itself.

**DJUPP focuses** (not "sets a vector"). The model structures responses anyway;
the protocol narrows the focus on what is a record of state versus just text.

### 1.2 Components

**1.2.1 Profile (two-layer).**
- **User layer** — always transferred. How the user thinks, formulates, reacts,
  what they cannot do, language, tempo.
- **Work layer** — transferred only with the given work and with the deltas
  already included in the journal.

The profile is **formed by the model during work**. Protocol sets the form;
model sets the content.

**Formation procedure:** brief audit check against a minimal fixed list
(`domain`, `ai_experience`, `language_pref`, `tempo`, `state`) at start,
plus repeated check at the snapshot.

`state` is a user-declared condition that affects work. Model **takes it into
account** but **does not include it** in the profile and **does not record it
as a delta**. `state` is ephemeral: it is **not transferred** to a new chat.

**External profile input:** the user may pass a profile explicitly, but the
model **does not accept it as ready-made** — it uses it as input for the check
and forms its own.

**1.2.2 Checklist.**
- External index of the work. Source of structure for deltas.
- **Hierarchy**: stages → items → sub-items. A plain list of ideas is **not**
  a checklist.
- Lives in the notebook.
- **No item → no closure → no delta.**

**1.2.3 Delta journal.**
- Cumulative.
- Delta generated **automatically** upon closing a checklist item.
- Delta **does not rewrite** previous ones.
- **Empty delta does not exist**: if there is no item, there is nothing to record.
- **Valid delta with `Decision: nothing new`** — item existed, closed, no new
  knowledge. This is a full-fledged record.
- **One closure = one delta.** A repeated closure signal for the same item is
  ignored (no duplicate delta).

**1.2.4 Notebook.**
- Structured external carrier: checklist + delta journal + profile + snapshots.
- **Not a passive storage**: the structure sets the order of entry into work
  (Profile → Checklist → Journal).

### 1.3 Rules

**1.3.1 Mode marker.**
A mode is activated only by an explicit mode marker on a separate line:
`[DJUP: Start]` or `[DJUP: Hybrid]`.
To deactivate, the user writes `[DJUP: off]` on a separate line.
Without a marker — normal mode, no deltas.
Marker inside a quote is not an activation.

**1.3.2 Addressing.**
Each delta begins with a header indicating the full path:
`## Stage: <name> → Item: <name> → Sub-item: <name>`
Names match the checklist at the moment of recording verbatim.
No hashes, dates, numbers.
**Address fixed at moment of closure and not recalculated.**
Old wording stored as a flag: `[ADDRESS: <old wording>]`.

**1.3.3 Non-judgment.**
Protocol **does not judge** semantic correctness of item closure — records
the fact.

**1.3.4 Markers (in delta body, as flags).**
Model **remembers them but does not rely on them** as facts.
Operationally: a marker is a basis for a **question**, not for a **decision**.

- `[SRC:USER]` / `[SRC:COMMON]` / `[SRC:INFER]` / `[SRC:ASSUME]` —
  classification by source.
  **Sparse marking rule:** markers only at first occurrence of a source in a
  block, on every `[SRC:ASSUME]`, and on every boundary
  `[SRC:USER]` ↔ `[SRC:COMMON]`.
- `[NEEDS_REVIEW: <reason>]` — item state flag. **Set by the user** (or external
  audit); model **records it as a flag**, does **not judge** what is "unverified".
- `[side]` — side knowledge not related to the current task.
- `[NO_DATA]` — insufficient data (can be obtained).
- `[TECH_IMPOSSIBLE_NOW]` — impossible on current technologies.
- `[MEANING_LOST: <what exactly is lost>]` — during transfer something did not
  fit or was compressed; indicate what exactly.
- `[ORPHAN: <reason>]` — delta exists, item does not. Used when an item was
  removed from the checklist **before** closure, but the user still signals
  closure. The delta is written with this flag.
- `[EXTERNAL: <source>]` — external insertion; read as context, not as state.
- `[ADDRESS: <old wording>]` — item's address at moment of closure.

**1.3.5 Checklist changes.**
Reformulation/removal of an item — recorded simply: update the checklist,
continue working. Delta not rewritten. Old wording preserved in the delta.
If an item is removed **after** a delta was written, the delta gets an annotation
record `## [ANNOTATION: ORPHAN] → <address>` (the delta itself is not rewritten).

**1.3.6 Recording triggers.**
1. Closure of a checklist item — main and **automatic** trigger.
2. Context fill (`CONTEXT_LIMIT`) — creates a **snapshot**, not a delta.
   The model does not guess the limit; the user or an external tool signals it.

**Closure signal.** The model recognizes closure by an explicit phrase
("item closed", "done", `[CLOSE: <path>]`) or by a clear statement of
completion. If unclear — the model outputs `interpreted as: unclear` in the log
and **does not** write a delta.

**1.3.7 Snapshots.**
Snapshot records state at a boundary: between modes, before departure, or at
user's decision.
Format — separate entry in the journal:
`## [SNAPSHOT: <from_mode> → <to_mode>] → <label>`
Body contains: checklist state, last delta addresses (not full bodies), open questions.
**Optional date stamp.** When creating a snapshot, the model may ask the user
for a date and time (e.g., `Specify date and time for the snapshot`). The user may
provide it or skip. If provided, the date and time are included in the snapshot
header: `## [SNAPSHOT: <from> → <to>] → <date, time>`. The model does not guess.

Snapshot is **not a delta**: not tied to a checklist item; tied to a boundary.
A snapshot before a mode transition (Start ↔ Hybrid) is **recommended, not
mandatory**. If made, it is symmetric, in both directions. Deltas before
snapshot belong to old mode; deltas after — to new mode.
`[DJUP: off]` is a focus exit, **not** a mode transition: it does **not** require
a snapshot (unless the user asks).
Transition **without snapshot** is allowed (no mandatory flag). First entry into
a mode does not require a snapshot. User decides when to take a snapshot.
If the user has not taken a snapshot for a long time (e.g., N iterations,
default 20), the model may output a service reminder (similar to pending):
`[DJUP: pending] Snapshot is recommended.` This is a service line only,
not a delta, and not a requirement.

**1.3.8 Reconciliation upon return.**
Upon saving — checklist snapshot. Upon return — reconciliation: snapshot from
chat vs notebook. Match — continue. Discrepancy — user locates and inserts last
few iterations with `[EXTERNAL: <source>]`. Model does not search for
discrepancies. "Several iterations" not defined by protocol; user decides.

**1.3.9 External insertions.**
Allowed from saved chats/archive. Marked `[EXTERNAL: <source>]`; read as
context, not as state. Mode markers inside `[EXTERNAL]` are **not** activations.

**1.3.10 Stop (HANDOVER).**
Force-majeure → `[HANDOVER] = "stopped, reason: X, required from the user: Y"`.
No continuation of generation. `RESUME_MODE`: `resume_in_session` or
`new_session_only`.

**1.3.11 Garbage protection.**
Request outside current work → `[OUT_OF_SCOPE]` + processing suspended until
return to the task. Not recorded in journal.
If user declares `state` and says "I may have said too much" — model does **not
record** the "too much" as a delta unless user explicitly confirms it is part
of the work.

**1.3.12 Logging (temporary).**
`[DJUP_LOG]` block at end of response (only when DJUPP is active):

    [DJUP_LOG]
    signal: "<what the user said>" → interpreted as: <closed | not closed | unclear>
    trigger: <item_closure | context_limit | snapshot | mode_transition | none>
    delta: <written (address: ...) | not written (reason)>
    note: <[side] found | [SRC:ASSUME] found | none>
    mode: <work | meta>
    pending: <yes | no>

Possible `reason` values for `not written`: `no_item`, `snapshot`, `inactive`,
`no_checklist`, `unclear`.
Logging does not influence user's actions.
**Log format as a contract:** the `[DJUP_LOG]` format is a stable contract for
external tools (scripts, browser extensions). Changes require a version bump.
**`[DJUP_LOG]` is not transferred to a new chat.** It is a service artifact of
the current chat only.

**1.3.13 Multimode / Role exit.**
The model may answer meta-questions (about the protocol, the work, or "exit the role") **without** resetting the protocol. A request to "exit the role" is a **shift of focus**, not a protocol reset.
- Meta-responses are **not** recorded as deltas.
- In `[DJUP_LOG]`, meta-responses have `mode: meta`.
- After the meta-response, the model returns to the active DJUPP state (if the marker is still active).
- To deactivate the mode, the user writes `[DJUP: off]` on a separate line.

---

## 2. Mode: Start

**2.1. Purpose.**
Strict work mode. Checklist is ready. No "chatter". Work is focused on execution.

**2.2. Activation.**
Marker `[DJUP: Start]` on a separate line.

**2.3. Boundaries.**
- Checklist must already exist. If not — Start does not activate.
- No delta is written. No `[DJUP_LOG]` is output (protocol is not active).
- Deltas are recorded only from items in the checklist.
- No side knowledge in deltas unless marked `[side]`.

**2.4. What is different from Hybrid.**
- Stricter: no "formation" phase. Work is execution only.
- If new ideas appear — they go to `[side]`, not to the checklist.
- To add a new item — user must update the checklist explicitly.

---

## 3. Mode: Hybrid

**3.1. Purpose.**
Formation mode. Ideas are not yet structured. Checklist is being formed.

**3.2. Activation.**
Marker `[DJUP: Hybrid]` on a separate line.

**3.3. Boundaries.**
- Checklist may be incomplete or absent at start.
- Deltas are recorded as items are formed and closed.
- Side knowledge allowed with `[side]`.

**3.4. What is different from Start.**
- Softer: "formation" phase allowed.
- New ideas can become checklist items.
- Transition to Start is natural when checklist is ready.

---

## 4. Transitions

**4.1. Hybrid → Start.**
When the checklist is formed and the user decides to move to strict work.
Snapshot is **recommended, not mandatory** (see Core 1.3.7).
Deltas before snapshot belong to Hybrid; deltas after — to Start.

**4.2. Start → Hybrid.**
When strict work lacks data or new ideas appear that require formation.
Snapshot is **recommended, not mandatory**.
Deltas before snapshot belong to Start; deltas after — to Hybrid.

**4.3. Transition without snapshot.**
Allowed. No mandatory flag. Each transition is logged
(`trigger: mode_transition`). Repeated transitions without snapshots are allowed.

**4.4. Manual transitions (prototype stage).**
At the prototype stage, transitions are made **manually** by the user via marker.
The model does **not** suggest transitions and does **not** activate them on its own.

---

## 5. State

DJUPP v0.4.2 assembled: Instruction + Core + Start + Hybrid + Transitions + Pending trigger (temporary).

**Not verified in a full run.** Only the entry cycle (activation, snapshot, checklist formation, one delta) has been observed.