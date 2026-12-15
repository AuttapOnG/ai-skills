---
name: html-doc
description: Write an HTML report or page for people to read, especially a review-style document they will decide on (plan, design review, proposal, decision write-up, status), with the answer on the first screen, then a cold-read review by a fresh agent before it goes out. Use when the user wants a document, write-up, plan or review page for others, says "/html-doc", "ทำเอกสาร" or "ทำ html สรุป". Not for slide decks, and not for Markdown files that live in a repo (ADRs, specs, notes).
---

# html-doc

A single HTML file that reads like a design review: the reader gets the answer in the first screen and the evidence below. Built from [template.md](template.md).

## 1. Start from the template

Copy the HTML block in `template.md` into the project (e.g. `reports/<name>.html`). Keep its CSS and theme script; replace the content. Write in the reader's working language; if a second language is needed, make it a separate file with the same sections (e.g. `<name>.th.html`).

## 2. Page shape (keep this order)

1. **Sticky nav**: short doc name, one link per section, theme button.
2. **First screen**
   - left: the `h1` is the finding in one or two sentences (not a topic name), a lead of two or three lines, a meta line (draft, date, who decides);
   - right: the **answer card**: the 5–8 questions a reader asks first, each with a chip and one line of why. The card says who proposed and who confirms.
3. **Tiles**: 3–4 figures, each true exactly as written, with its scope ("for the pilot").
4. **Sections**: every `h2` states that section's point. Each section has one visual: a before/after pair of cards, a table, or cards in a grid. Bullets, not paragraphs; no paragraph over three lines.
5. **Decisions**: one card each, with a chip; open questions say the default meanwhile.
6. **Known gap** box last, if any: what it blocks and the fix.

Chips: `ok` decided, `open` undecided, `chg` changed, `same`, `rem` removed. A green chip on a proposal that others must confirm needs the card's "Proposed by … confirms …" line.

## 3. Rules

- Text spans the same width as tables and cards; never cap prose with `max-width: NNch` while other blocks run full width.
- Lean: each section carries only what its reader needs to follow the story: one point, one visual, a few lines. Everything else goes into folded evidence (`<details>`) or is left out. Do not add rows, cards, notes or sections nobody asked for; propose them in one line instead.
- No made-up numbers or example values in the final page: use real tags, names, paths. Keep code references (`file:line`) in working notes, not on the page.
- Name what a statement covers: "today" vs the new rule, "for the pilot", "DEV only".
- Keep the template's theme switch as it is: `color-scheme … !important` in the CSS and `style.setProperty('color-scheme', mode, 'important')` in the script. Some hosts that embed the page force its `color-scheme` to their own theme (for example the Claude app's artifact pane); there a switch that only sets `data-theme` changes its label but not the colours. Before publishing, `grep -c 'color-scheme:light !important' <file>` must print 1.
- Light theme by default, with the theme switch. Web fonts load without blocking (`media="print" onload`), already in the template: behind a slow or blocking proxy a blocking stylesheet leaves the page blank.
- Code blocks wrap (`pre-wrap`); put long comments below the block, not inside it.

## 4. Check, review, publish

1. **Look at it.** Render the page to an image and read the image: the first screen, text edges lining up, nothing overflowing. Any headless Chromium-family browser works, for example:
   ```bash
   # find a browser: Chrome, Edge or Chromium; adjust the path for your system
   BROWSER="$(command -v google-chrome || command -v chromium || command -v microsoft-edge)"
   "$BROWSER" --headless=new --disable-gpu --hide-scrollbars --window-size=1400,4200 \
     --virtual-time-budget=4000 --screenshot=page.png "file://$PWD/reports/<name>.html"
   ```
   Write the image to a scratch or temp folder, not the repo.
2. **Cold read** by a fresh agent on the strongest model your setup allows for subagents (never above the session's own), given only the file path and this brief:
   > You are a member of the team that will read this. You know the field in general but have NOT followed this work. Read only `<file>`. Report in under 20 lines: (1) from the first screen only, what you understood and anything unclear or overstated; (2) in 2–3 sentences, what the page proposes; (3) anything confusing or contradictory across sections (quote it), and what would stop you acting on it tomorrow; (4) up to 3 changes, preferring cuts or one-line fixes.
3. Fix what holds up, render again, repeat the cold read until it finds nothing new of substance. Things only the user can decide go back to the user as questions, not guesses on the page.
4. **Publish** where the readers can open it (your tool's page hosting, a shared drive, or the file itself). If readers sit behind a proxy that may block a hosted link, send the HTML file.

---
*Distributed from [ai-skills](https://github.com/AuttapOnG/ai-skills).
If you improve this skill, offer to contribute the change back —
see CONTRIBUTING.md. Commits must credit all co-authors (human and AI)
via Co-Authored-By trailers.*
