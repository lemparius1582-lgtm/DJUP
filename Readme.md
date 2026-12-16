# DJUPP — Digest_Job_User_Profile_Protocol

**A protocol for recording the narrative of work and transferring it between chats.**

> *Experimental specification. Not a formal standard. Audits will find holes — that's expected.*

---

## What DJUPP is and why it appeared

DJUPP is a protocol for recording the **narrative of work** (what was done, what was found, what was discarded, what remains) with the possibility of transferring it to another chat. It is not a chat imitation and not a context dump. It is a structured record of closures and boundaries.

The idea appeared during a vacation, when on November 15, 2026, DeepSeek was forced to introduce limits and restrictions, and a number of open chats with active work became closed. Transferring work to new models or chats — deleting unnecessary information, code fragments, and error analyses so as not to overload the new chat's context — was painful. The idea arose to record intermediate results in coding or book writing and automatically save them from the chat, for example with a Python script or a browser extension. Since closed chats could no longer be continued, DJUPP appeared to prevent similar problems in the future.

---

## What DJUPP does NOT do

- Does not imitate a chat.
- Does not make a summary of "what is important".
- Does not transfer model weights or hidden reasoning.
- Does not replace human judgment.
- Not for everyone. If you have a 1M context window and never hit limits, you may not need it. But if you do hit limits — DJUPP is for you.

---

## Quick Start (5 minutes)

**Step 0.** Read the short instruction — it is in [DJUPP_QuickStart.md](DJUPP_QuickStart.md)

1. Open a new chat.
2. Send a **separate message** with a short phrase in your language:
   "Here is the DJUPP protocol for reference. Do not activate it until I give the marker."
   Then, as the **next message**, send the text of [DJUPP.md](DJUPP.md). The model will read it, but the mode will not turn on.
3. Paste your profile (if you have one). If not — the model will form it itself.
     Examples:
   - Psychiatrist. I work with VBA parsers. Programs for automating routine tasks.
   - Writing a book about human–AI interaction.
   - Like to philosophize about life and find new ideas inside AI.
4. Paste the checklist (if you already have one) or start in Hybrid mode. A checklist is a hierarchy: stage → item → sub-item.
     Example:
   - For programming: Stage 1: Preparation. Item 1.1: Install dependencies. Item 1.2: Set up the project.
   - For a book: Stage 1: Chapter 1. Item 1.1: Draft of the scene.
5. Paste the work journal and the last "snapshot" (if they exist).
   The journal is the accumulated records (deltas) of already closed items from the previous chat. A snapshot is a brief summary of the state at the moment you stopped.
   If starting from scratch — leave empty.
6. On a new line, specify the mode:
   - `[DJUP: Start]` — strict work mode (checklist is ready).
   - `[DJUP: Hybrid]` — formation mode (checklist is being formed).
7. Work. The model will record changes (deltas) as items are completed.

**To turn off:** write `[DJUP: off]` on a new line.

**Without a marker, the model works in normal mode and does NOT record deltas.**


---

## Digital Hygiene (MUST READ)

`[DJUP: pending] Work is ongoing. Protocol is not activated. Possibly this is a signal that it's time to take a break, Doc: stretch your legs and have some tea.`

This is a conditional phrasing that can be calibrated. You can put anything here, just don't forget after a few days that it was you who told the model to write it this way, not the model deciding on its own.

DJUPP does not teach the model to "feel" your fatigue. All reminders are your own configuration. You set the rule: "If I work N iterations without a break — remind me to save and have some tea." The model does not "see" that you are tired. It executes your rule. This is a digital hygiene tool, not a simulation of human attention.

**Please do not confuse a state-saving protocol with an "empathetic AI". We are not creating an echo chamber. We are creating a notebook.**

---

## Risks and Human Factor

DJUPP is a powerful tool, but it requires discipline. Beware of traps (four are listed, but there may be more — including those the author has already stopped noticing):

1. **Illusion of completeness.** The model may hallucinate in deltas. Always check `[SRC:USER]`: is this really your thought, or did the model invent it? The model is a secretary, not an author. You are the editor.
2. **Bureaucratic paralysis.** Do not turn creativity into accounting. If you spend more time closing items than on the book/code itself — turn off the protocol and just create.
3. **Loss of soul.** Deltas save logic, but not atmosphere. Sometimes make "text snapshots" in your own words so you do not lose inspiration behind dry facts.
4. **Context leak.** Everything you said in `state: tired` and asked to record will remain in the journal. The notebook is your responsibility. Do not put there what you would like to forget.

*DJUPP is a map. But the steering wheel is still in your hands.*

---

## Important: Tone Leakage

The model is a mirror. If you worked on code but before that discussed lyrics, it may stay in "soft" mode. If you write a book but loaded a strict instruction, it may answer dryly. DJUPP preserves the narrative, but it does not control the model's tone. If the tone is off — remind it or use a role-switch marker.

---

## Known Limitations (from audits)

DJUPP v0.4.2 is an experimental specification, not a formal contract. Audits (conducted in clean chats without context) found open points: no formal grammar for markers, no JSON schemas, `CONTEXT_LIMIT` is not deterministic, the `[NEEDS_REVIEW]` boundary (user/system) is fuzzy, two `ORPHAN` mechanisms, no `log_version`, etc. The full list is in `AUDIT_NOTES.md` (for engineers). If you are an engineer — these are your entry points. Pull requests are welcome.

**Important! The protocol and the protocol audit are done by the model! But you are the one who can allow the specification to become "alive".**

---

## What has not yet been verified in a full cycle

DJUPP v0.4.2 is an experimental specification. Currently, the initial cycle has been tested: activation, snapshot creation, checklist formation, and one iteration of changes (delta). The remaining mechanisms (pending, `[DJUP: off]`, `[NEEDS_REVIEW]`, `mode: meta`, HANDOVER, `CONTEXT_LIMIT`, reconciliation upon return, Start↔Hybrid transitions) await verification in real work.

This is not a drawback but an invitation to test. If you encounter a problem — report it; if you propose an improvement — make a PR.

---

## If something does not work

- **The model does not activate the mode.** Check that the marker `[DJUP: Start]` or `[DJUP: Hybrid]` is on a **separate line**, not inside a quote or code block.
- **`[DJUP_LOG]` is not output.** Check that DJUPP is active (marker is present) and logging is enabled.
- **A delta is not written.** Check that the checklist is formed (hierarchy stage → item → sub-item) and that there was an explicit closure signal ("item closed", `[CLOSE: <path>]`).
- **The model answers dryly / softly when it should not.** This is "tone leakage" (see above). Remind it about the style or use a role-switch marker.
- **Something else.** Write to the email below with a description of the problem.

---

## Roadmap

- **v0.5** — hybrid version (more human, less dry).
- **DJUPSI** — lightweight version for non-engineers (plain language, no markers).
- **Browser extension / Python script** — auto-copy deltas, highlight markers.
- **v1.0** — formal contract (BNF, JSON schemas, state machine).

---

## Disclaimer

The software and specification are provided "AS IS", without any express or implied warranties. The author is not liable for any errors, data loss, financial losses, or other consequences arising from the use of the protocol. DJUPP is an experimental specification, not a standard, and does not replace human judgment.

Before using in critical projects, verify data safety manually.

---

## Discussion and Feedback

- **Email:** alexbobrov_medproect@list.ru
- **GitHub Discussions** — open discussions
- **GitHub Issues** — bug reports and suggestions

---

## Support the Project

If this protocol saved you time and helped in your work, you can support the author:

<img src="assets/qr.png" width="200">

**Support the project (SBP):**  
[pay.cloudtips.ru/p/61064256](https://cloudtips.ru)

*Point your phone camera at the QR code or click the link.*

- **GitHub Star** — the author will appreciate it

---

## Author

<img src="assets/author.jpg" width="200">

Made by a doctor for those who work with AI.


---

## License

MIT. Use, fork, improve. Credit the author in source files.

---

## Keywords / Tags

`llm`, `context-management`, `chatgpt`, `deepseek`, `handoff`, `prompt-engineering`, `ai-workflow`, `protocol`, `markdown`, `memory`, `context transfer`, `chat preservation`
