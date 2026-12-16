# thoughtcapsules — Claude Code instructions

## Project structure
```
index.html                      ← homepage: sidebar + tiles, then the current year's list (data block)
post.html                       ← single-note viewer (loads .txt via ?p= param)
archive.html                    ← the one archive page: year / month / topic filters (no data of its own)
tc.css, tc.js                   ← shared style and renderer for every page
assets/                         ← pixel tiles and avatar (tree)
yearly-archives.html            ← data only: one link per year (the search reads it); redirects to archive.html
topics.html                     ← data only: list of topic pages; redirects to archive.html#topics
topics/*.html                   ← data only: entries per topic; redirect to archive.html#<topic>
about.txt                       ← kept but no longer linked; post.html?p=about.txt redirects to index.html
YYYY/
  YYYY_full-archive.html        ← data only: all entries for the year; redirects to archive.html#YYYY
  YYYYmm_archive.html × 12     ← data only: per-month entries; redirect to archive.html#YYYY-MM
  YYYYMMDD.txt × 365            ← daily notes
```

## Page layout (since the November 2026 redesign)
- Every HTML file keeps its entry lines, in the same format as before, inside a hidden `<pre id="data" hidden>` … `</pre>` block. `tc.js` reads that block and builds the page. Nothing outside the block may contain a line starting with `↳ <a href="…post.html?p=`, so `update_daily_note.py` and the insertion rule below keep working unchanged.
- The archive, topic, month and year files are data files: opened in a browser they redirect to the matching view of `archive.html`, but they are still where entries get written.
- `index.html`'s data block still holds the month bar with `<mark>` on the current month and the `<span id="MM"></span>` anchors: the renderer reads the current month from the `<mark>`.
- Pages link `tc.css?v=N` / `tc.js?v=N` and the images use `?v=N`: raise N (in every page, and in `tc.css` for the images) when those files change, so browsers don't keep old copies.
- Design (since 2026-12-13): same boxed-cell layout as anthology lab (Inter Tight + JetBrains Mono, background #faf9f6, black rules), with a blue accent #1b558e (since 2026-12-16; before #24407a) on titles, the dithered tiles, the current month and highlights. Strip at the top with "who writes here: Ivana" and the other projects; nav Today / Archive / Topics (no Telegram link). Home: title, search (word, meaning, dates), four tiles, today's note, year + month bar, the chosen month's notes. Published 2026-12-13. The previous design is in `../_backup-thinkingcapsules/2026-12-13-grafica-precedente/` (old tc.css, tc.js and page shells, last commit before the redesign in `versione-online.txt`); `ripristina.sh` there puts the old tc.css/tc.js back and the old fonts in index/post/archive without touching the note lists, then commit and push.

## Daily note file format
```
YYYY_MM_DD | Title
↳ [back to full archive](YYYY/YYYY_full-archive.html)
↳ [back to index](index.html)

Content here.

[N/365]

< [prev](post.html?p=YYYY/YYYYMMDD.txt) | [next](post.html?p=YYYY/YYYYMMDD.txt) >
```
- First line is always `YYYY_MM_DD | Title` — this is what the indexing scripts read
- Nav lines are always the two lines shown above, immediately after the title
- `!!text!!` → highlight, inside the text: the sentence or phrase where the idea sits (Ivana marks them on the printed drafts). One or two per note, never a separate closing line written to be highlighted. A link can be highlighted whole: `!![text](url)!!`.
- `\ text` → blockquote line (each line of a quote gets its own `\ `)
- `[text](post.html?p=YYYY/YYYYMMDD.txt)` → internal link to another note
- `![caption](assets/notes/YYYYMMDD-name.jpg https://source-page)` → picture, on its own line right after the nav lines: floated top-left with the first paragraph wrapping around it (full width on phones). The second URL (optional) makes the picture a link; use it for the license page and put author + license in the caption when the license asks for credit. Encode `(` `)` in URLs as `%28` `%29`. Resize to 640px wide before adding.
  - Notes normally have no picture. Add one only when a place, landscape or image is needed to understand the note, especially when it's something personal of Ivana's: they can take a photo for it.
  - When drafting, if a note looks like one of those cases and Ivana hasn't mentioned a picture, say so in the drafts page and suggest what it could show. Don't add it unasked.
- Links to soul (`thesouldevotional.github.io/soul/post.html?p=...`) and anthology-lab (`anthology-lab.github.io/...`) are repeated automatically at the bottom of the note (`↳ on soul: …`, `↳ on anthology-lab: …`) by `tc.js`: nothing to write in the `.txt`. Bible passages get their reference from the file name, the rest use the link text. Italics on a linked title go outside the link: `*[Title](url)*`.
- Last lines: blank line + `[N/365]` + blank line + `< [prev](...) | [next](...) >`
  - prev/next link to the calendar-adjacent days (files in YYYY/ dirs)
  - If no adjacent file exists, use plain text: `prev` or `next`

## Writing style
Since 2026-12-14 the notes go back to the dry, personal voice of January-June 2026. From September they had turned into a blog: an article recap first, then "he's right, but...", a verse, a closing maxim. Notes from 2026-09-01 on are being rewritten to this style.
- A personal thought, not a review. The note opens with the idea; the source comes in half a sentence, with its link, as support. No recap of the article, no dates, figures or names unless they are the point, no author bios.
- About 90-110 words. More only when something must be explained for the note to be understood (a term, the step of an argument).
- The reader has no access to the source: anything the thought depends on is said plainly, or linked (a term, a person, a book of the Bible on soul).
- The values check (CLAUDE.local.md) stays, but inside the reasoning: say where the source holds and where it stops, in your own words, not with the formula "He's right, but...".
- Bible links on soul: when the note quotes one verse or a few verses of a longer passage, link that verse with its anchor, `post.html?p=bible/<passage>.txt#vN` (N = first verse quoted; check the number in `../soul/bible/<passage>.txt`). Link the bare passage page only when the note refers to the whole passage. Never invent a file name for a single verse (`luke_12-15.txt`): use the existing passage file plus the anchor.
- A verse or a link only when it fits naturally. If it feels stretched, leave it out or use something else (a tc note, an anthology-lab page).
- No closing maxim on its own line. End when the idea is complete.
- Short sentences, fragments fine. Universal "you" for general truths; first person when personal.
- No hedging ("perhaps", "maybe", "one might say"). No em-dashes mid-sentence. No summaries.
- Contrast and paradox are common structural devices.

## Entry link formats (for HTML indexing)
- In `index.html`: `↳ <a href="post.html?p=YYYY/YYYYMMDD.txt">YYYY-MM-DD</a> Title <span class="counter">[N/365]</span>`
- In archive files: `↳ <a href="../post.html?p=YYYY/YYYYMMDD.txt">YYYY-MM-DD</a> Title <span class="counter">[N/365]</span>`
- The link wraps the date, not the title.
- The `<span class="counter">` suffix is required on every entry (index, full-archive, month-archive, topics) — don't insert entries without it.

## Insertion rule (all HTML files)
Insert before the first line starting with `↳ <a href="` that points to a `post.html?p=` entry (i.e. the first daily-entry line, not a "back to..." nav line), in the relevant section.
If no such line exists yet (empty section), insert after the invisible anchor `<span id="MM"></span>`, with one blank line above the new entry.
In `YYYY_full-archive.html` and `index.html`, add a blank line between months.

## Helper scripts
- `update_daily_note.py YYYYMMDD` — reads `YYYY/YYYYMMDD.txt` (must already exist with its title line) and inserts the corresponding entry into `index.html`, `YYYY/YYYY_full-archive.html`, and `YYYY/YYYYmm_archive.html` in one call. It does **not** add the `<span class="counter">` suffix and does **not** touch `topics/*.html` — both still need to be done by hand (see Step 3 below).
- `add_counters.py` — a one-off backfill for old files that predate the counter convention; it scans the *entire* site (all years, all HTML including topics) for entries/files missing a counter and adds one. It is safe to re-run (idempotent) but **do not run it as part of the normal weekly publishing flow** — the counter is added manually/inline while writing each note and entry, not by running this script. Only run it deliberately, and review the diff before committing, since it can touch hundreds of files at once.
- `convert_pages.py` — moves a page's `<pre>` lines into the hidden data block and gives it the new layout (or the redirect, for archive/topic pages). Pages already converted are skipped. Run it after `generate_yearly_monthly_archives.py` creates a new year, since that script still writes pages in the old format. A new topic page must also be converted (or copied from an existing one) and listed in `topics.html`.

---

## PROCESS 1 — Register note(s)

### Start of session
User specifies the date range. Read all candidate entries from `/Users/amministrazioneviandante/Library/Mobile Documents/iCloud~md~obsidian/Documents/Ivana_Notes/capture/==writing-notes.md`.

### Step 1 — Present all drafts at once
For all notes in the range, present complete `.txt` files in final publication format in a single message:
- Edited content (see Writing style)
- Title: short, concrete, a handle for the idea
- Internal links embedded in the content
- Day-of-year counter `[N/365]`
- Nav prev/next links

Internal links: scan existing `.txt` files, embed the best genuine connections directly in the draft. Do not force links. Present all drafts together — no per-note approval steps.

Before drafting, run the values check described in `CLAUDE.local.md` (private, not in the repo).

Show the drafts as one simple HTML page in the scratchpad, opened with `open file.html`, not in the terminal: every `[text](url)` becomes `<a target="_blank">`, and site-relative links (e.g. `YYYY/YYYYMMDD.txt`, `post.html?p=...`) become absolute URLs on `https://thinkingcapsules.github.io/`.

Wait for approval or corrections before writing.

### Step 2 — Write files
After approval, write all `YYYY/YYYYMMDD.txt` files.
Format:
```
YYYY_MM_DD | Title
↳ [back to full archive](YYYY/YYYY_full-archive.html)
↳ [back to index](index.html)

Content.

[N/365]

< [prev](post.html?p=...) | [next](post.html?p=...) >
```

### Step 3 — Update HTML indexes
For each date, run `python3 update_daily_note.py YYYYMMDD` (oldest date first, so newest ends up on top) — it inserts the entry into `index.html`, `YYYY/YYYY_full-archive.html`, and `YYYY/YYYYmm_archive.html` in one call. Then, still per date:
  a. Add the `<span class="counter">[N/365]</span>` suffix by hand to the entry just inserted in all three files (the script doesn't add it)
  b. `topics/*.html` — insert into every relevant theme page, with the counter span included (NEVER skip)

**New month detection (for index.html)**
If adding the first entry of a new month:
  - Move the `<mark>` in the nav to the new month number
  - Add `<a href="#" class="top-link">[↳ top]</a>` to the now-closed month's anchor line
  - The current month never has `[↳ top]`

### Step 4 — Mark sources and push
  a. Mark used entries in `==writing-notes.md` as `- [x]`
  b. `git add` relevant files, commit, `git push`
  Commit message: `update daily notes YYYYMMDD` or `update daily notes YYYYMMDD-YYYYMMDD`
