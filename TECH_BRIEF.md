
Without a marker — normal mode, deltas are not written. The model does not activate the mode itself, does not suggest transitions, does not ask "should I save?".

**Pending trigger** (temporary, prototype): once every N iterations (default 10) during active work without a marker, the model appends a service line `[DJUP: pending] …`. Not part of the protocol, not a delta, not a suggestion to activate, not transferred to a new chat. Disabled via `[DJUP: off]`.

**Logging** (`[DJUP_LOG]`) — temporary, only when DJUP is active. The format is a **stable contract for external tools** (scripts, browser extensions); a change requires a version bump. Not transferred to a new chat.

---

## Modes and transitions

- **Start** — strict: checklist is mandatory, execution, side knowledge only with `[side]`, new items — only by explicit update of the checklist by the user.
- **Hybrid** — soft: checklist may be incomplete/absent, new ideas may become items.
- **Transitions** — manually, by marker. The model does not suggest. A snapshot before a transition is **recommended, but not mandatory**. A transition without a snapshot is allowed, logged (`trigger: mode_transition`).
- `[DJUP: off]` — a focus exit, not a mode transition; a snapshot is not required.

---

## Open points (from audit results)

These are not bugs, but **entry points for an engineer**:

- No formal grammar for markers (BNF).
- No JSON schemas for deltas / snapshot / `[DJUP_LOG]`.
- `CONTEXT_LIMIT` is not deterministic — the model does not guess the limit; the signal must come from the user or an external tool.
- The `[NEEDS_REVIEW]` boundary (user / system) is fuzzy.
- Two `ORPHAN` mechanisms (a flag in the delta body and `[ANNOTATION: ORPHAN]` on deletion after recording) are not unified.
- No `log_version` in `[DJUP_LOG]`.
- No explicit state machine (transitions are described in text).

The full list is in `AUDIT_NOTES.md`. PRs are welcome.

---

## What has been tested, what has not

The initial cycle has been tested: activation, snapshot, checklist formation, one iteration of deltas. **Not tested in a full cycle:** pending, `[DJUP: off]`, `[NEEDS_REVIEW]`, `mode: meta`, HANDOVER, `CONTEXT_LIMIT`, reconciliation upon return, Start ↔ Hybrid transitions.

---

## Design philosophy (why this way and not otherwise)

- **Transfer is a consequence, not the goal.** The goal is fixing the narrative (what was done / found / discarded / remains) so that it is not lost. Transferability is a side effect.
- **Focus, not a vector.** The model structures responses anyway; the protocol narrows the focus on what counts as a record of state versus just text.
- **The protocol does not control tone.** "Tone leakage" is a known limitation: the model's tone depends on context, DJUP does not normalize it.
- **Human judgment is the main thing.** The model is a secretary, not an author. The editor-in-chief is the user. Hence non-judgmental and `[SRC:*]` markers.

---

## Where an engineer should start

1. Read `DJUP.md` (specification) and `AUDIT_NOTES.md` (the holes).
2. Look at `[DJUP_LOG]` as a contract: it is the most "engineering" part — a stable format suitable for parsing by external tools.
3. Entry points for PRs: BNF for markers, JSON schemas, `log_version`, unification of `ORPHAN`, an explicit state machine.
4. Roadmap: v0.5 (hybrid, more human), DJUP SI (simplified version for non-engineers), extension/script for auto-copying deltas, v1.0 (formal contract: BNF, JSON schemas, state machine).

---

In one phrase for an engineer: **DJUP is an append-only event log of checklist closures + a checkpoint mechanism for transferring work state between LLM sessions, with an explicit activation model via markers and non-judgmental recording semantics; the formal contract (BNF, JSON, state machine) is the subject of v1.0, now — an experimental specification with open points for contribution.**