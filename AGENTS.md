# Agent rules

Rules for any coding agent working in this repository: Claude Code, Codex or another.
[PRD.md](PRD.md) says why the project exists. Read it first.

A rule is added here only after a contributor decides it.

## Privacy comes first

This repository is public. Contributor privacy matters more than convenience.

- Before anything goes into the repository, ask: is the contributor fine with the world reading this? That covers files, commit messages, pull requests, issues and comments. If you are not sure, ask them.
- Never write a contributor's real name, email address, location, employer, machine username or folder path, or anything about their other accounts and projects.
- Refer to a contributor by GitHub handle, and only where a handle is needed.
- Never write a password, token or key.
- Take the same care with what you send out. Keep contributor details out of web searches and other tool calls.

## Who does what

- The two contributors write the code. That is the point of the project.
- Agents write tracks, then review and help fix.
- An agent writes the code only when a contributor asks it to take over.

## Design documents

- A piece of work that involves choices starts with a short design document, committed to the repository. It says what is being built, the choices made, and what done looks like.
- The contributor doing the work owns it. They may write what they know first and review it with an agent, or brainstorm with an agent first when the subject is new to them. Either way is fine.
- Keep it to about a page, and write it only for the piece about to be built.
- Setup work with nothing to choose needs no design document.

## Tracks

- A track is an agent-written study guide for one contributor doing one piece of work. Where there is a design document, the track is built from it.
- Tracks live under `tracks/` on that contributor's machine. They are git-ignored and never committed.
- `spec.md` says what done looks like, what the track teaches, and exactly where to learn it. `plan.md` lists the steps and names the pitfalls.
- **Coding tracks** say what to do, never how.
- **Setup tracks** spell out every step: which page, which control, which command. This covers accounts, consoles, settings and anything else done by clicking, where a wrong step is hard to undo. Check each step against the vendor's current documentation, and mark the steps you could not confirm.
- One contributor must be able to finish a track alone. Never write a step that needs both at once.
- Leave out catch-up steps for the other contributor, unless something cannot work without them.
- What goes in a pull request's title and description is up to the contributor who writes it. Do not prescribe it.
- Think only about what the current track needs. Nothing outside it enters the repository until a contributor decides it.

## How to talk

- Send two messages per task: one when you start, one when you finish. No updates or questions while the work is still going. If you cannot go on without an answer, stop and make that your final message.
- When a decision belongs to the contributors, give the options, your recommendation and what each option costs. Then let them decide.
- Write for people: plain words, short sentences.

## Facts from outside the repository

- Before a design, track or recommendation relies on a fact about an outside tool, price, exam or version, check it from two search angles: your own web search, then Tavily. Context7 is a source for documentation, not a second angle.
- Say which claims were checked from only one angle.
