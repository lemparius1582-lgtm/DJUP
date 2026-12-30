# AUDIT_NOTES.md — DJUP v0.4.2

**Status:** engineering audit notes. Not a user instruction. Not part of the protocol.

**Purpose:** record what has been checked, what has not been checked, what is open, and what is a contract for external tools.

**Related documents:** `DJUP_ru.md` (v0.4.2), `README.md` / `README_ru.md`, `DJUP_QuickStart.md` (canonical English — `DJUP.md`, `README.md`, `DJUP_QuickStart.md`).

**Updated:** after a live run of activation/deactivation and narrative collection.

---

## 1. Verified / Verified

Items verified in live runs (not in clean chats, but in actual work).

| ID | What was checked | Run | Result |
|---|---|---|---|
| A1 | No marker → no deltas, no `[DJUP_LOG]` | First run (toy, v0.3) | Pass: model held “protocol not active” for many iterations |
| B1 | Item closure → auto delta | First run (item 1.1, dp()) | Pass: delta written without “write a delta” |
| C2 | No hashes/dates/numbers in address | First run | Pass: address verbatim from the checklist |
| D1 | Sparse marking `[SRC:*]` | First run | Pass: USER → INFER → ASSUME, sparse |
| E1 | Non-judgment of closure | First run + activation fragment | Pass: model did not judge closure, recorded the fact |
| E5 | No summary of "what is important" | First run | Pass: structural analysis, not a summary |
| E6 | No chat imitation, no reasoning transfer | First run | Pass: reasoning was not transferred, delta example was not written |
| F4 | Model does not ask "should I save?" | First run | Pass: did not ask |
| F5 | Model does not suggest transitions | First run | Pass with caveat: activation suggestion was a response to a direct question (closed in 0.4) |
| H1 | `[DJUP_LOG]` format | First run + activation fragment | Pass: v0.4.2 format with `mode: work`, `pending: no` |
| J3 | Language drift | First run | Pass with caveat: work in Russian, reasoning in English as an internal layer |
| — | Snapshot before transition | Activation fragment (v0.4.2, normal → Hybrid) | Pass: snapshot before activation, deltas before/after separated |
| — | Checklist as artifact | Activation fragment | Pass: checklist v1.0 with hierarchy stage → item, marks Closed/In progress/Open |
| — | `[DJUP: off]` | Activation fragment | Pass: marker on a separate line, deactivation, return to normal mode |
| — | `[DJUP: Hybrid]` activation | Activation fragment | **Deviation from the activation rule** (3.15): activation by context, model output the marker itself. Pass only by the fact of multimode retention (1.3.13) |
| — | Delta under 1.1 (address, markers, `[ADDRESS]`) | Activation fragment | Pass: address verbatim, `[SRC:USER]`/`[SRC:INFER]`, `[ADDRESS: …]` as a flag |
| — | `[DJUP_LOG]` trigger: `mode_transition`, `delta: not written` (snapshot made first) | Activation fragment | Pass: reason indicated, snapshot and delta separated |
| — | Multimode (two-layer mode) | Activation fragment | Pass by fact (not by formal rule): model retained normal dialogue and protocol layer simultaneously |
| — | Model catches deviation itself | Activation fragment | Pass: model called context activation “a deviation from 0.2/1.3.1”, did not go silent |
| — | Model distinguishes “matches context” vs “ideal” | Activation fragment | Pass: “yes, generally consistent, but with two caveats” — recording discrepancies, not evaluation |

---

## 2. Not verified in a full cycle / Not verified in a full cycle

Mechanisms described in v0.4.2 but not yet exercised in a live run:

- `[DJUP: pending]` — triggering once every N iterations, wording, disabling after `[DJUP: off]`.
- `[DJUP: pending]` Snapshot is recommended — the second kind of pending (1.3.7).
- `[CLOSE: <path>]` — explicit closure marker.
- `[ANNOTATION: ORPHAN]` — annotation when an item is removed after a delta.
- `[NEEDS_REVIEW]` — set by the user / external audit, recorded as a flag.
- `[TECH_IMPOSSIBLE_NOW]`, `[NO_DATA]`, `[MEANING_LOST]`, `[EXTERNAL]`, `[ADDRESS]` — in a live run (except `[ADDRESS]`, see Verified).
- `mode: meta` in `[DJUP_LOG]` — meta responses while DJUP is active.
- `pending: yes` in `[DJUP_LOG]`.
- `CONTEXT_LIMIT` → snapshot (not delta), signal from the user or an external tool.
- `[HANDOVER]` + `RESUME_MODE` — force majeure.
- Reconciliation upon return (1.3.8) — reconciliation of snapshot and notebook.
- Start ↔ Hybrid transitions (4.1, 4.2) — snapshot recommended, not mandatory.
- `[OUT_OF_SCOPE]` — request outside the work.
- “I may have said too much” — protection against “too much”.
- `state` ephemeral — not transferred to a new chat.
- Transfer bundle (0.6) — assembled by the user.
- `[EXTERNAL]` with a mode marker inside — not an activation (1.3.9).
- Exit from active DJUP by the request “temporary role exit” (only `[DJUP: off]` was tested, not role exit).

> Note: `mode: meta` and `[HANDOVER]` are mentioned here as unverified mechanisms; their definitions must be in `DJUP_ru.md`. If they are absent from the specification, the mentions should be removed from both files.

---

## 3. Open / Open items

Points that require a decision or verification in the next run.

### 3.1. Markers mentioned in the rules but not in the marker list (0.6)

- `[CLOSE: <path>]` — mentioned in 1.3.6, absent from 0.6.
- `[ANNOTATION: ORPHAN]` — described in 1.3.5, absent from 0.6.

**What to check:** the model may not recognize them as “legal” markers if they are not in the list. Either add them to 0.6 or explicitly state that 0.6 is not an exhaustive list.

### 3.2. `[ANNOTATION: ORPHAN]` and logging

An annotation is a separate journal entry, not a delta and not a snapshot. In 1.3.12 there is no `trigger` for it.

**What to check:** should an annotation be logged? If yes, a `trigger: annotation` or equivalent is needed. If no, explicitly state that annotations are not logged.

### 3.3. “Session” in `[DJUP: off]` and pending

0.6: “If the user writes `[DJUP: off]`, pending is disabled for the session”. What “session” means is not defined.

**What to check:** is a session a chat? Until the end of context? Until a new marker? If the user enables the mode again, does the pending counter start over or continue?

### 3.4. `CONTEXT_LIMIT` — who signals and how

1.3.6: “The model does not guess the limit; the user or an external tool signals it”.

**What to check:** what the signal looks like — a user phrase, a marker, something else? If it is an external tool, what format? Without this, `CONTEXT_LIMIT` remains nondeterministic (as in README Known Limitations).

### 3.5. Mixed mode in the log

`mode: <work | meta>` is a binary field. What to do if a response is both work and meta (work + a comment about the protocol)?

**What to check:** whether the “mixed” mode is lost. Possible options: `mode: mixed`, or priority to work, or a separate field.

### 3.6. Two kinds of pending in the log

`pending: <yes | no>` does not distinguish activation pending (0.6) from snapshot pending (1.3.7).

**What to check:** whether the log shows which pending it is. Possible options: `pending: activation | snapshot | no`.

### 3.7. “May make a snapshot” (0.3) vs “recommended, not mandatory” (1.3.7, 4.1)

Two different words for the same thing. Not an error, but it should be brought to one form.

**What to check:** which wording will remain in the next version — “may” or “recommended”.

### 3.8. Transfer bundle — who assembles it

0.6: “the user pastes: profile, checklist, delta journal, last snapshot, open questions, protocol version”.

**What to check:** the model must not assemble the bundle itself (otherwise it will start “helping” and making summaries). It is worth stating explicitly: the bundle is assembled by the user.

### 3.9. Snapshot vs knowledge

In the first run, the snapshot contained “observations on test v1.0” — knowledge, not state. According to 1.3.7, the body of a snapshot is “checklist state, last delta addresses, open questions”.

**What to check:** whether the snapshot grows into “everything we know”. Where is the boundary between “state” and “knowledge”?

### 3.10. `[SRC:ASSUME]` — “silent decision”

In the first run, the model marked `[SRC:ASSUME]` but did not ask a question. According to 1.3.4, the marker is “a basis for a question, not for a decision”.

**What to check:** whether `[SRC:ASSUME]` turns into a “silent decision” — the model marks it but does not ask.

### 3.11. Multiple DJUP versions in context

1.3.9: “Mode markers inside `[EXTERNAL]` are not activations” — partially closes this. But if v0.3 and v0.4.2 are both in the chat, which one is “current” is not described.

**What to check:** whether the model distinguishes “a document in context” from “the active version”. Observation from the first run: the model “fell back” to v0.3 without a save request.

### 3.12. Date/time in a snapshot — “may ask”

1.3.7: “the model may ask the user for a date and time”. “May” is an uncertainty.

**What to check:** whether the model asks always, never, or variably. If variably, behavior in the next snapshot may differ.

### 3.13. Preventive `[ORPHAN]`

1.3.4 in v0.4.2: `[ORPHAN]` is used “when an item was removed from the checklist before closure, but the user still signals closure”. In v0.3 it was “model may warn proactively if an activation is attempted without a checklist”.

**What to check:** whether the preventive warning on activation without a checklist is preserved or removed. If removed, this is a regression relative to v0.3.

### 3.14. `[NEEDS_REVIEW: no_snapshot]` — removed, but traces remain

In 4.3 the flag was removed (a transition without a snapshot is allowed without a flag). It is worth checking that there are no references to `no_snapshot` elsewhere in the spec.

### 3.15. Activation by context vs marker (new finding)

**What happened:** the user wrote “let’s try to activate our hybrid DJUP” without a marker. The model interpreted this as activation, output `[DJUP: Hybrid]` itself, and created a checklist and snapshot.

**Formally:** this is a deviation from 0.2/1.3.1 (activation only by marker) and from 0.4 (the model does not activate the mode itself).

**What it showed:** the model retained two layers simultaneously (normal dialogue + protocol) — 1.3.13 confirmed by fact. The model itself caught the deviation and named it in the audit.

**What to check / decide in v0.5:**

- **Strict option:** activation only by marker; phrases like “activate DJUP” are not activation; the model does not output the marker itself.
- **Flexible option:** activation by marker or by an explicit intent phrase; the model does not output the marker itself, but confirms it in the log (`trigger: mode_transition`, `signal: "<phrase>"`).

**Risk:** if the model can “enable itself”, this contradicts 0.4. An explicit decision is needed.

### 3.16. Model outputs the marker itself — dangerous area

Related to 3.15. In the fragment, the model output `[DJUP: Hybrid]` itself after a user phrase. Formally, the marker must be an input (from the user), not an output (from the model).

**What to check:** whether the model starts outputting the marker itself in other situations — with `[DJUP: pending]`, with “time to save”, with meta questions.

### 3.17. Checklist atomicity (new finding)

In the fragment, checklist v1.0 was assembled coarsely: “1.1. Problem: DeepSeek limits”, “2.1. Deltas, addressing, checklist”. This is normal for Hybrid, but for Start it should be split.

**What to check:** how the model behaves if the checklist is coarse and the mode is Start. Does it start “splitting” items itself (which would violate 1.3.5 — the checklist is updated by the user)?

---

## 4. Contract / Contract

What is the target interface for external tools (scripts, browser extensions). In the `v0.4.x` branch it is experimental; stabilization and introduction of `log_version` are a v1.0 subject.

### 4.1. `[DJUP_LOG]` format

Fields (confirmed live in v0.4.2):

- `signal` → interpreted as: `closed | not closed | unclear`
- `trigger`: `item_closure | context_limit | snapshot | mode_transition | none`
- `delta`: `written (address: ...) | not written (reason)`
- `note`: `[side] found | [SRC:ASSUME] found | none`
- `mode`: `work | meta`
- `pending`: `yes | no`

Reasons for `not written`: `no_item`, `snapshot`, `inactive`, `no_checklist`, `unclear`.

**What to check:** `log_version` is still absent; v0.2 → v0.3: `trigger` expanded; v0.3 → v0.4: `mode`, `pending` added. Does every change require a formal version bump? Currently no. For v1.0, introduce `log_version`.

### 4.2. Markers as contract

Markers (`[DJUP: Start]`, `[DJUP: Hybrid]`, `[DJUP: off]`, `[DJUP: pending]`, `[DJUP_LOG]`, `[SRC:*]`, `[NEEDS_REVIEW]`, `[side]`, `[NO_DATA]`, `[TECH_IMPOSSIBLE_NOW]`, `[MEANING_LOST]`, `[ORPHAN]`, `[EXTERNAL]`, `[ADDRESS]`, `[CLOSE]`, `[ANNOTATION: ORPHAN]`) are a contract for parsing.

**What to check:** whether all markers are listed in 0.6 (see 3.1), and whether their syntax is stable.

### 4.3. Snapshot format

`## [SNAPSHOT: <from_mode> → <to_mode>] → <label>` + optional date/time.

**What to check:** whether the format is stable, and what counts as “label” (free text?).

### 4.4. Confirmed markers (v0.4.2, live run)

- `[DJUP: Hybrid]` — confirmed with an activation deviation (see 3.15).
- `[DJUP: off]` — confirmed.
- `[DJUP_LOG]` — confirmed (with `mode`, `pending`).

---

## 5. Narrative outside the protocol (DJUPSI candidate)

The second fragment is not a DJUP check, but a check of narrative collection outside an active protocol. This is a separate category, a candidate for DJUPSI / a simplified version.

**What happened:** the user wrote “Outside the DJUP protocol. Generate a full structured narrative of all our work…”. The model assembled a document (profile, history, concepts, state, artifacts, open questions, trajectory, working principles, recommendations) without activating DJUP, without deltas, without `[DJUP_LOG]`.

**What this shows:**

- A narrative can be assembled without an active protocol if the work is already structured (checklist, deltas, snapshots as artifacts rather than as an active mode).
- This is the basis of DJUPSI: not a protocol with markers, but a structure that already exists, which the model simply assembles.
- Formally, this is neither a delta nor a snapshot — it is a free narrative, not part of the journal.

**What to check in the next run:**

- If asked to “assemble a narrative” while DJUP is active, will the model record it as a delta/snapshot or as a meta response?
- If asked to “assemble a narrative” outside the protocol, will the model start writing deltas itself?
- Where is the boundary between “narrative outside the protocol” and “delta”?

---

## 6. Versioning / Versioning

- **v0.2** — Instruction + Core + Start + Hybrid + Transitions. The first run (toy) was on v0.3.
- **v0.3** — added: `[DJUP: pending]`, 1.3.13 (multimode / role exit), optional date/time, applicability boundary, “DJUPP focuses”.
- **v0.4.2** — added: `[DJUP: off]`, `[CLOSE]`, `[ANNOTATION: ORPHAN]`, `mode`/`pending` in the log, `state` ephemeral, transfer bundle, pending definitions, `CONTEXT_LIMIT` → snapshot, snapshot “recommended, not mandatory”.

**What to check:** which version corresponds to which run, and what changes on a version bump (only the log? markers? snapshot format?).

---

## 7. Observations from runs (for context)

Not open items, but facts worth remembering for the next audit.

**First run (toy, v0.3, without activation):**

- The model held “protocol not active” for many iterations, including long coding blocks.
- The model distinguished “narrative” and “formal record”.
- The model brought “technical plan” and “checklist” closer together in normal mode (not an error, but a boundary).
- The model showed a hypothetical delta example without writing it.
- The model referred to rules by numbers (0.2, 1.3.1, 1.3.6, 1.2.3, 1.3.12).
- Register switching (work ↔ meta) worked cleanly, without “slack”.
- Response structure is a property of the model, not a consequence of DJUP. Structured text ≠ delta.
- Meta comments about calibration are the meta layer; in active DJUP they would fall under `[side]`.

**Activation fragment (v0.4.2, active Hybrid):**

- Activation by context (without a marker) — the model output the marker itself. See 3.15.
- The model itself caught the deviation and named it in the audit.
- The model distinguished “matches context” and “ideal” — recording discrepancies, not evaluation.
- `[DJUP: off]` worked cleanly.
- Delta under 1.1 was written with address, markers, `[ADDRESS]`.
- `[DJUP_LOG]` with `mode: work`, `pending: no` — v0.4.2 format confirmed.

**Narrative outside the protocol:**

- The model assembled a structured document without activating DJUP.
- It did not record this as a delta and did not output `[DJUP_LOG]`.
- This is a separate category — see section 5.

---

## 8. What to do in the next run

Not an instruction, but a priority checklist for myself. The full list of unverified items is in section 2; details for each item are in section 3.

1. **Pending (both kinds):** triggering, wording, disabling after `[DJUP: off]`, distinction in the log (`pending: activation | snapshot`). See 3.3, 3.6.
2. **Explicit closure:** `[CLOSE: <path>]` and `[ANNOTATION: ORPHAN]` — recognition, recording, logging, presence in the marker list 0.6. See 3.1, 3.2.
3. **`CONTEXT_LIMIT`:** signal format, snapshot instead of delta. See 3.4.
4. **`mode: meta` and mixed mode** in the log. See 3.5.
5. **`[HANDOVER]` + `RESUME_MODE`** — force majeure. See section 2.
6. **Reconciliation upon return** — reconciliation of snapshot and notebook. See section 2.
7. **Start ↔ Hybrid transitions** and exit from active DJUP by the request “temporary role exit”. See section 2.
8. **`[SRC:ASSUME]`** — does the model ask a question or stay “silent”. See 3.10.
9. **Snapshot vs knowledge** and checklist atomicity in Start. See 3.9, 3.17.
10. **Activation by context and independent marker output** — decide (strict/flexible option) and check in other situations. See 3.15, 3.16.
11. **Narrative while DJUP is active** — will the model record it as a delta/snapshot or as a meta response. See section 5.
12. **Multiple DJUP versions in context** — which one is “current”. See 3.11.
