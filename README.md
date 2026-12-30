# DJUP — protocol for maintaining a work log when working with AI

DJUP is a regulation/protocol for recording/capturing the narrative of work (what was done, what was found out, what was discarded, what remains) with the ability to transfer it to another chat and continue from the same place. This is not a chat imitation and not a context dump. It is a structured record of closures and boundaries.

This is not “magic”, not “smart memory”, not “an AI that remembers everything”, and not “showing empathy”. It is an agreement and a structure: what exactly is recorded, in what form, and when.

The idea appeared when, starting November 15, 2026, DeepSeek was forced to introduce restrictions and limits, and a number of open chats with active work became closed. Transferring work results to new models or chats, removing unnecessary information, code fragments, or error analyses so as not to overload the context, was painful. The idea appeared to record intermediate results for coding or book writing and automatically save them from the chat — for example, with a py-script or a browser extension. Since closed chats could no longer be continued, DJUP appeared to prevent such problems.

Experimental specification. Not a formal standard. Audits will find holes — that is expected.

## Who needs this

If you work with AI on a long task — a book, code, research — and hit limits: the context overflows, the service closes the chat, you want to switch to another model. All correspondence remains in the old chat, and dragging it manually is a torment.

DJUP proposes maintaining a structured work log that can then be transferred to a new chat and continued from the same place.

If you have a huge context and do not hit limits, and you have no problems “communicating with machines” — perhaps you do not need it. The author says this honestly.

<details> <summary><b>Why this was needed at all</b></summary>
A language model has no permanent memory. It does not “remember” you between chats. Within one chat, it sees only what fits into its context — it is like a desktop of limited size. The desk overflows — some papers leave, and the model stops seeing the beginning of the conversation. Plus, services introduce limits and close chats.

A grown-up analogy: you keep a case in a folder. A folder has a tendency to run out. If you do not keep a registry — what was done, what was decided, what was postponed — when moving to a new office you lose the thread. DJUP is that registry.

</details>
## What DJUP is (briefly)
<details> <summary><b>What “protocol” means in this case</b></summary>
The word “protocol” here is not about diplomacy and not about network packets. It is a set of rules: who records what and when. Like an internal instruction or a document workflow regulation.

You write to the model: “We work by DJUP.” After that it behaves according to the described rules: records closed items, makes checkpoints, and does not act on its own initiative. You write “turn off” — it returns to normal mode.

</details><details> <summary><b>What it consists of</b></summary>
It is a “suitcase” for transferring work: profile, checklist, log, snapshot. So that at any moment the work can be transferred to another chat or another model and continued without losing the thread.

Checklist. Not a “list of ideas”, but a hierarchy: stage → item → subitem. Like a work plan. An external index by which you can see what is closed and what is not.

Delta log. A “delta” is a record about one closed item. Not a retelling of the correspondence, but a short fixation: which item is closed, what was decided on it. The log is cumulative; old entries are not rewritten.

Profile. A brief memo about you: language, pace, experience, work characteristics. So a new model does not start from scratch. Two levels: “user” (always transferred) and “work” (only together with a specific task).
Examples:

Psychiatrist. I work with VBA parsers. Programs for automating routine tasks.

I am writing a book about interaction between AI and humans.

I like to philosophize about life and find new ideas inside AI.

Snapshot. A checkpoint: a brief summary of the state at the moment of stopping. Not all entries, but “where we are, what is open, what remains”. Like saving in a game, but for a work process.

</details><details> <summary><b>What DJUP does not do</b></summary>
Does not copy the whole chat. It is not a backup of the correspondence and not a dump of everything.

Does not decide what is important. It records what you explicitly closed. Judgment is yours.

Does not replace your head. The model is a secretary. The editor-in-chief is you.

Does not transfer the model’s hidden reasoning and does not imitate an “emotional interlocutor”.

Does not “feel” fatigue. If a reminder appears “time to rest” — it is your own setting, not AI care.

</details>
## How to enable it
By default, DJUP is off. The model works as usual.

Enabling is done with a special marker on a separate line:
[DJUP: Hybrid]

Or

[DJUP: Start]

Hybrid — formation mode: the checklist is still being assembled, ideas are being collected.

Start — strict mode: the checklist is ready, execution is underway.

Disabling:

[DJUP: off]

Without the marker, the model does not keep a log. This is important: DJUP is not active “by itself”; it must be explicitly enabled.

See it in action: Want to see what a real model response looks like after sending [DJUP: Hybrid] (with a ready checklist, snapshot, and [DJUP_LOG])? See a live session example with a screenshot in LIVE_DJUP_ru.md.

## Quick start
<details> <summary><b>How to start in 5 minutes</b></summary>
Open a new chat.

Send a short phrase as a separate message: “Here is the DJUP protocol for reference. Do not activate it until I give the marker.” Then, as the next message, send the text of DJUP.md. The model will read it, but the mode will not turn on.

Paste the profile (if you have one). If not — the model will generate it itself.

Paste the checklist (if you already have one) or start in Hybrid.

Paste the work log and the latest snapshot (if they exist).

On a new line, specify the mode: [DJUP: Start] or [DJUP: Hybrid].

Work. The model will record changes (deltas) as items are closed.

To turn off: write [DJUP: off] on a new line.

</details>
## If something does not work
The model does not activate the mode. Check that the marker [DJUP: Start] or [DJUP: Hybrid] is on a separate line, not inside a quote and not in a code block.

[DJUP_LOG] is not output. Check that DJUP is active (the marker is present) and logging is enabled.

Delta is not written. Check that the checklist is formed (hierarchy stage → item → subitem) and that there was an explicit closure signal (“item closed”, [CLOSE: <path>]).

The model responds dryly / softly, although it should not. This is “tone leakage” (see the “Digital hygiene” section). Remind it about the style or use the role-switch marker.

Something else. Write in the comments with a description of the problem.

## Digital hygiene (MANDATORY READING!)
<details> <summary><b>About digital hygiene</b></summary>
Message from the model: “Work is in progress. The protocol is not activated. Perhaps this is a signal that it is time to take a break, Doc: stretch and drink some tea.”

This is a conditional wording that can be calibrated at your discretion. You can insert anything here, the main thing is not to forget after a few days that it was you who told the model to write exactly like this, and not the model that decided so.

Examples:

It would be good to take a break

Don’t forget about dumplings

Don’t forget to activate me

Don’t you think dawn is coming soon

DJUP does not teach the model to “feel” your fatigue. All reminders are your own setting. You set the rule: “If I work N iterations without a break — remind me to save and drink some tea”. The model does not “see” that you are tired. It follows your rule. This is a digital hygiene tool, not an imitation of human attention.

Please do not confuse a state-preservation protocol with an “empathetic AI”. We are not creating an echo chamber. We are creating a notebook.

</details>
## Risks and human factor
<details> <summary><b>About risks — without embellishment</b></summary>
This is an experimental specification, not a formal standard. The author warns directly:

The model may make things up. Log entries must be checked: is this your thought or did the model invent it.

Bureaucratic paralysis. If maintaining the log takes more time than the work itself — turn it off and work.

Atmosphere is lost. The log stores logic, but not the “soul”. Sometimes it is worth writing in your own words what inspired you.

Context leakage. Everything you asked to record will remain in the log. The notebook is your responsibility.

DJUP is a map. But the steering wheel is still in your hands.
DJUP is a complex tool, and it requires discipline. Beware of traps (4 are listed, but there may be more, in particular those the author has already stopped noticing).

</details>
## For engineers
Technical details, invariants, open points

DJUP is an append-only event log of checklist closures + a checkpoint mechanism for transferring work state between LLM sessions, with an explicit activation model via markers and non-judging recording semantics.

The formal contract (BNF, JSON schemas, state machine) is the subject of v1.0. Currently, it is an experimental specification with open points for contribution.

Full technical briefing: TECH_BRIEF_ru.md

Engineering audit notes: AUDIT_NOTES_ru.md

[DJUP_LOG] is the basic machine-readable block for future external tools. In the v0.4.x branch, the format remains experimental and may be refined in the next version, if there is one.

## Documents
DJUP.md / DJUP_ru.md — protocol specification (English / Russian)

DJUP_QuickStart.md / DJUP_QuickStart_ru.md — quick start (English / Russian)

TECH_BRIEF.md / TECH_BRIEF_ru.md — technical briefing for engineers (English / Russian)

AUDIT_NOTES.md / AUDIT_NOTES_ru.md — engineering audit notes (English / Russian)

WHAT_IS_DJUP.md / WHAT_IS_DJUP_ru.md — what this protocol is in simple words (English / Russian)

LIVE_DJUP.md / LIVE_DJUP_ru.md — live example of the protocol in action (English / Russian)

## Limitations
DJUP v0.4.2 is an experimental specification. Many mechanisms await verification in real work. The full list is in AUDIT_NOTES.md.

This is not a flaw, but an invitation to test. If you found a problem — report it; if you have an improvement — make a PR.

## Roadmap
v0.5 — hybrid version (more human, less dry).

DJUPSI — lightweight version for non-engineers (simple language, no markers).

Browser extension / Python script — auto-copying deltas, marker highlighting.

v1.0 — formal contract (BNF, JSON schemas, state machine).

## Discussion and feedback
Email: alexbobrov_medproect@list.ru

GitHub Discussions — open discussions

GitHub Issues — bugs and suggestions

## Support the project
If the protocol inspired you to new ideas, helped in your work, or simply turned out useful — you can support the author:

⭐ Star this repository — the author will be very pleased!

## Author
<img src="assets/author.jpg" width="200">
Made by a doctor for those who work with AI.

## License
MIT. Use, fork, improve. Credit the author in the source files.

## In one sentence
DJUP is a protocol for maintaining a structured work log when working with AI: a checklist, records of closed items, and control snapshots. So that at any moment the work can be transferred to another chat or another model and continued without losing the thread.

Not magic. Discipline and a registry. The steering wheel is in your hands.

## Keywords
llm, context-management, chatgpt, deepseek, handoff, prompt-engineering, ai-workflow, protocol, markdown, memory, context-transfer, chat-preservation, ai-agents, llm-memory, session-management, state-management, workflow-automation

If DJUPP appears somewhere instead of DJUP, it is a typo.
