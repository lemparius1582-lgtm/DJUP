Файл сформирован корректно: структура логичная, разделы последовательны, маркеры и синтаксис протокола описаны непротиворечиво, ссылки на документы указаны. Опечаток, ломающих смысл, не обнаружено. Ниже — перевод на английский для GitHub README.

---

# **DJUP** — a protocol for maintaining a work journal when working with AI

**DJUP** is a regulation/protocol for recording/capturing the **narrative of work** (what was done, what was found out, what was discarded, what remains) with the ability to transfer it to another chat and continue from the same point. It is not a chat imitation and not a context dump. It is a structured record of closures and boundaries.

This is not "magic," not "smart memory," not "an AI that remembers everything," and not "showing empathy." It is an agreement and a structure: what exactly is recorded, in what form, and when.

The idea appeared when, starting November 15, 2026, DeepSeek was forced to introduce restrictions and limits, and a number of open chats with active work became closed. Transferring work-in-progress to new models or chats, removing unnecessary information, code fragments, or error analyses so as not to overload the context, was painful. The idea arose to record intermediate results for coding or book writing and automatically save them from the chat — for example, with a py-script or a browser extension. Since closed chats could no longer be continued, DJUP appeared to prevent similar problems.

> _Experimental specification. Not a formal standard. Audits will find holes — that is expected._

---

## Who needs this

If you work with AI on a long task — a book, code, research — and hit limits: the context overflows, the service closes the chat, you want to switch to another model. All the correspondence remains in the old chat, and dragging it over manually is a torment.

**DJUP** proposes maintaining a **structured work journal** that can then be transferred to a new chat and continued from the same point.

If you have a huge context and do not hit limits, and you have no problems "communicating with machines" — perhaps you do not need it. The author says this honestly.

<details>
<summary><b>Why this was needed at all</b></summary>

A language model has no permanent memory. It does not "remember" you between chats. Within a single chat, it sees only what fits into its context — it is like a desktop of limited size. The desk overflows — some papers leave, and the model stops seeing the beginning of the conversation. Plus, services introduce limits and close chats.

**An adult analogy:** you keep a case in a folder. A folder has a tendency to run out. If you do not keep a register — what was done, what was decided, what was postponed — when moving to a new office you lose the thread. DJUP is exactly that register.

</details>

---

## What **DJUP** is (briefly)

<details>
<summary><b>What "protocol" means here</b></summary>

The word "protocol" here is not about diplomacy and not about network packets. It is a set of rules: who, what, and when records. Like a service instruction or a document-flow regulation.

You write to the model: "We work by **DJUP**." After that it behaves according to the described rules: it records closed items, makes checkpoints, and does not engage in freelancing. You write "turn off" — it returns to normal mode.

</details>

<details>
<summary><b>What it consists of</b></summary>

It is a "suitcase" for transferring work: profile, checklist, journal, snapshot. So that at any moment the case can be transferred to another chat or another model and continued without losing the thread.

- **Checklist.** Not a "list of ideas" but a hierarchy: stage → item → subitem. Like a work plan. An external index by which it is visible what is closed and what is not.
- **Delta journal.** A "delta" is a record of one closed item. Not a retelling of the correspondence but a short fixation: which item was closed, what was decided on it. The journal is cumulative; old records are not rewritten.
- **Profile.** A brief memo about you: language, pace, experience, work peculiarities. So that a new model does not start from scratch. Two levels: "user" (always transferred) and "work" (only together with a specific case).
     Examples:
   - Psychiatrist. I work with VBA parsers. Programs for automating routine tasks.
   - Writing a book about the interaction of AI and humans.
   - I like to philosophize about life and find new ideas inside AI.
- **Snapshot.** A checkpoint: a brief summary of the state at the moment of stopping. Not all records but "where we are, what is open, what remains." Like a save in a game, only for a work process.

</details>

<details>
<summary><b>What DJUP does not do</b></summary>

- Does not copy the chat in full. It is not a backup of the correspondence and not a dump of everything.
- Does not decide what is important. It records what you explicitly closed. Judgment is yours.
- Does not replace your head. The model is a secretary. The editor-in-chief is you.
- Does not transfer the hidden reasoning of the model and does not imitate an "emotional interlocutor."
- Does not "feel" fatigue. If a reminder "time to rest" appears — it is your own setting, not the AI's care.

</details>

---

## How it is enabled

By default DJUP is **off**. The model works as usual.

Enabling is a special marker on a separate line:
`[DJUP: Hybrid]`

Or

`[DJUP: Start]`

**Hybrid** — formation mode: the checklist is still being assembled, ideas are being collected.

**Start** — strict mode: the checklist is ready, execution is underway.

Disabling:

`[DJUP: off]`

Without the marker the model does not keep a journal. This is important: DJUP is not active "by itself"; it must be explicitly enabled. The model must not activate the mode on its own and does not propose transitions.

---

> **See it in action:** Want to see what a real model response looks like after sending `[DJUP: Hybrid]` (with a ready checklist, snapshot, and `[DJUP_LOG]`)? See the [live session example with a screenshot in LIVE_DJUP_ru.md](LIVE_DJUP_ru.md).

## Quick start

<details>
<summary><b>How to start in 5 minutes</b></summary>

1. Open a new chat.
2. Send **as a separate message** a short phrase: "Here is the **DJUP** protocol for reference. Do not activate until I give the marker." Then, **as the next message** — the text of `DJUP.md`. The model will read it, but the mode will not turn on.
3. Paste the profile (if you have one). If not — the model will form it itself.
4. Paste the checklist (if you already have one) or start in Hybrid.
5. Paste the work journal and the last snapshot (if they exist).
6. On a new line specify the mode: `[DJUP: Start]` or `[DJUP: Hybrid]`.
7. Work. The model will record changes (deltas) as items are closed.

**To disable:** write `[DJUP: off]` on a new line.

</details>

---

## If something does not work

- **The model does not activate the mode.** Check that the marker `[DJUP: Start]` or `[DJUP: Hybrid]` is on a **separate line**, not inside a quote and not in a code block.
- **`[DJUP_LOG]` is not output.** Check that DJUP is active (the marker is present) and logging is enabled.
- **A delta is not written.** Check that the checklist is formed (hierarchy stage → item → subitem) and that there was an explicit closure signal ("item closed," `[CLOSE: <path>]`).
- **The model responds dryly / softly, although it should not.** This is "tone leakage" (see the "Digital hygiene" section). Remind it about the style or use the role-switch marker.
- **Something else.** Write in the comments with a description of the problem.

---

## Digital hygiene (MANDATORY READING!)

<details>
<summary><b>On digital hygiene</b></summary>

A message from the model: `"Work is underway. The protocol is not activated. Perhaps this is a signal that it is time to take a break, Doc: stretch and have some tea."`

This is a conditional phrasing that can be calibrated at your discretion. You can insert anything here, the main thing is not to forget after a few days that it was you who told the model to write exactly that, and not the model that decided so.

**Examples:**
- It would not be bad to take a break
- Do not forget about the dumplings
- Do not forget to activate me
- Does it not seem to you that dawn is soon

**DJUP** does not teach the model to "feel" your fatigue. All reminders are your own setting. You set the rule: "If I work N iterations without a break — remind me to save and drink some tea." The model does not "see" that you are tired. It follows your rule. This is a digital hygiene tool, not an imitation of human attention.

**Please do not confuse a state-preservation protocol with an "empathetic AI." We are not creating an echo chamber. We are creating a notebook.**

</details>

---

## Risks and the human factor

<details>
<summary><b>On risks — without embellishment</b></summary>

This is an experimental specification, not a formal standard. The author warns directly:

- **The model may make things up.** Journal records must be checked: is this your thought or did the model invent it.
- **Bureaucratic paralysis.** If keeping the journal takes more time than the work itself — turn it off and work.
- **Atmosphere is lost.** The journal stores logic but not the "soul." Sometimes it is worth writing in your own words what inspired you.
- **Context leakage.** Everything you asked to be recorded will remain in the journal. The notebook is your area of responsibility.

_**DJUP** is a map. But the steering wheel is still in your hands._
_**DJUP** is a complex tool, and it requires discipline. Beware of traps (4 are listed, but there may be more, in particular those the author has already stopped noticing)._

</details>

---

## For engineers

**Technical details, invariants, open points**

**DJUP** is an append-only event log of checklist closures + a checkpoint mechanism for transferring work state between LLM sessions, with an explicit activation model via markers and non-judgmental recording semantics.

The formal contract (BNF, JSON schemas, state machine) is the subject of v1.0. Currently — an experimental specification with open points for contribution.

- Full technical briefing: TECH_BRIEF_ru.md
- Engineering audit notes: AUDIT_NOTES_ru.md

`[DJUP_LOG]` is the basic machine-readable block for external tools. In the `v0.4.x` branch the format is experimental: `log_version` has not yet been introduced, fields changed between v0.2–v0.4 without a formal bump. Stabilization of the format and introduction of a version is the subject of v1.0 (see AUDIT_NOTES_ru.md).

---

## Documents

- [DJUP.md](./DJUP.md) / [DJUP_ru.md](./DJUP_ru.md) — protocol specification (English / Russian)
- [DJUP_QuickStart.md](./DJUP_QuickStart.md) — quick start (English)
- [TECH_BRIEF.md](./TECH_BRIEF.md) / [TECH_BRIEF_ru.md](./TECH_BRIEF_ru.md) — technical briefing for engineers (English / Russian)
- [AUDIT_NOTES.md](./AUDIT_NOTES.md) / [AUDIT_NOTES_ru.md](./AUDIT_NOTES_ru.md) — engineering audit notes (English / Russian)
- [LIVE_DJUP.md](./LIVE_DJUP.md) / [LIVE_DJUP_ru.md](./LIVE_DJUP_ru.md) — live example of the protocol in action (English / Russian)

---

## Limitations

**DJUP v0.4.2** is an experimental specification. Many mechanisms await verification in real work. The full list is in [AUDIT_NOTES.md](./AUDIT_NOTES.md) / [AUDIT_NOTES_ru.md](./AUDIT_NOTES_ru.md).

This is not a flaw but an invitation to testing. If you find a problem — report it; if you have an improvement — make a PR.

---

## Roadmap

- **v0.5** — hybrid version (more humanity, less dryness).
- **DJUPSI** — a lightweight version for non-engineers (simple language, no markers).
- **Browser extension / Python script** — auto-copying of deltas, highlighting of markers.
- **v1.0** — formal contract (BNF, JSON schemas, state machine).

---

## Discussion and feedback

- **Email:** alexbobrov_medproect@list.ru
- **GitHub Discussions** — open discussions
- **GitHub Issues** — bugs and suggestions

---

## Support the project

If the protocol inspired you to new ideas, helped in your work, or simply proved useful — you can support the author:

- ⭐ **Give this repository a Star** — the author will be very pleased!

## Author

<img src="assets/author.jpg" width="200">

Made by a doctor for those who work with AI.

---

## License

MIT. Use, fork, improve. Credit the author in the source files.

---

## In one phrase

DJUP is a regulation for maintaining a structured work journal when working with AI: a checklist, records of closed items, control snapshots. So that at any moment the case can be transferred to another chat or another model and continued without losing the thread.

**Not magic. Discipline and a register. The steering wheel is in your hands.**

---

## Keywords

`llm`, `context-management`, `chatgpt`, `deepseek`, `handoff`, `prompt-engineering`, `ai-workflow`, `protocol`, `markdown`, `memory`, `context-transfer`, `chat-preservation`, `ai-agents`, `llm-memory`, `session-management`, `state-management`, `workflow-automation`

---

_If `DJUPP` appears somewhere instead of `DJUP` — it is a typo._
