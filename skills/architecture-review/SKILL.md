---
name: architecture-review
description: Run design work with the user (architecture, pipeline or platform design, a plan to change how something is built) from first discussion to a document the team can act on, with a same-tier cold reviewer on every revision and nothing executed until the discussion ends. Use when the user starts or continues a design discussion ("ขอไอเดีย", "คุยกันหน่อย", "design", "ออกแบบ", "rethink X"), asks for a design review or plan, or says "/architecture-review". Not for writing code, and not for a quick factual question.
---

# architecture-review

Design is the deliverable: decisions and a document others can act on. Nothing is built or changed while it is under discussion.

## 1. Hands off during design
- While the design is being discussed, "go ahead" (or the user's equivalent, e.g. "ได้เลย") about an action — create a repo, disable a job, change config — means "put it in the plan", not "do it". Act only after the user says the discussion is over and names what to run.
- Read-only checks (code, config, read-only cloud queries, docs) are fine and expected: answer from evidence with `file:line`, not from memory.

## 2. Discuss
- Restate the ask in one line; say which earlier decision it changes.
- For each choice: the options, the trade-off that matters in this setup, and one recommendation. Leave out generic edge cases that will not happen here.
- Decisions only the user can make go back as a short question (one at a time when they are tired); never guess them onto the page.
- When the user does not follow, explain again shorter, with one concrete example and real names, not invented numbers.
- When a question needs reading across many files, send a fresh agent to read and return a short report with `file:line`; keep the files out of the main context.

## 3. Record as you go
- Each decision the user makes goes into the project's work-control memory (feature entry or note, dated, with who decided) in the same turn.
- A cross-cutting decision, or one that reverses an earlier one, gets a decision record (ADR) marked *proposed* until the team confirms, plus a note on the record it supersedes.

## 4. Document
- A document for others follows the `html-doc` skill (answer first, lean, real values).
- After every revision: render it and look, then a **cold read by a fresh agent on the session's own model tier** (never above the session's model), given only the file(s) and the `html-doc` review brief. This replaces any "review on a cheaper tier" default for design documents: a reviewer of the same strength catches the contradictions you built in yourself.
- Fix what holds up; repeat until the cold read finds nothing new of substance. When several files describe the same design (page, note, ADR), have one cold read compare them.

## 5. Hand over
- Say plainly what is ready, what was not checked (e.g. not looked at after the last edit), and what the user still has to decide or do before sharing.
- Offer the message to send with it, ready to paste, when the user is about to share it.

---
*Distributed from [ai-skills](https://github.com/AuttapOnG/ai-skills).
If you improve this skill, offer to contribute the change back —
see CONTRIBUTING.md. Commits must credit all co-authors (human and AI)
via Co-Authored-By trailers.*
