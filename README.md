# **DJUP** — a protocol for keeping a work journal while working with AI

**DJUP** is a regulation/protocol for recording/fixing the **narrative of work** (what was done, what was found out, what was discarded, what remains) with the ability to transfer it to another chat and continue from the same place. It is not a chat imitation and not a context dump. It is a structured record of closures and boundaries.

This is not "magic", not "smart memory", not "AI that remembers everything" or "shows empathy". It is an agreement and a structure.

The idea came when, on November 15, 2026, DeepSeek was forced to introduce restrictions and limits, and a number of open chats with active work became closed. Transferring work to new models or chats — deleting unnecessary information, code fragments, or error analyses so as not to overload the context — was painful. The idea arose to record intermediate results in coding or book writing and automatically save them from the chat — for example, with a Python script or a browser extension. Since closed chats could no longer be continued, DJUP appeared to prevent similar problems in the future.

> _Experimental specification. Not a formal standard. Audits will find holes — that's expected._

---

## Who is this for

If you work with AI on a long task — a book, code, research — and hit limits: the context overflows, the service closes the chat, you want to switch to another model. All the correspondence stays in the old chat, and dragging it manually is a pain.

**DJUP** suggests keeping a **structured work journal** that can then be transferred to a new chat and continued from the same place.

If you have a huge context and never hit limits, and you have no problems "communicating with machines" — maybe you don't need it. The author says this honestly.

---

## What **DJUP** is (briefly)

<details>
<summary><b>What "protocol" means here</b></summary>

The word "protocol" here is not about diplomacy and not about network packets. It is a set of rules: who records what and when. Like a service instruction or a document-flow regulation.

You write to the model: "We work by **DJUP**". After that, it behaves according to the described rules: it records closed items, makes checkpoints, and does not improvise. You write "turn it off" — it returns to normal mode.

</details>

<details>
<summary><b>What it consists of</b></summary>

- **Checklist.** Not a "list of ideas", but a hierarchy: stage → item → sub-item. Like a work plan. An external index by which you can see what is closed and what is not.
- **Delta journal.** A "delta" is a record of one closed item. Not a retelling of the correspondence, but a short fixation: which item was closed, what was decided on it. The journal is cumulative; old records are not rewritten.
- **Profile.** A brief memo about you: language, tempo, experience, work habits. So that a new model does not start from scratch. Two levels: "user" (always transferred) and "work" (only together with a specific task).
     Examples:
   - Psychiatrist. I work with VBA parsers. Programs for automating routine tasks.
   - Writing a book about human–AI interaction.
   - I like to philosophize about life and find new ideas inside AI.

- **Snapshot.** A checkpoint: a brief summary of the state at the moment of stopping. Not all records, but "where we are, what is open, what remains". Like a save in a game, only for a work process.

</details>

<details>
<summary><b>What DJUP does NOT do</b></summary>

- Does not copy the chat entirely. This is not a backup of the correspondence and not a dump of everything.
- Does not decide what is important. It records what you explicitly closed. Judgment is yours.
- Does not replace your head. The model is a secretary. The editor-in-chief is you.
- Does not transfer the model's hidden reasoning and does not imitate an "emotional interlocutor".
- Does not "feel" fatigue. If a reminder "time to rest" appears — it is your own setting, not AI's care.

</details>

---

## How to turn it on

By default, DJUP is **off**. The model works as usual.

Activation is a special mark on a separate line:

`[DJUP: Hybrid]`

Or

`[DJUP: Start]`

**Hybrid** — formation mode: the checklist is still being formed, ideas are being collected.

**Start** — strict mode: the checklist is ready, execution is underway.

Deactivation:

`[DJUP: off]`

Without a marker, the model does not keep a journal. This is important: DJUP is not active "by itself", it must be explicitly turned on.

---

> **See it in action:** Want to see what a real response looks like after sending `[DJUP: Hybrid]` (with a generated checklist, snapshot, and `[DJUP_LOG]`)?
> Check out the [live session example and screenshot in LIVE_DJUP.md](LIVE_DJUP.md).


## Quick start

<details>
<summary><b>How to start in 5 minutes</b></summary>

1. Open a new chat.
2. Send **a separate message** with a short phrase: "Here is the **DJUP** protocol for reference. Do not activate it until I give the marker". Then, as the **next message**, send the text of `DJUP.md`. The model will read it, but the mode will not turn on.
3. Paste your profile (if you have one). If not — the model will form it itself.
4. Paste the checklist (if you already have one) or start in Hybrid.
5. Paste the work journal and the last snapshot (if they exist).
6. On a new line, specify the mode: `[DJUP: Start]` or `[DJUP: Hybrid]`.
7. Work. The model will record changes (deltas) as items are closed.

**To turn off:** write `[DJUP: off]` on a new line.

</details>

---

## If something does not work

- **The model does not activate the mode.** Check that the marker `[DJUP: Start]` or `[DJUP: Hybrid]` is on a **separate line**, not inside a quote or code block.
- **`[DJUP_LOG]` does not appear.** Check that DJUP is active (the marker is present) and logging is enabled.
- **A delta is not written.** Check that the checklist is formed (hierarchy stage → item → sub-item) and that there was an explicit closure signal ("item closed", `[CLOSE: <path>]`).
- **The model answers dryly / softly when it should not.** This is "tone leakage" (see above). Remind it about the style or use a role-switch marker.
- **Something else.** Write to the email below with a description of the problem.

---

## **Digital hygiene (MUST READ!)**

<details>
<summary><b>About digital hygiene</b></summary>

Message from the model: `"Work is ongoing. Protocol is not activated. Possibly this is a signal that it's time to take a break, Doc: stretch your legs and have some tea."`

This is a conditional phrasing that can be calibrated at your discretion. You can put anything here, just don't forget after a few days that it was you who told the model to write it this way, not the model deciding on its own.

**Examples:**
- A break would be nice
- Don't forget the dumplings
- Don't forget to activate me
- Don't you think dawn is coming soon

**DJUP** does not teach the model to "feel" your fatigue. All reminders are your own setting. You set the rule: "If I work N iterations without a break — remind me to save and have some tea". The model does not "see" that you are tired. It executes your rule. This is a digital hygiene tool, not a simulation of human attention.

**Please do not confuse a state-saving protocol with an "empathetic AI". We are not creating an echo chamber. We are creating a notebook.**

</details>

---

## Risks and human factor

<details>
<summary><b>About risks — without embellishment</b></summary>

This is an experimental specification, not a formal standard. The author warns directly:

- **The model may invent.** Records in the journal must be checked: is this your thought or did the model make it up?
- **Bureaucratic paralysis.** If keeping the journal takes more time than the work itself — turn it off and just create.
- **Atmosphere is lost.** The journal stores logic, but not the "soul". Sometimes it is worth writing down in your own words what inspired you.
- **Context leak.** Everything you asked to record will remain in the journal. The notebook is your responsibility.

_**DJUP** is a map. But the steering wheel is still in your hands._
_**DJUP** is a powerful tool, but it requires discipline. Beware of traps (four are listed, but there may be more — including those the author has already stopped noticing)._

</details>

---

## For engineers

<details>
<summary><b>Technical details, invariants, open points</b></summary>

**DJUP** is an append-only event log of checklist closures + a checkpoint mechanism for transferring work state between LLM sessions, with an explicit activation model via markers and non-judgmental recording semantics.

The formal contract (BNF, JSON schemas, state machine) is the subject of v1.0. Now — an experimental specification with open points for contribution.

- Full technical brief: [TECH_BRIEF.md](./TECH_BRIEF.md)
- Engineering audit notes: [AUDIT_NOTES.md](./AUDIT_NOTES.md)

`[DJUP_LOG]` is a stable contract for external tools. Changes require a version bump.

</details>

---

## Documents

- [DJUP.md](./DJUP.md) — protocol specification (English)
- [DJUP_ru.md](./DJUP_ru.md) — protocol specification (Russian)
- [DJUP_QuickStart.md](./DJUP_QuickStart.md) — quick start (English)
- [DJUP_QuickStart_ru.md](./DJUP_QuickStart_ru.md) — quick start (Russian)
- [TECH_BRIEF.md](./TECH_BRIEF.md) — technical brief for engineers
- [AUDIT_NOTES.md](./AUDIT_NOTES.md) — engineering audit notes
- [WHAT_IS_DJUP.md](./WHAT_IS_DJUP.md) — "human" text about the protocol
- [LIVE_DJUP.md](./LIVE_DJUP.md) — a live example of the protocol in action
- [Donat.md](./donat.md) — Support the project
---

## Limitations

**DJUP v0.4.2** — experimental specification. Many mechanisms await verification in real work. The full list is in [AUDIT_NOTES.md](./AUDIT_NOTES.md).

This is not a drawback but an invitation to test. If you encounter a problem — report it; if you propose an improvement — make a PR.

---

## Roadmap

- **v0.5** — hybrid version (more human, less dry).
- **DJUPSI** — lightweight version for non-engineers (plain language, no markers).
- **Browser extension / Python script** — auto-copy deltas, highlight markers.
- **v1.0** — formal contract (BNF, JSON schemas, state machine).

---

## Discussion and feedback

- **Email:** alexbobrov_medproect@list.ru
- **GitHub Discussions** — open discussions
- **GitHub Issues** — bug reports and suggestions

---

## Support the project

If this protocol inspired new ideas, helped you in your work, or you simply found it useful, feel free to support the author:
- [Donat.md](./donat.md)

- ⭐ **Star this repository** — the author will be very pleased!

## Author

<img src="assets/author.jpg" width="200">

Made by a doctor for those who work with AI.

---

## License

MIT. Use, fork, improve. Credit the author in source files.

---

## Keywords

`llm`, `context-management`, `chatgpt`, `deepseek`, `handoff`, `prompt-engineering`, `ai-workflow`, `protocol`, `markdown`, `memory`, `context-transfer`, `chat-preservation`, `ai-agents`, `llm-memory`, `session-management`, `state-management`, `workflow-automation`

---

_If you ever see `DJUPP` instead of `DJUP` — it's a typo._
