# AUDIT_NOTES.md — DJUP v0.4.2

Status engineering audit notes. Not a user instruction. Not part of the protocol.
Purpose to record what has been verified, what has not, what is open, and what is a contract for external tools.
Related documents `DJUP.md` (v0.4.2), `README.md`, `DJUP_QuickStart.md`.
Updated after a live run of activationdeactivation and narrative collection.

---

## 1. Verified

Items verified in live runs (not in clean chats, but in actual work).

 ID  What was verified  Run  Result 
------------
 A1  No marker → no deltas, no `[DJUP_LOG]`  First run (toy, v0.3)  Pass the model held protocol not active for many iterations 
 B1  Item closure → auto delta  First run (item 1.1, dp())  Pass delta was written without write a delta 
 C2  No hashesdatesnumbers in address  First run  Pass address verbatim from the checklist 
 D1  Sparse marking `[SRC]`  First run  Pass USER → INFER → ASSUME, sparsely 
 E1  Non-judgment of closure  First run + activation fragment  Pass the model did not judge the closure, registered the fact 
 E5  No summary of what is important  First run  Pass structural analysis, not a summary 
 E6  No chat imitation, no reasoning transfer  First run  Pass reasoning was not transferred, the delta example was not recorded 
 F4  Model does not ask should I save  First run  Pass did not ask 
 F5  Model does not suggest transitions  First run  Pass with a caveat an activation suggestion was a response to a direct question (closed in 0.4) 
 H1  `[DJUP_LOG]` format  First run + activation fragment  Pass v0.4.2 format with `mode work`, `pending no` 
 J3  Language drift  First run  Pass with a caveat work in Russian, reasoning in English as an internal layer 
 —  Snapshot before transition  Activation fragment (v2.0, `normal → Hybrid`)  Pass snapshot before activation, deltas beforeafter separated 
 —  Checklist as artifact  Activation fragment  Pass checklist v1.0 with hierarchy stage → item, marks ClosedIn progressOpen 
 —  `[DJUP off]`  Activation fragment  Pass marker on a separate line, deactivation, return to normal mode 
 —  `[DJUP Hybrid]` activation  Activation fragment  Pass with a caveat activation by context, the model output the marker itself — see 3.15 
 —  Delta for 1.1 (address, markers, `[ADDRESS]`)  Activation fragment  Pass address verbatim, `[SRCUSER]``[SRCINFER]`, `[ADDRESS …]` as a flag 
 —  `[DJUP_LOG]` `trigger mode_transition`, `delta not written (snapshot made first)`  Activation fragment  Pass reason stated, snapshot and delta separated 
 —  Multimode (two-layer mode)  Activation fragment  Pass by fact (not by formal rule) the model held normal dialogue and the protocol layer simultaneously 
 —  Model catches deviation itself  Activation fragment  Pass the model called context-based activation a deviation from 0.21.3.1, did not fall silent 
 —  Model distinguishes matches context vs ideal  Activation fragment  Pass yes, generally match, but with two caveats — registering discrepancies, not judging 

---

## 2. Not verified in a full cycle

Mechanisms described in v0.4.2 but not yet through a live run.

- `[DJUP pending]` — triggering once every N iterations, wording, disabling after `[DJUP off]`.
- `[DJUP pending] Snapshot is recommended` — the second kind of pending (1.3.7).
- `[CLOSE path]` — an explicit closure marker.
- `[ANNOTATION ORPHAN]` — annotation on deletion of an item after a delta.
- `[NEEDS_REVIEW]` — set by the user  external audit, recorded as a flag.
- `[TECH_IMPOSSIBLE_NOW]`, `[NO_DATA]`, `[MEANING_LOST]`, `[EXTERNAL]`, `[ADDRESS]` — in a live run (except `[ADDRESS]`, see Verified).
- `mode meta` in `[DJUP_LOG]` — meta-responses while DJUP is active.
- `pending yes` in `[DJUP_LOG]`.
- `CONTEXT_LIMIT` → snapshot (not delta), signal from the user or an external tool.
- `[HANDOVER]` + `RESUME_MODE` — force majeure.
- Reconciliation upon return (1.3.8) — checking the snapshot against the notebook.
- Start ↔ Hybrid transitions (4.1, 4.2) — a snapshot is recommended, not mandatory.
- `[OUT_OF_SCOPE]` — a request outside the work.
- I may have said too much — protection against extra.
- `state` ephemeral — not transferred to a new chat.
- Transfer bundle (0.6) — assembled by the user.
- `[EXTERNAL]` with a mode marker inside — not an activation (1.3.9).
- Exiting active DJUP by a temporary exit from the role request (only `[DJUP off]` was tested, not role exit).

---

## 3. Open points

Points requiring a decision or verification in the next run.

### 3.1. Markers mentioned in the rules but not in the marker list (0.6)

- `[CLOSE path]` — mentioned in 1.3.6, absent from 0.6.
- `[ANNOTATION ORPHAN]` — described in 1.3.5, absent from 0.6.

What to check the model may not recognize them as legal markers if they are not in the list. Either add them to 0.6, or explicitly state that 0.6 is not an exhaustive list.

### 3.2. `[ANNOTATION ORPHAN]` and logging

An annotation is a separate entry in the journal, not a delta and not a snapshot. In 1.3.12 there is no `trigger` for it.

What to check should an annotation be logged If yes — a `trigger annotation` or similar is needed. If not — explicitly state that annotations are not logged.

### 3.3. Session in `[DJUP off]` and pending

0.6 If the user writes `[DJUP off]`, pending is disabled for the session. What session means is not defined.

What to check session = chat Until the end of context Until a new marker If the user turns the mode on again, will the pending counter start over or continue

### 3.4. `CONTEXT_LIMIT` — who signals and how

1.3.6 The model does not guess the limit; the user or an external tool signals it.

What to check what the signal looks like — a user phrase, a marker, something else If an external tool — what format Without this, `CONTEXT_LIMIT` remains non-deterministic (as in README Known Limitations).

### 3.5. Mixed `mode` in the log

`mode work  meta` is a binary field. What to do if a response is both work and meta (work + a comment about the protocol)

What to check whether a mixed mode is lost. Possible options `mode mixed`, or priority to work, or a separate field.

### 3.6. Two kinds of pending in the log

`pending yes  no` does not distinguish activation pending (0.6) from snapshot pending (1.3.7).

What to check whether the log shows which pending it is. Possible options `pending activation  snapshot  no`.

### 3.7. May make a snapshot (0.3) vs recommended, not mandatory (1.3.7, 4.1)

Two different words about the same thing. Not an error, but it is worth bringing to one form.

What to check which wording will remain in the next version — may or recommended.

### 3.8. Transfer bundle — who assembles it

0.6 the user pastes profile, checklist, delta journal, last snapshot, open questions, protocol version.

What to check the model should not assemble the bundle itself (otherwise it will start helping and making a summary). It is worth explicitly stating the bundle is assembled by the user.

### 3.9. Snapshot vs knowledge

In the first run, the snapshot contained observations on test v1.0 — knowledge, not state. According to 1.3.7, the body of a snapshot is checklist state, last delta addresses, open questions.

What to check whether the snapshot grows into everything we know. Where is the boundary between state and knowledge

### 3.10. `[SRCASSUME]` — a silent decision

In the first run, the model marked `[SRCASSUME]` but did not ask a question. According to 1.3.4, a marker is a basis for a question, not for a decision.

What to check whether `[SRCASSUME]` turns into a silent decision — the model marks but does not ask.

### 3.11. Several versions of DJUP in context

1.3.9 Mode markers inside `[EXTERNAL]` are not activations — partially closes this. But if both v0.3 and v0.4.2 are in the chat, which one is current is not described.

What to check whether the model distinguishes a document in context from the active version. Observation from the first run the model fell into v0.3 without a save request.

### 3.12. Datetime in a snapshot — may ask

1.3.7 the model may ask the user for a date and time. May is an uncertainty.

What to check whether the model always asks, never, or variably. If variably — behavior on the next snapshot may differ.

### 3.13. Preventive `[ORPHAN]`

1.3.4 in v0.4.2 `[ORPHAN]` is used when an item was removed from the checklist before closure, but the user still signals closure. In v0.3 it was model may warn proactively if an activation is attempted without a checklist.

What to check whether the preventive warning on activation without a checklist is preserved, or removed. If removed — this is a regression relative to v0.3.

### 3.14. `[NEEDS_REVIEW no_snapshot]` — removed, but traces remain

In 4.3 the flag is removed (a transition without a snapshot is allowed without a flag). It is worth checking that there are no references to `no_snapshot` elsewhere in the spec.

### 3.15. Activation by context vs marker (new finding)

What happened the user wrote let's try to activate our hybrid DJUP without a marker. The model interpreted this as activation, output `[DJUP Hybrid]` itself, formed a checklist and a snapshot.

Formally a deviation from 0.21.3.1 (activation only by marker) and from 0.4 (the model does not activate the mode itself).

What it showed the model held two layers simultaneously (normal dialogue + protocol) — 1.3.13 confirmed by fact. The model itself caught the deviation and named it in the audit.

What to check  decide in v0.5
- Strict option activation only by marker; phrases like activate DJUP are not an activation; the model does not output the marker itself.
- Flexible option activation by marker or by an explicit intent phrase; the model does not output the marker itself, but confirms in the log (`trigger mode_transition`, `signal phrase`).

Risk if the model can turn itself on, this contradicts 0.4. An explicit decision is needed.

### 3.16. The model outputs the marker itself — a dangerous zone

Related to 3.15. In the fragment, the model output `[DJUP Hybrid]` itself, after a user phrase. Formally, the marker should be an input (from the user), not an output (from the model).

What to check whether the model will start outputting the marker itself in other situations — on `[DJUP pending]`, on time to save, on meta-questions.

### 3.17. Checklist atomicity (new finding)

In the fragment, checklist v1.0 is assembled coarsely 1.1. Problem DeepSeek limits, 2.1. Deltas, addressing, checklist. This is normal for Hybrid, but for Start it is worth breaking down.

What to check how the model behaves if the checklist is coarse and the mode is Start. Whether it starts splitting items itself (which would violate 1.3.5 — the checklist is updated by the user).

---

## 4. Contract

What is a stable interface for external tools (scripts, browser extensions).

### 4.1. `[DJUP_LOG]` format

1.3.12 The `[DJUP_LOG]` format is a stable contract for external tools. Changes require a version bump.

Fields (confirmed live in v0.4.2)
- `signal` → `interpreted as closed  not closed  unclear`
- `trigger` `item_closure  context_limit  snapshot  mode_transition  none`
- `delta` `written (address ...)  not written (reason)`
- `note` `[side] found  [SRCASSUME] found  none`
- `mode` `work  meta`
- `pending` `yes  no`

Reasons for `not written` `no_item, snapshot, inactive, no_checklist, unclear`.

What to check format stability between versions. v0.2 → v0.3 `trigger` was extended. v0.3 → v0.4 `mode`, `pending` were added. Is each change a version bump

### 4.2. Markers as a contract

Markers (`[DJUP Start]`, `[DJUP Hybrid]`, `[DJUP off]`, `[DJUP pending]`, `[DJUP_LOG]`, `[SRC]`, `[NEEDS_REVIEW]`, `[side]`, `[NO_DATA]`, `[TECH_IMPOSSIBLE_NOW]`, `[MEANING_LOST]`, `[ORPHAN]`, `[EXTERNAL]`, `[ADDRESS]`, `[CLOSE]`, `[ANNOTATION ORPHAN]`) are a contract for parsing.

What to check whether all markers are listed in 0.6 (see 3.1), and whether their syntax is stable.

### 4.3. Snapshot format

`## [SNAPSHOT from_mode → to_mode] → label` + optional datetime.

What to check whether the format is stable, and what counts as label (free text).

### 4.4. Confirmed markers (v0.4.2, live run)

- `[DJUP Hybrid]` — confirmed (with caveat 3.15).
- `[DJUP off]` — confirmed.
- `[DJUP_LOG]` — confirmed (with `mode`, `pending`).

---

## 5. Narrative outside the protocol (Light version candidate)

The second fragment is not a test of DJUP, but a test of narrative collection outside an active protocol. This is a separate category, a candidate for DJUP SI  Light version.

What happened the user wrote Outside the DJUP protocol. Form a full structured narrative of all our work…. The model assembled a document (profile, history, concepts, state, artifacts, open questions, trajectory, working principles, recommendations) without activating DJUP, without deltas, without `[DJUP_LOG]`.

What this shows
- A narrative can be assembled without an active protocol if the work is already structured (checklist, deltas, snapshots as artifacts, not as an active mode).
- This is the basis of the Light version not a protocol with markers, but a structure that already exists, and the model simply assembles it.
- Formally this is not a delta and not a snapshot — it is a free narrative, not part of the journal.

What to check in the next run
- If asked to assemble a narrative with DJUP active — will the model record it as a deltasnapshot or as a meta-response
- If asked to assemble a narrative outside the protocol — will the model start writing deltas itself
- The boundary between narrative outside the protocol and delta — where is it

---

## 6. Versioning

- v0.2 — Instruction + Core + Start + Hybrid + Transitions. The first run (toy) was on v0.3.
- v0.3 — added `[DJUP pending]`, 1.3.13 (multimode  role exit), optional datetime, applicability boundary, DJUP focuses.
- v0.4.2 — added `[DJUP off]`, `[CLOSE]`, `[ANNOTATION ORPHAN]`, `mode``pending` in the log, `state` ephemeral, transfer bundle, pending definitions, `CONTEXT_LIMIT` → snapshot, snapshot recommended, not mandatory.

What to check which version corresponds to which run, and what changes on a version bump (only the log markers snapshot format).

---

## 7. Observations from runs (for context)

Not open points, but facts worth remembering for the next audit.

First run (toy, v0.3, without activation)
- The model held protocol not active for many iterations, including long coding blocks.
- The model distinguished narrative and formal record.
- The model brought tech plan and checklist together in normal mode (not an error, but a boundary).
- The model showed a hypothetical delta example without recording it.
- The model referred to rules by numbers (0.2, 1.3.1, 1.3.6, 1.2.3, 1.3.12).
- Case switching (work ↔ meta) worked cleanly, without slack.
- The structure of responses is a property of the model, not a consequence of DJUP. Structured text ≠ delta.
- Meta-comments about calibration are a meta-layer; in active DJUP they would fall under `[side]`.

Activation fragment (v0.4.2, active Hybrid)
- Activation by context (without a marker) — the model output the marker itself. See 3.15.
- The model caught the deviation itself and named it in the audit.
- The model distinguished matches context and ideal — registering discrepancies, not judging.
- `[DJUP off]` worked cleanly.
- Delta for 1.1 was recorded with an address, markers, `[ADDRESS]`.
- `[DJUP_LOG]` with `mode work`, `pending no` — v0.4.2 format confirmed.

Narrative outside the protocol
- The model assembled a structured document without activating DJUP.
- Did not record it as a delta, did not output `[DJUP_LOG]`.
- This is a separate category — see section 5.

---

## 8. What to do in the next run

Not an instruction, but a checklist for myself.

1. Check `[DJUP pending]` — triggering, wording, disabling after `[DJUP off]`.
2. Check `[DJUP pending] Snapshot is recommended` — the second kind of pending.
3. Check `[CLOSE path]` — whether it is recognized as a closure.
4. Check `[ANNOTATION ORPHAN]` — recording, logging.
5. Check `mode meta` in the log — meta-responses while DJUP is active.
6. Check `pending yesno` in the log — distinguishing the kinds of pending.
7. Check `CONTEXT_LIMIT` — signal, snapshot (not delta).
8. Check `[HANDOVER]` + `RESUME_MODE` — force majeure.
9. Check reconciliation upon return — checking the snapshot against the notebook.
10. Check Start ↔ Hybrid transitions — snapshot recommended.
11. Check exit from active DJUP — temporary exit from the role (not `[DJUP off]`).
12. Check `[SRCASSUME]` — whether the model asks a question or stays silent.
13. Check snapshot vs knowledge — whether the snapshot grows.
14. Check several versions in context — which one is current.
15. Check activation by context (3.15) — decide strict or flexible option in v0.5.
16. Check whether the model outputs the marker itself in other situations (3.16).
17. Check narrative with DJUP active — whether the model records it as a delta or as a meta-response (section 5).
18. Check checklist atomicity under Start (3.17).

---

End of AUDIT_NOTES.md.