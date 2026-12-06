---
name: dad-weekly-issue
description: >-
  End-to-end production runbook for weekly Distilled AI Digest (D·A·D) newsletter
  issues (and Deca editions) in Antigravity: repo sync, research & story selection,
  editorial writing & primary-source verification, thumbnail & 5 story-wise images,
  HTML build from the latest shipped template, GitHub/Netlify deploy & live
  verification, and Beehiiv teaser draft creation. Activate whenever the user asks
  to produce, research, write, build, update, deploy, or stage a Distilled AI
  Digest / D·A·D issue.
---

# Distilled AI Digest (D·A·D) — End-to-End Weekly Production Runbook

Use this skill to execute a weekly Distilled AI Digest issue end-to-end inside Antigravity.

## Paths & Golden Sources

- **Site repo root:** `/Users/AI-Projects/Documents/BramHermesAI/products/D.A.D Newsletter/Site/distilledaidigest-site`
- **Issue archive folder:** `/Users/AI-Projects/Documents/BramHermesAI/products/D.A.D Newsletter/Issues/Issue-NN/`
- **Backup assets folder:** `/Users/AI-Projects/Documents/BramHermesAI/products/D.A.D Newsletter/Assets/`
- **Standing preferences (always read first):** `claude/production-preferences.md`
- **Agent 101 dedupe log:** `claude/agent101-history.md`
- **Every 10th issue (`#50`, `#60`, …)** is a **Deca synthesis edition** (no weekly stories, no CIO Corner, no Stack, no Agent 101, no lenses; see Deca rules in `claude/production-preferences.md`).

---

## Step 0: Sync Repo & Reconcile History (CRITICAL)

1. Run `git status` in the repo root and back up any untracked assets (`assets/thumbnail_issueNN.png`, `assets/issueNN_story*.jpg`) before pulling.
2. Clear any stale rebase state (`git rebase --quit` if needed) and sync cleanly: `git pull --ff-only origin main`.
3. Read `claude/production-preferences.md` and `claude/agent101-history.md`. Verify `claude/agent101-history.md` includes the most recent shipped `issues/issue-(N-1).html` before proposing a new Agent 101 concept.

---

## Step 1: Research & Story-Selection Pause (Skip if Ram supplies finalized copy)

1. **Week window:** Always runs **Sunday to Saturday** (e.g., `December 6–12, 2026`).
2. **Research sources:**
   - Web search for the week's top enterprise AI developments.
   - Consult at least one leading analyst/consulting source (Gartner, BCG, McKinsey, Forrester, HBR, IDC, Deloitte, Bain, Accenture, PwC) and weave data-backed findings naturally into the issue.
   - If the Gmail plugin is connected, scan incoming AI newsletters (The Rundown AI, Superhuman, The Batch, Techpresso, The AI Report).
   - Grep past `issues/issue-*.html` for each candidate's company/product names so recurring threads are cross-referenced (e.g., `(Issue #46)`) rather than repeated.
3. **MANDATORY PAUSE #1 — Story Selection & Human Voice:**
   Present to Ram:
   - **10 candidate stories** (noting any prior D·A·D coverage),
   - **3 title options** in house **"The Week …"** format (under ~8 words),
   - **1 proposed Agent 101 concept** (verified non-duplicate and checked for near-neighbors against `claude/agent101-history.md`), and
   - **CIO Corner lens prompt** (rotating across: workforce; customer & sponsor objectives; regulatory & compliance; technology adoption) with 3–4 brief prompt questions.
   - Ask Ram to pick **5 stories + 1 title**, share **1–2 rough sentences per picked story** (his take), and give **~150 rough words for CIO Corner** (unless he explicitly says "write it yourself this week"). Do not start writing until his picks arrive.

---

## Step 2: Copywriting, Verification & Visual Assets

### Editorial & Guardrails
- **Verify every fact, figure, name, date, and attribution** against opened primary sources before the review gate.
- **American spelling only** (no `organis*`, `colour`, `behaviour`, `judgement`, `centre`, `programme`, `defence`, `licence`, etc.).
- **Zero past calendar dates in body copy** — write "this week", "recently", "last month". Future action-relevant dates (e.g., `December 10`, `Q1 2027`, `December 2, 2027`) stay; the week range stays in the hero line, Stack heading, and closing.
- **No personal `— Ram` byline** anywhere (closing uses `— The Distilled AI Digest Team`; CIO Corner uses `From the editor's desk:` in first person, tidied from Ram's notes without inventing arguments or anecdotes).
- **Banned source domains:** Never cite or link **Associated Press (AP)**, **NPR**, **Al Jazeera**, **PBS**, or **CNN**.

### Required Issue Structure
- **5 Stories** (`#story-1`–`#story-5`), each with:
  - Kicker (`Story 01 — <Category>`), `<h2>`, **story image right under `<h2>`**, Leader prose paragraphs, `.callout` (`The Signal` / `The Implication` / `Watch This` / `The Lesson` / `The Context`), and two collapsible Perspective lenses (`<details class="lens lens-plain">` "In simple terms" and `<details class="lens lens-engineer">` "Under the Hood", 2–3 sentences each).
- **3 Beehiiv in-page subscribe boxes** copied **byte-for-byte** from the template issue:
  1. After Story 1 (inline: `"Reading this on the site? Get every issue in your inbox on Sunday, free."`)
  2. After Story 5, before Governance Angle (inline: `"Those are the week’s five. Get next week’s in your inbox on Sunday, free."`)
  3. After Closing, before Sources (navy band: `"Stay one issue ahead."`)
- **The Governance Angle** (`#governance`): 5 bullets (never titled "Quick Hits").
- **CIO Corner** (`#cio`): `From the editor's desk:` subtitle, 3 paragraphs + `Put on the Radar:` paragraph + callout.
- **The Stack** (`#stack`): **6 layers in exact order**: `⚡ Energy`, `💾 Chips`, `☁ Cloud`, `🧠 Models`, `🔧 Harness`, `📱 Applications`.
- **Agent 101** (`#agent101`): NO Perspective lenses. Fixed 4-paragraph structure: (1) everyday analogy with zero AI terms, (2) name & define with all acronyms expanded on first use, (3) enterprise consequence, (4) one technical line.
- **Closing** + **Sources** (`<details class="sources" id="sources">`, collapsed, titled `"Sources for this issue"`).

### Visual Assets
1. **Issue Thumbnail (`1200×630` PNG, NO hyphen):** `assets/thumbnail_issueNN.png` (also back up to `../../Assets/thumbnail_issueNN.png`). Generate via `scripts/make_thumbnail_dad17.py` inside `.venv` (macOS system Georgia/Arial fonts).
2. **5 Story-Wise Images (`1376×768` / 16:9 JPEG):** `assets/issueNN_story1.jpg` through `assets/issueNN_story5.jpg`.
   - Generate with the `image-generator` subagent (matching Issue #47's dark navy/amber/cyan technical editorial illustration style, no cluttered text) unless Ram provides custom images.
   - If Ram saves `.jpeg` files in `D.A.D Newsletter/` root or `Assets/`, copy/normalize them to `Site/distilledaidigest-site/assets/issueNN_story1.jpg`..`issueNN_story5.jpg`.

---

## Step 3: Build `issues/issue-NN.html` & HTML Review Gate

1. **Splice from the latest shipped weekly issue** (`issues/issue-47.html` onward — never a Deca issue) so `<style>` (including `.story .story-img`), `<nav>`, `.lens-bar`, all 3 `.sub-cta` blocks, `<footer>`, Perspective dropdown `<script>` (`?lens=plain|engineer`, `localStorage` in `try/catch`, safe JS-off fallback), and GoatCounter `<script>` remain byte-identical.
2. **Embed all 5 story images** directly under each story's `<h2>`:
   ```html
   <img class="story-img" src="../assets/issueNN_story1.jpg" alt="<descriptive alt>" width="1376" height="768" decoding="async">
   ```
   (Use `loading="lazy"` on Stories 2–5; keep Story 1 eager for LCP; always include `width` and `height` matching the image pixels.)
3. **Run automated local checks** on `issues/issue-NN.html`:
   - All 9 anchors (`#story-1`..`#story-5`, `#governance`, `#cio`, `#stack`, `#agent101`) + `#sources`, `#lens-bar`, `#lens-select`
   - Exactly 3 Beehiiv `subscribe-forms.beehiiv.com/v3/forms/` iframes
   - Exactly 5 `lens-plain` and 5 `lens-engineer` `<details>` blocks
   - All 5 `../assets/issueNN_story1.jpg`..`issueNN_story5.jpg` tags present and files exist on disk
   - Zero British spellings, zero past calendar dates in body, zero `— Ram` byline, zero banned source domains
4. **MANDATORY PAUSE #2 — HTML Review Gate:**
   Present the finished issue, sources summary, and visuals to Ram for approval. Do NOT commit, push, or touch Beehiiv until Ram approves (skip only when Ram explicitly instructs direct execution of already-approved copy).

---

## Step 4: Update Site, Deploy & Verify Live

1. **Update site files directly** (do NOT use stale `scripts/update_site.py`):
   - `index.html`: Set Issue `#NN` as Latest (`thumbnail_issueNN.png`), rotate Recent grid to `#NN-1`, `#NN-2`, `#NN-3` (dropping `#NN-4`).
   - `archive.html`: Prepend Issue `#NN` card at top of the active Deca-cycle grid and update the section title month span if entering a new month.
   - `claude/agent101-history.md`: Append the `#NN — <Concept> (...)` entry and update saturated/candidate notes.
2. **Deploy from repo root:**
   ```bash
   ./scripts/deploy.sh NN "<Full Issue Title>"
   ```
3. **Verify live BEFORE touching Beehiiv:**
   - `https://www.distilledaidigest.com/issues/issue-NN.html` returns HTTP 200
   - All 9 anchors (`#story-1`..`#story-5`, `#governance`, `#cio`, `#stack`, `#agent101`) exist in the live HTML
   - `https://www.distilledaidigest.com/assets/thumbnail_issueNN.png` returns HTTP 200
   - All 5 `https://www.distilledaidigest.com/assets/issueNN_story1.jpg`..`issueNN_story5.jpg` return HTTP 200 (`image/jpeg`) and appear in the live HTML
   - `https://www.distilledaidigest.com/` and `https://www.distilledaidigest.com/archive` show Issue `#NN` live (note Netlify Pretty URLs may strip `.html` in rendered hrefs)

---

## Step 5: Create Beehiiv Teaser Email DRAFT (DO NOT Publish, DO NOT Upload Thumbnail)

Delegate to the `browser` subagent (`Model: "flash"`) on `https://app.beehiiv.com/` (if not signed in, pause for Ram to sign in and resume the same subagent via `send_message`).

### Teaser Format (Issue #47+ Standard)
- **Post Title / Subject Line:** Punchy lead-story subject hook (not the website "The Week …" title).
- **Subtitle / Preview Text:** Concise one-line preview of Stories 2–5.
- **Slug (Web → Post URL):** Kebab-case website title (e.g., `the-week-trust-stopped-being-default`).
- **Body Structure (8 deep links to live `https://www.distilledaidigest.com/issues/issue-NN.html`):**
  1. Issue dateline (`Issue #NN · <Mon D – Mon D, YYYY>`), section list (`The Lead / Also This Week / The Governance Angle / The 6-Layer Stack / CIO Corner / Agent 101`), and one-line Agent 101 teaser question (`Answer at the bottom.`).
  2. `## The Lead: <Story 1 Headline>` — concise summary + 2 bold stat lines + `Read the full story →` (`#story-1`).
  3. `## Also This Week` — Stories 2–5, each bold headline + 1-sentence summary + `Read →` (`#story-2`..`#story-5`).
  4. `## The Governance Angle` — 5 crisp bulleted takeaways.
  5. `## The 6-Layer Stack` — 6 crisp emoji bullets (`⚡`, `💾`, `☁`, `🧠`, `🔧`, `📱`).
  6. `## CIO Corner` — 1–2 sentence hook + `Read the CIO Angle →` (`#cio`).
  7. `## Agent 101` — concise answer to the top question + `Learn about <Concept> →` (`#agent101`).
  8. `Read the complete issue →` (issue URL), `Got a tip or a take on this issue? Just hit reply.`, one-line week-signal wrap, `See you next week — still watching, still distilling.`, bold `— The Distilled AI Digest Team`.

### Editor Persistence & Safety Rules
- Inject body HTML into `.ProseMirror` via synthetic `ClipboardEvent('paste')` with `DataTransfer` (`text/html` + `text/plain`) — `execCommand('insertHTML')` does not reliably persist in Beehiiv's Tiptap editor.
- Click and type Title and Subtitle with real keystrokes so React persists them; set Slug under Web → Post URL.
- Wait for `Draft | Synced`, then **reload the editor page** and verify Title, Subtitle, Slug, and all 8 links persisted.
- **NEVER publish, send, or schedule. NEVER upload the thumbnail.**

---

## Step 6: Handover Report to Ram

Report back with:
1. Live website URL + confirmation that all 9 anchors, thumbnail, and all 5 story images passed HTTP 200 live
2. Git commit hash
3. Beehiiv draft URL (confirmed Draft only, synced post-reload)
4. Final checklist for Ram: upload `assets/thumbnail_issueNN.png`, confirm slug, confirm Email delivery setting, review web/email preview, and publish.
