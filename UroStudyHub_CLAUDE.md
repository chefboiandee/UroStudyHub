# UroStudy Hub — Project Handoff & Roadmap

> **Potential Rename:** The app is currently named "UroStudy Hub" but is being architected for specialty-agnostic use. A rename is planned before any public release. Working candidates include StudyForge, StudyPulse, StudyDeck, and others. The internal localStorage keys (`uroStudyHub_*`) will need a data migration function when renamed. See IP section below for trademark considerations.

---

## Intellectual Property & Legal Notice

**Sole Creator & Inventor:** Andrew (last name withheld for privacy in this document)
**Date of First Creation:** March 2026
**Development Tool:** Built with assistance from Claude (Anthropic) as an AI coding assistant. All creative direction, feature design, UX decisions, and product vision are Andrew's original work.

### Original Innovations (for patent/trademark reference)

The following features and systems represent original creative and technical work by Andrew. Dates reflect when each was first implemented and functional:

1. **Structured 9-Phase AI Lecture System** (March 2026) — A method for AI-guided medical education that breaks any uploaded document into a fixed pedagogical sequence (Big Picture → Core Concepts → Pathophysiology → Diagnosis → Management → Surgical Techniques → Complications → Board Pearls → Rapid Review), with automatic phase detection from AI responses and user-controlled progression.

2. **AI-Organized Clinical Preference Cards with Incremental Updates** (March 2026) — A system where users input raw notes about attending surgeon preferences, and AI organizes them into structured reference cards. Subsequent notes are merged incrementally (only new notes sent to AI with strict preservation rules) to prevent format drift and information loss over repeated reorganizations.

3. **Gamified Medical Study Platform with Token Economy** (March 2026) — Integration of study tracking, AI tutoring, flashcard generation, and arcade-style medical mini-games (Stone Crusher, Clinic Rush, Drug Match, Buzzer Rounds) into a unified platform with XP, coins, tokens, ranks, streaks, and upgrades forming a self-reinforcing engagement loop.

4. **Upload-to-Curriculum AI Pipeline** (March 2026) — A system where users upload any syllabus, table of contents, or course outline, and AI parses it into a structured multi-phase study plan with topics, sections, and scheduling — making the platform content-agnostic.

5. **Adaptive Study Pacing Based on Time Commitment** (March 2026) — A scheduling system that dynamically adjusts weekly topic distribution based on user-configured study days per week and minutes per session, with automatic review/catch-up day insertion for lighter schedules and multi-topic stacking for intensive schedules.

6. **Cross-User Clinical Knowledge Sharing via Encoded Share Codes** (March 2026) — A system for encoding structured clinical data (preference cards, site guides, reference card packs) into portable share codes (`URO:TYPE:base64`) that can be transmitted via any text channel and imported with auto-detection and preview.

### Trademark Considerations

- **App Name:** Not yet finalized. Do NOT file trademark on "UroStudy Hub" if planning to rename. File on the final name.
- **Game Names:** "Stone Crusher," "Uro Clinic Rush," "Drug Match," "Buzzer Rounds" — consider trademark if games are marketed separately.
- **Feature Names:** "Pocket Guide," "Pimp Prep" — may be worth protecting if they become brand identifiers.
- **To preserve trademark rights:** Document first public use dates. Use ™ symbol on unregistered marks. File federal trademark registration (USPTO) when ready to commercialize. A trademark attorney can do a clearance search for ~$300-500.

### Patent Considerations

- **Provisional patent application** ($320 USPTO fee for micro-entity) establishes a priority date and gives 12 months to file a full utility patent. This is the recommended first step.
- **What's potentially patentable:** The 9-phase lecture system, the incremental AI card organization method, the upload-to-curriculum pipeline, and the adaptive pacing system are all novel technical methods that could qualify as software patents (especially method claims).
- **Prior art notes:** AI tutoring broadly exists (Khan Academy, Duolingo), but the specific 9-phase structured lecture system with phase detection, the incremental preference card updates, and the gamified medical study combination appear to be novel as of March 2026.
- **Document everything:** This CLAUDE.md file, git history, and development conversations serve as evidence of conception dates. Keep them.
- **A patent attorney consultation** (often free initial consult) can evaluate which innovations are worth filing on. Budget ~$8,000-15,000 for a full utility patent through prosecution.

### Copyright

- All source code is automatically copyrighted upon creation (no registration needed, but registration enables statutory damages).
- The AUA curriculum topic list in `AUA_PHASES` is factual/functional and likely not copyrightable by AUA, but the specific organization and phase groupings are Andrew's original arrangement.
- Reference card content (BPH meds, ADT, pregnancy, etc.) is general medical knowledge and not copyrightable.
- AI-generated content (organized preference cards, lecture responses) has uncertain copyright status under current law — the human-directed selection, arrangement, and editing of AI outputs likely qualifies for copyright protection.

### Development Hours

Track development hours for valuation purposes. Estimated as of March 22, 2026: ~40-60 hours of active development across multiple sessions. (Andrew should track going forward.)

---

## What This Is

UroStudy Hub is a single-file React web app (~10,700 lines) for medical board exam prep and clinical study tracking. It combines structured curriculum progress tracking, AI-powered tutoring, Anki flashcard generation, gamified mini-games, clinical quick-reference guides, attending preference cards, rotation site guides, and a sharing system — all in one `UroStudyHub.html` file with zero build step.

Currently urology-focused but architecturally designed for any medical specialty (or non-medical study). Users upload their own content; the platform provides the engine.

The user/creator is Andrew, a urology trainee.

## Architecture

**Frontend:** Single `UroStudyHub.html` file. React 18 + ReactDOM + Babel loaded from CDN. All state management via `useState`/`useEffect`/`useMemo`/`useRef`. No router — tab-based navigation via `page` state variable.

**AI Integration:** Multi-provider support for AI tutoring, Anki card generation, preference card organization, site guide organization, and study plan generation:
- **Claude API** — `claude-sonnet-4-20250514` via Anthropic REST with `anthropic-dangerous-direct-browser-access` header
- **Gemini API** — via Google's OpenAI-compatible endpoint
- **OpenAI API** — direct
- **OpenRouter** — one key, every model: Settings → Router loads the live catalog (`openrouter.ai/api/v1/models`, public) into a searchable list with $/1M prices and a FREE pill, and checks the key via `GET /api/v1/key` (warns when no credits were ever bought). Catalog cached in `uroStudyHub_orModels` (survives the Settings modal remounting). `:batch` ids, audio and image-generator models are filtered out. Default model `openrouter/auto` (`OR_DEFAULT_MODEL`).
- **LM Studio** — local model, OpenAI-compatible endpoint

Provider config stored in localStorage as `uroStudyHub_lmSettings`.

**Look and design system (2026-11-16 overhaul):** Apple-HIG-style. Colour tokens are CSS variables in the head `<style>`
(`--c-*` structural greys, `--a-*` accents, plus `--c-fill` / `--c-fill2` control fills, `--c-sep` hairlines, `--c-bar`
frosted bars, `--c-mut2` dim text, `--c-focus`), swapped by `[data-theme="light"]`; `THEMES` (6-digit hex, alpha gets
appended) carries each theme's `bg` / `cd` / accent `a` / `a2`, Night Shift = clinical blue. **Type scale:** never write a
bare small `fontSize: 9`; write `fontSize: "var(--f9)"` (`--f7` … `--f16`), so Settings > Text size (Compact = the old
sizes, Standard, Large; `uroStudyHub_text`, applied pre-paint as `data-text`) resizes everything. Primary buttons are a
solid `c.a`, not a gradient. Chrome icons are `Icon(name, size, strokeWidth)` (line SVGs in `ICON_PATHS`). Classes:
`ush-bar` (frosted header/tab bar), `ush-tbar` (tutor toolbars: buttons ≥ 36px, 40 on touch), `ush-wide` (the tutor
column widens to `min(1320px, 96vw)` on screens ≥ 1000px), `ush-tscroll` (tutor actions: one swipe row under 700px),
`ush-hide-narrow`. Tab bar buttons carry `data-nav=<page>` (the harnesses use it). Buttons get a soft press + hover
globally, except inside `[data-ise-view]` and under reduced-motion / `(update: slow)`: keep e-ink views motion-free.

**Storage:** All data in a single localStorage blob under key `uroStudyHub_v5` (the `s` state object). Settings stored separately in `uroStudyHub_lmSettings`. Custom study plans in `uroStudyHub_customPlans`. Active plan ID in `uroStudyHub_activePlan`.

**Hosting:** Served from Andrew's Mac:
```bash
cd "/Users/andrew/Desktop/Claude's Stuff"
python3 -m http.server 2020
```
Access alongside NomNom. UroStudyHub.html is in the same directory.

## File Structure

```
UroStudyHub.html              — The entire app (single file, ~10,700 lines)
UroStudyHub_CLAUDE.md         — This file
aua-tracker/                  — Older React+Vite version (NOT the active version)
  src/App.jsx                 — 668-line component (subset of features)
  package.json, vite.config.js, etc.
aua-tracker-v5.jsx            — Standalone compact JSX (203 lines, early prototype)
AUA core curriculum/          — 168 EPUB/PDF files organized by specialty
```

**The canonical version is `UroStudyHub.html`.** The aua-tracker/ directory and other JSX files are earlier iterations — do not modify those.

## Navigation & Pages

Tab bar with dynamic tabs (some toggleable). **Under 960px** (phones, iPad portrait) at most 5 show: with more than 5,
the first four (Hub, Study, Tutor, Anki) stay and the rest (Games, Guide, Sub-I, Links) move behind **More**, a bottom
sheet (`data-nav-more`, `data-more-item=<id>`; their tab buttons stay in the DOM with class `ush-nav-over`, hidden by
CSS). **960px and up** (iPad landscape, laptop) the same bar is a left **side rail** with every tab (CSS media query on
`.ush-bar`, `#root` gets 84px of left padding; not in the tutor-only door). `NAV_TABS` and its filter lines are
unchanged (the host swaps them); a trimmed window with 5 tabs or fewer has no More.

| Tab | Page ID | Label | Description | Toggleable |
|-----|---------|-------|-------------|------------|
| 🏠 | `hub` | Hub | Dashboard — the XP / streak strip, a Today card (greeting, % done, due count, one "Start studying" button, actionable alerts), pomodoro, check-in, this week, activity | No |
| 📚 | `tracker` | Study | Study Tracker with sub-tabs: Schedule, Plans, Core, Op Log, Stats | No |
| 🧠 | `chat` | Tutor | AI Tutor — freeform or structured 9-phase lecture mode | No |
| 📇 | `anki` | Anki | Anki card manager — AI generation, manual creation, export | Yes (`ankiEnabled`) |
| 🎮 | `games` | Games | Mini-game selector (opens overlay) | No |
| 📖 | `refs` | Guide | Pocket Guide — reference cards + attending prefs + site notes | No |
| 🎓 | `student` | Sub-I | Sub-Internship Toolkit (only when role=student) | Role-based |
| 🔗 | `links` | Links | Custom + built-in resource links | No |

### UI conventions (2026-11-29 declutter, modelled on the Tutor's one-row toolbar)

- **Header:** title + theme + Settings only. The XP / streak / coins strip shows on the Hub only (the Tutor keeps its
  chips in its title row on wide screens). No "<" back chevron on a tab root while the Hub is in the tab bar: the
  host-swapped anchor `{page !== "hub" && !TUTOR_APP && <button aria-label="Back to Hub"` is kept verbatim inside
  `{navHas("hub") ? null : <React.Fragment>…}`. "<" is for pushed views (an open Pocket Guide card: `data-guide-back`).
- **Sub-tab bars** (Study, Anki, Guide): the shared `subBar` / `subTab(on)` styles — plain text, no emoji, 44px, a
  line under the active tab. Hooks: `data-tview`, `data-atab`, `data-gtab`.
- **Rare things live in Settings**, grouped under small grey section labels: AI model (one summary row once connected,
  `data-set-ai-summary`; set-up open when nothing is connected or Settings was opened for a provider), reasoning effort
  (connected only), Study (Resident / Med student `data-role-opt`, commitment, reminders `data-set-reminders`), Text
  size, Features, SurgiLog, Data (Import a share code `data-hdr-import`, export CSV / JSON, surveys, Reset all
  `data-set-reset`). On a phone it is a bottom sheet. `SettingsHost` (a stable component calling the latest
  `SettingsModal`) re-renders it with the app; it used to be memoized and showed stale picks.
- **Lists:** a row opens its item; one quiet control at the right. Topic rows (Schedule, Hub › This week) use
  `doneCheck(isDone, key)`: a round check that marks done / not done (`data-done-check`). Notes on Schedule rows are a
  grey pencil (accent when a note exists).
- **Buttons:** one solid accent button per screen for the main action; secondary actions are `var(--c-fill)` capsules
  (32–36px). Don't build "var(--x)" + hex-alpha colours: the result is invalid CSS and the border / fill silently
  vanishes (THEMES `c.*` hex values are the only ones that take an alpha suffix).
- **Forms that are rarely used start closed:** Op Log's case form opens from "+ Log case" (`data-op-new`); Anki's tag
  box is one row with Edit (`data-anki-tags-edit`); Anki › Cards export steps open under Export (`data-anki-export`).

### Study Tracker Sub-Tabs (`tView`)

| Sub-tab | ID | Description |
|---------|----|-------------|
| 📅 | `schedule` | Weekly reading plan with adaptive pacing, commitment editor; while an In-Service sprint runs, today's sprint task on top (`data-ise="schedule-card"`; behind → opens the reshuffle) |
| 🎯 | `ise` | In-Service Exam Sprint (`IsePlanView`), its own tab — residents only (`sprintTabOn`; students don't take the ISE: no tab, no Plans card, no Hub / Schedule task) |
| 🗂 | `plans` | Plan management — AUA Core, Sub-I, custom plans ("+ New from syllabus" in the list header, `data-plan-new`); the sprint card (residents). Reminders moved to Settings |
| 📚 | `curriculum` | Full topic tree — phases → sections → topics |
| 🔗 | `oplog` | Resident Op Log (SurgiLog integration, toggle-gated); the case form opens from "+ Log case" |
| 📈 | `stats` | Statistics — rank (one row, the ladder under "All ranks"), confidence by topic. Export, surveys and Reset moved to Settings › Data |

### Pocket Guide Sub-Tabs (`guideTab`)

| Sub-tab | ID | Description |
|---------|----|-------------|
| 📖 | `cards` | Reference card grid + card content |
| 👤 | `attendings` | Attending preference cards with AI organization |
| 🏥 | `sites` | Rotation site notes/guides with AI organization |

> **Note:** Attending Prefs and Site Notes were moved from the Study Tracker to the Pocket Guide tab (March 2026) to consolidate all reference material in one place.

## Study Plans & Adaptive Pacing

Three built-in plan types:

1. **AUA Core Curriculum** (`AUA_PHASES`) — 133 topics across 9 phases + 17 categories. Board exam prep.
2. **Sub-I Curriculum** (`SUBI_PHASES`) — 12-week rotation curriculum for urology sub-internship.
3. **Custom Plans** — User-uploaded syllabi parsed by AI into structured phases/topics.

Active plan selected via `activePlanId` state. The `PHASES`, `FLAT`, and `TOTAL` variables dynamically switch based on which plan is active.
Each plan keeps its own ticks (`topicKeyOf` / `buildFlat(phases, ns)`, `PLAN_NS`): AUA Core keys are `p-s-t`, the Sub-I plan's
`subi:p-s-t`, a custom plan's `<plan id>:p-s-t` (s.done / conf / srs / notes all use them). Ticks saved before 2026-11 were all
`p-s-t`, so they stay with AUA Core. `doneN`, `TOTAL`, the stats and the schedule count the active plan only. Reorganize saves
`scheduleAnchorDone` / `scheduleAnchorPlan`, and "behind / ahead" counts the ticks after it.

### Study Commitment Settings

Users configure their study availability in the Schedule tab:
- **Days per week:** 2-7 (mapped to specific weekdays via `getStudyDays()`)
- **Minutes per session:** 15, 30, 45, 60, 90, or 120

These settings directly control weekly pacing:
```
topicsPerWeek = round(studyDays.length × (minsPerSession / 60))
```

| Days/wk | Min/session | Topics/wk | Behavior |
|---------|-------------|-----------|----------|
| 4 | 15 min | 1 | Very light — 3 review days per week |
| 4 | 30 min | 2 | Manageable for beginners |
| 4 | 60 min | 4 | Baseline — 1 topic per study day |
| 4 | 90 min | 6 | Some days get 2 topics |
| 6 | 120 min | 12 | Intensive — 2 topics every day |

The weekly schedule display adapts: fewer-topics-than-days shows "Review / catch-up" slots; more-topics-than-days stacks multiple topics per day.

## Core Features

### Curriculum Tracking
- Mark topics complete (checkbox) with date stamp
- Confidence rating per topic (1-5 circles)
- SRS (Spaced Repetition System) — tracks review intervals per topic using SM-2 inspired algorithm
- `SRS_INTERVALS = [1, 3, 7, 14, 30, 60, 120]` days
- Phase-by-phase progress bars
- Smart "next topic" suggestion

### AI Tutor (`page === "chat"`)
- **Freeform mode:** Ask any question
- **Structured Lecture mode:** Upload a PDF/EPUB/text chapter → AI delivers a 9-phase lecture:
  1. Big Picture, 2. Core Concepts, 3. Pathophysiology, 4. Diagnosis, 5. Management,
  6. Surgical Techniques, 7. Complications, 8. Board Pearls, 9. Rapid Review
- Lecture phase detection from AI response content (`lecturePhaseOf`, REVIEW-HELPERS block): only a phase heading moves the
  bar (the phase emoji or "Phase N" next to its name, "Phase N" opening a line, the emoji opening the reply, or, outside
  voice mode, a line opening with the phase name); "treatment", "mnemonic", "phase 3 trial" in passing don't
- "NEXT" and "SKIP" commands to advance phases (`isPhaseCommand`: the command, not "Next, explain…")
- **Toolbar:** under 1100px (`tutNarrow`, `matchMedia`: phones and every iPad in portrait, 744-1024; every iPad in landscape
  is 1133+) one row: model chip · cost · voice · Tools (`data-tools-btn`; shows 🍅 mm:ss while the timer runs). Under 700px
  (`tutPhone`) that row drops its text labels (mic icon, no "cost" word, "⋯"). Tools opens the timer, Upload / Auto-Anki /
  Saved / OR Skills / Clear and the style chips + Preview + ✏️ (`data-tools-sheet`): a bottom sheet on phones, a panel under
  the Tools button on tablets (`toolsAt`); buttons marked `data-tool-close` close it. 1100px and up: the same elements
  inline, wrapping, as before. The file input lives outside both so Upload works from
  the sheet. The "Unfinished lecture" banner sits in the Tutor column under the toolbar (`resumeBanner(true)`), floating
  only on other pages. Leaving the Tutor closes the sheet and the AI picker.
- **No AI connected:** sending (typed, a topic chip, a lecture start) opens the model picker instead; the message waits in
  the box and goes once a model is picked (`pendingAsk`). No cost pill until connected.
- **Cut-off replies:** `callAI` reads `finish_reason` / `stop_reason` and calls `onSuccess(text, { cut })`. A tutor reply
  cut at the length limit is marked (`msg.cut`, only role + content go to the API) with ▶ Continue / 🔄 Regenerate;
  Quick Ask notes it; Anki generation keeps the complete cards of a cut JSON list (`salvageJsonArray`) and says so; the
  syllabus parser says "cut off" instead of "invalid format".
- "DEEP" button for more detail on current section
- **Tutor Style/Persona picker** — 4 presets injected into system prompt:
  - 🔥 Engaging — dynamic, case-driven, energetic
  - 🩺 Clinical — structured, evidence-based, formal
  - 🤔 Socratic — question-first, guided discovery
  - 😎 Chill — relaxed, supportive, low-pressure
- **Custom learner note** — free-text field injected as "ADDITIONAL CONTEXT FROM THE LEARNER" in system prompt
- **Save & Resume sessions** — save full conversation + lecture phase to Saved Lectures; resume button restores all state
- Bookmark any AI response for later review (🔖; an exact duplicate isn't filed twice)
- **Rapid Review cheat sheets save themselves (2026-11-16).** When a structured lecture's phase-9 reply arrives, it is filed
  into `savedLectures` as an ordinary bookmark (`type: "bookmark"`, `phase: "One-Page Summary"`, `auto: true`, `cheat: true`;
  no tokens, only 💾 earns those). Detection is `isRapidReview` in the CHEAT block (heading must open the reply; the tail
  of phase 8, "NEXT for the rapid review", doesn't count), lecture mode only. 🔖 / 💾 work as before; regenerating a
  sheet swaps its auto-saved copy; the reply shows a tappable "✓ Saved to your cheat sheets" line. The Saved page has
  All / 📄 Cheat sheets / Sessions / Bookmarks filters, a search box, and Expand / Collapse all on the cheat-sheet list (A to Z by topic);
  bookmarks saved by hand from phase 9 count as cheat sheets too. Tests: `tools/cheat-save.test.mjs`, `tools/cheat-save.drive.mjs`.
- **Tutor-only door (2026-11-22):** `tutor.html` → `UroStudyHub.min.html?app=tutor` is the same app opened as just the
  tutor (for a quick pull-up, a home-screen icon of its own, or a window in another app). The head script sees the
  parameter before first paint: sets `window.__USH_APP = "tutor"`, `html[data-app="tutor"]`, the title, swaps the manifest
  link to `tutor-manifest.json` and adds the `icons/tutor-180.png` touch icon. In the app `TUTOR_APP` starts `page` on
  `"chat"`, drops the tab bar, Back, Import and the XP chips, titles the header "Tutor" and adds a home button
  (`[data-tutor-full]`, opens the full app). Same origin = same `uroStudyHub_*` storage: keys, models, saved sessions.
  On open it connects a provider that has a saved key (`tutorAutoProvider`: last used, else Claude / Router / Gemini /
  OpenAI in that order; never a local model); the full app still opens "AI off". Harness: `node tools/tutor-app.drive.mjs`.
- **Opening messages go through `planKick`** (upload, Deep Dive / Mastery Drill / Lecture start buttons, plan Start
  buttons): the handler sets the state, the effect sends from the next render. Never call `sendChat` from a timer set in
  the handler: it sends from the old render (no uploaded text, the old mode's prompt, the grey "Loaded" line wiped).
- **Regenerate response** button (🔄) on last assistant message
- Auto-generate Anki cards from lectures (configurable tags)
- Upload accepts: PDF, DOCX, TXT, MD, HTML, CSV, RTF
- **🎙 Voice mode (2026-11-16)** — the toolbar's Voice button (only where the browser can speak; not on the Boox):
  a spoken back-and-forth. Replies are read aloud sentence by sentence as they stream in (`speechSynthesis`); after each
  reply it listens for the answer (`SpeechRecognition`, hands-free by default, a soft chime first) and sends it. While on,
  `VOICE_RULE` is appended last to the tutor's system prompt: 40-120-word spoken turns, one idea then one check question,
  the Engaging style's way of explaining whatever style is picked, units / formulas in words, screen-only material
  (flowcharts, charts, mastery map, tables, cheat sheet) after an `ON SCREEN:` line; fenced blocks are never read aloud. Spoken commands: next / go deeper / skip (lecture),
  hint / skip / map (drill), repeat that, slower / faster, stop. Mic button cuts in mid-reply; 🔊 replays a message;
  empty chat offers "Explain a topic" / "Quiz me" starters. Settings (gear on the voice bar): voice (ranked: natural /
  neural / enhanced / premium first), speed, hands-free, chime; per device in `uroStudyHub_voice`. Screen kept awake
  (Wake Lock) while on in the Tutor. In voice mode the lecture's phase detection skips its loose keyword pass.
  Pure text logic (what gets said, utterance chunking while streaming, commands, voice ranking) = the
  `VOICE-TEXT-BEGIN/END` block (`node tools/voice-text.test.mjs`); engine = `makeVoiceEngine()`; E2E with stubbed
  speech + streamed Claude: `node tools/voice-tutor.drive.mjs`.
- **Rich replies (2026-11-16):** `renderRich()` draws every tutor / Quick Ask / saved / bookmarked reply: markdown pipe
  tables, `**bold**` / `*italic*` / `# headings`, KaTeX (via `renderMathText`'s fmt hook), a ```` ```mermaid ```` flowchart
  (a forgiving subset of Mermaid's flowchart syntax, laid out by the app's own layered layout in `<FlowChart>`: no library,
  so it stays Boox-safe) and a ```` ```chart ```` JSON line / bar chart (`<MiniChart>`, inline SVG, `--viz-1..4` colours;
  series also differ by dash, marker and texture for e-ink). `DIAGRAM_RULE` teaches the models the formats; it is appended
  to the tutor and Quick Ask prompts. A flowchart or chart shows a placeholder until its closing fence streams in. Harness:
  `node tools/tutor-rich.drive.mjs`.

### Anki Cards (`page === "anki"`, toggleable)
- **📖 Review tab (in-app reviewer, 2026-11-11; internal id `study`, default tab once you have cards)** — phone-first: due queue
  (learning → reviews → new, `ankiNewPerDay` new/day, learn-ahead 20 min), tap to reveal, Again/Hard/Good/Easy with the next
  interval on each button, Quick 10 / 25 / All sessions, undo, edit / suspend / delete on the card, tag filter, keyboard
  (space, 1–4, Z). Scheduler is Anki-classic (SM-2 style: steps 1m/10m, grad 1d, easy 4d, ease 2.5, lapse → 10m relearn).
  Cloze notes are one study unit per cloze number (like Anki's sub-cards), siblings buried until the next day.
  Pure logic = the `ANKI-SCHED-BEGIN/END` block in `UroStudyHub.html` (`node tools/anki-sched.test.mjs`); UI = `renderAnkiStudy()`.
  Per-card schedule lives on the card: `card.sc[unitKey] = { st, step, due, ivl, ease, reps, lapses, last, first }` (absent = new);
  `card.susp` = suspended. Study days roll over at 4am local. **Rewards:** 2 XP per graded review (+1 coin per 10, capped at
  100 reviews/day), a review keeps the streak (same rules as marking a topic done), the daily goal (`ankiReviewGoal`, counts
  `ankiDays[studyDay]`, not lifetime) pays one token, clearing the queue pays a once-a-day bonus. Manual "+10" logging on the hub
  still works (counts toward the goal, no XP). Deliberately NOT built yet: linking to real Anki (AnkiConnect read/answer),
  cross-device sync (each device has its own deck state — see Phase 2 Cross-Device Sync), FSRS, import from Anki.
- **📇 Cards tab** (was "Review"): the card browser — select, edit, delete, export; shows each card's study status and Resume for suspended ones
- AI-generated cards from topics or lectures
- Manual card creation (basic + cloze types)
- Batch generation from uploaded content
- Tag system for organization
- Export to Anki-importable format (TSV with separate basic/cloze files)
- AnkiConnect integration (push cards only; reading reviews / answering from the app is not built)
- Select, bulk delete (with confirmation), edit cards
- **Anki toggle** — settings toggle hides all Anki UI (tab, hub tasks, lecture buttons) when disabled

### Attending Preference Cards (Guide → 👤 Attendings)
- Add attendings, jot quick notes during cases
- **AI organization** into structured preference cards with sections:
  - OR Preferences (General), Case-Specific, Post-Op Orders, Clinic, Floor/Rounding, Misc
- **Incremental updates** — new notes merged into existing card without rewriting (AI sees only existing card + new notes, with strict preservation rules)
- **Full rewrite** option with confirmation dialog
- **Preamble stripping** — AI response cleaned to start at first `## ` header
- **Card header** — attending name displayed large and centered, not a generic label
- New/old note split: new notes highlighted in yellow at top, old notes collapsed at bottom
- Amber "● new notes" badge on attending list when unincorporated notes exist
- Share individual or all attending cards

### Rotation Site Notes (Guide → 🏥 Sites)
- Add rotation sites, jot notes about anything (OR info, codes, parking, wifi, schedules)
- **AI organization** into site survival guides with sections:
  - Weekly Schedule & Attendings, PGY-Level Expectations, OR & Procedure Info, Door Codes & Access, Where Things Are, Floor/Rounding, Clinic, Call & Consults, Tips & Tricks, Misc
- Same incremental update + full rewrite + preamble stripping as attending cards
- **Site guide header** — site name displayed large and centered
- Share individual or all site guides

### Universal Share System
- **Share Modal** — bottom-sheet with 3 options:
  - Native Share (mobile via `navigator.share()`)
  - Copy Share Code (encoded as `URO:TYPE:base64`)
  - Export JSON File
- **Import Modal** — paste box with auto-detection of `URO:` prefix, live preview, file upload
- **Import button** (📥) in header, always accessible
- **Share types:** ATT (all attendings), ATT1 (single attending), SITE (all sites), SITE1 (single site), PACK (reference card packs)

### Custom Links (`page === "links"`)
- **My Links** — user-addable custom links with title, description, URL, and emoji picker (20 options)
- Edit, delete, reorder (↑/↓) personal links
- **Built-in Links** below — AUA SASP, Core Curriculum, Guidelines, Update Series, Open Anki (if enabled), LM Studio
- Links persist in state as `s.customLinks` array

### Gamification & Token Economy
- **XP & Coins** — earned from completing topics, lectures, readings, Anki reviews, pomodoros, SASP
- **11-rank progression** — Pre-Med → ... → Department Chair
- **Daily streak** with streak shield upgrade
- **Tokens** — currency for playing games. Earned via study activities. A launch costs 1 token whatever the game (out of tokens:
  one free trial per game per day, then a gate question). A game's coin **unlock** price (150–350 💰, `unlockCost` in `ARCADE_GAMES`)
  is paid once; the token is the only ongoing price. Every game pays through `gameReward` under the same cap (150 💰 / 80 XP per claim).
- **Activity Log** — tracks all study actions with timestamps
- **Arcade variety (2026-11-11)** — nudges players toward a mix of games with carrots, never locks. All bookkeeping is the pure
  `ARCADE-PLAY` block in `UroStudyHub.html` (`ARCADE_GAMES` list, `arcadeRecordPlay` / `arcadeRecordOpen`), unit-tested by
  `tools/arcade-play.test.mjs`, driven end to end by block E of `tools/arcade-cards.drive.mjs`. A *play* = a round that finished and
  paid (coins or XP > 0); a launch is counted separately.
  - `s.gameStats[id] = { opens, plays, coins, last }` — the per-game counter (the Arcade card shows "N× played"; before this only the
    total `s.games` existed).
  - **Daily first-play bonus** — the first paid round of each game each *local* day also pays +25 💰 +10 XP (`FIRST_PLAY_COINS/XP`;
    `s.dailyFirst = { day, games }`). The card says "+25 💰 first play today", then "✓ today's bonus taken". A toast shows the bonus line.
  - **📋 Case Minimums** — paid rounds in N *different* games in a Monday–Sunday week (`s.rotation = { week, games, claimed }`) pay once per
    tier (`MINIMUM_TIERS`): 3 games +1 🪙, 5 games +1 🪙 +30 💰, 7 games +2 🪙 +100 💰 (the "full rotation", counted in `s.rotationFull`).
    The tokens go straight to `s.tokens`, not the activity log / `tokensEarned`, so they never light up the *study* heatmap or analytics.
    (Named "Case Minimums", not "case log", because the Case Log is the real surgical-case feature.)
  - Day and week keys are local time (`arcadeDay` / `arcadeWeek`); the streak and daily login still use UTC dates.
  - The top toast now has one timer (`flashToast`): an older toast's timeout used to clear a newer one early.
  - **Coin balance:** all shop items (unlocks 1,750 + upgrades 2,880 + themes 500 ≈ 5,100 💰) get bought up eventually, and the daily
    bonus adds up to 8 × 25 💰 a day, so expect the shop to run dry; see STATUS.md "Next steps" for the perk-expansion plan.

### Mini-Games (overlay via `showGame` state)

| Game | ID | Description | Multi-Specialty Potential |
|------|----|-------------|--------------------------|
| 👆 Snap Decision | `snap` | Swipe binary clinical calls; a different theme each round (Bench or OR, Surveillance or Intervention, Stent or No Stent, Admit or Discharge, Biopsy or Hold, Antibiotics or Not, Cut or Drug); built-in decks + AI decks; shared card-game shell with Board Buzzer (free game since 2026-11-09; Stone Blaster and Visual Dx retired that day, see STATUS) | **Universal** — themes are data (`SNAP_MODES`): any specialty is a new set of binary calls |
| 🏥 Uro Rush | `rush` | Top-down doctor sim, one shift that switches at random between outpatient clinic (incl. 🚑 Send to ED) and the inpatient consult pager; walk into a room and pick the right first step, then sign it at the nurses' station / workstation computer (rooms stay full until signed; arrivals back up into the hall). Merged the old Uro Clinic Rush (`clinic`) + Inpatient Consults (`consults`) in Oct 2026; either old unlock carries over. Own page `games/uro-rush.html` (canvas, floating joystick on touch) hosted in a frame (postMessage `rush:claim`/`rush:exit`); harness `tools/uro-rush.drive.mjs` | **Highly adaptable** — cases + order sets are data; swap scenarios for any specialty (EM triage, ortho clinic, peds, etc.) |
| 🛂 Pre-Op, Please | `preop` | Papers, Please-style pre-op desk: check each patient's papers against a policy binder that grows by day (identity, labs, culture, consent/side → blood-thinner holds per drug + β-hCG → infected-obstructed ESCALATE + the pre-op antibiotic order from the last 3 culture susceptibilities). Own page `games/preop-please.html` hosted in a frame (postMessage claim/exit); harness `tools/preop-please.drive.mjs` | **Highly adaptable** — rules + flaws are data; any "check the chart before the case" specialty |
| 💊 Drug Match | `drugmatch` | Conveyor belt — catch pills in correct drug class bucket | **Universal** — works for any specialty by swapping drug categories (abx classes, psych meds, chemo regimens, etc.) |
| 🔔 Buzzer Rounds | `buzzer` | Rapid-fire Q&A with timer | **Universal** — content-agnostic, just swap question banks |

> **Games & Target Audience:** The mini-games are a core differentiator but are inherently medical education tools. The broader app could theoretically serve non-medical studiers (law, engineering, etc.) via the curriculum tracking, AI tutor, and flashcard systems — but the games, clinical preference cards, site notes, and Sub-I toolkit are deeply medical. **The realistic target market is medical trainees across specialties** (including nursing students for NCLEX prep, PA students, etc.) — not general-purpose students. A multi-specialty expansion would need: (1) specialty-specific game content packs, (2) a game content authoring system or AI-generated scenarios, and (3) at minimum a dozen specialty variants to have broad appeal. The game engine architecture (Clinic Rush, Drug Match, Buzzer) is reusable — the content is what needs per-specialty work. **Key architectural goal:** Make the game engines **data-driven** — load game content from a JSON config per specialty instead of hardcoding. Then adding a new specialty is just a content pack, not new code.

#### Specialty Game Adaptation Plan

**Universally adaptable (swap content, same engine):**

| Engine | Specialty | Variant Name | Content |
|--------|-----------|-------------|---------|
| Drug Match (conveyor) | Nursing | Med Pass | Sort meds by schedule (PRN/scheduled/STAT) or route (PO/IV/IM/SubQ) |
| Drug Match | Psychiatry | Psych Med Sort | SSRIs, SNRIs, atypicals, mood stabilizers, benzos → class buckets |
| Drug Match | Anesthesia | Agent Sort | Induction agents vs paralytics vs reversal agents vs vasopressors |
| Drug Match | Peds | Dosing Check | Catch correctly weight-based-dosed meds, dodge wrong ones |
| Drug Match | Cardiology | Vaughan-Williams | Antiarrhythmics by class |
| Buzzer Rounds | *All* | *Same* | 100% content-agnostic — swap question banks per specialty |
| Clinic Rush (top-down) | Nursing | Floor Nurse Rush | Call lights, prioritize by acuity, delegate to CNAs |
| Clinic Rush | EM | Triage Rush | Assign ESI levels 1-5, route to trauma bay/fast track/waiting |
| Clinic Rush | Anesthesia | OR Manager | Bounce between ORs, hemodynamic changes, emergence |
| Clinic Rush | OB/GYN | L&D Rush | Multiple laboring patients, read strips, call for C-section |
| Clinic Rush | Surgery | Post-Op Floor | Catch complications (dehiscence, PE, ileus) before escalation |

**Stone Crusher engine (click falling objects) — identification/prioritization variants:**

| Specialty | Variant | Mechanic |
|-----------|---------|----------|
| EM | Trauma ABCDE | Click interventions in correct order (airway→breathing→circulation) |
| Cardiology | Rhythm Zapper | Click dangerous arrhythmias (V-tach, V-fib), let benign pass (NSR) |
| Dermatology | Lesion Spotter | Click malignant lesions (melanoma, BCC, SCC), let benign pass |
| Radiology | Finding Finder | Click imaging slices with pathology (pneumothorax, fracture, mass) |
| Nursing | Vital Sign Alert | Click critical vitals (MAP<65, O2<88%, HR>150) before patient codes |
| Peds | Milestone Match | Click age-appropriate milestones for displayed age |
| Surgery | Instrument Pass | Surgeon calls instrument, click correct one from falling tools |

**Potential new game engines (future):**
- **Match/Memory** — flip cards to match drug↔mechanism, pathology↔treatment
- **Triage Tetris** — patients stack up, slot them into correct bed/unit before overflow
- **Code Blue Sequence** — Simon Says with ACLS/BLS steps in correct order

**Unique per-specialty games** (1-2 per specialty that are specific enough to warrant a custom game, built on existing engines):

### Pocket Guide Reference Cards (`page === "refs"`)

| Card ID | Title |
|---------|-------|
| `foley` | Foley Sizing & Color Guide |
| `hematuria` | Hematuria Workup (AUA/SUFU 2025) |
| `renal` | Renal Colic |
| `uti` | UTI Treatment |
| `stone` | Stone Composition Guide |
| `psa` | PSA & Prostate Cancer Screening |
| `bph` | BPH Medications (comprehensive) |
| `bladder` | Bladder Cancer Staging |
| `trials` | Landmark Urology Trials |
| `pregnancy` | Urology in Pregnancy |
| `adt` | ADT & Hormonal Therapy |

### Sub-I Toolkit (`page === "student"`, role=student only)

| Sub-tab | Description |
|---------|-------------|
| Quick Cards | Clinical reference cards |
| Case Log | Log surgical cases |
| Pimp Prep | AI-generated pimp questions |
| Curriculum | Sub-I specific tracking |

### Other Features
- **Pomodoro Timer** — Hub page (full card) + Tutor page (compact strip; on phones in the Tools sheet, and the Tools button
  shows the running time). Configurable: 15/25/45 min. Runs from an end time (`pomoEndRef`), re-synced on wake.
- **SurgiLog Integration** — toggle via `ENABLE_SURGILOG` constant and the `opLog` feature flag; the "paste your Extension ID"
  warning shows only where `chrome.runtime` exists (desktop Chrome; never on an iPhone)
- **Feature flags** (`s.featureFlags`, Settings › admin › Study Mode Controls; every gate reads `ff`, a host that trims the page
  swaps the line `var ff = s.featureFlags || {};`): `games`, `shop`, `gamification` (XP, coins, tokens, streaks, ranks: the
  header strip, the Stats rank grid, coin / XP toasts, the Anki session's "+N XP", Reorganize's coin price), `prefCards`,
  `links`, `orSkills` (the Tutor's OR Skills button, empty-chat card and view), `subI` (the Sub-I plan in Plans + the
  student tab), `opLog` (Study › Op Log and SurgiLog in Settings). Missing = on.
- **Dates** — "today" is `studyToday()` (local, the day starts at 4am like Anki and the sprint); a case's date is
  `localYmd()` (local calendar date). Never `toISOString()` for a date the learner sees.
- **Storage problems are shown** — an unreadable save is kept as `uroStudyHub_progress_bad` and a bar says so; when storage
  is full the bar says saved sessions were trimmed to 4 messages, or that progress isn't being saved.
- **Dark / light mode** (header sun/moon button) with 5 color themes: Night Shift, Surgical Green, Renal Sunset, Cryoablation, Board Certified Gold; **Text size** (Compact / Standard / Large) in Settings
- **Export** — CSV export of study data
- **Gate Questions** — knowledge-check popups as engagement mechanism
- **PWA-ready** — inline manifest + service worker pattern available

## Data Model

### Main State Object (`s`, stored as `uroStudyHub_v5`)

```javascript
{
  // Study progress
  done: { "0-0-0": "2026-03-22", ... },
  medDone: { ... },
  conf: { "0-0-0": 3, ... },
  studyDaysPerWeek: 4,          // 2-7
  studyMinsPerDay: 60,          // 15, 30, 45, 60, 90, 120

  // SRS
  srs: { "0-0-0": { last, interval, ease, reps } },

  // Gamification
  xp: 1250, coins: 340, tokens: 5,
  streak: 12, lastDay: "2026-03-22",

  // Anki
  ankiCards: [{ id, front, back, tags, topic, type }],
  ankiEnabled: true,            // toggle to hide all Anki UI

  // Attending preferences
  attendingPrefs: {
    "Dr. Smith": {
      notes: [{ text: "...", ts: 1234567890 }],
      organized: "## OR Preferences\n- ...",
      organizedNoteCount: 5     // tracks which notes are incorporated
    }
  },

  // Rotation sites
  rotationSites: {
    "VA Main": {
      notes: [{ text: "...", ts: 1234567890 }],
      organized: "## Weekly Schedule\n- ...",
      organizedNoteCount: 3
    }
  },

  // Saved lectures
  savedLectures: [{
    id, type: "session", topic, messages: [],
    lecturePhase: 3, lectureMode: true, date: "ISO"
  }],

  // Tutor settings
  tutorStyle: "engaging",       // engaging, clinical, socratic, chill
  tutorCustomNote: "",          // free-text injected into system prompt

  // Custom links
  customLinks: [{ title, sub, url, emoji }],

  // Guide tab state
  guideTab: "cards",            // cards, attendings, sites

  // ... (gamification, activity, games, notes, etc.)
}
```

### AI Settings (`uroStudyHub_lmSettings`)
```javascript
{
  ep: "http://localhost:1234",
  model: "",
  on: false,                    // always resets to false on load
  provider: "gemini",
  claudeKey: "", claudeModel: "claude-sonnet-4-20250514",
  geminiKey: "", geminiModel: "gemini-2.5-flash",
  openaiKey: "", openaiModel: "gpt-4o",
  openrouterKey: "", openrouterModel: "openrouter/auto",   // OR_DEFAULT_MODEL; picked from the live list
}
```

## Known Issues & Limitations

### Current
- Games designed for keyboard (WASD) — need touch controls for mobile
- AnkiConnect integration partially built — connection exists but full sync flow incomplete
- Prestige system has state variables but no UI
- SASP mode has state but limited UI
- `on: false` reset on every page load means AI never auto-enables (intentional safety)
- Progress photos in localStorage will hit size limits — needs IndexedDB migration

### Recently Fixed (March 2026)
- ✅ Study pacing now responds to session length (was ignoring `studyMinsPerDay`)
- ✅ Saved lecture sessions can be resumed (was view-only)
- ✅ AI preference card preamble stripped ("Here is the organized card for..." removed)
- ✅ Card headers show attending/site name large and centered
- ✅ Attending prefs & site notes moved to Pocket Guide tab
- ✅ Incremental AI organization prevents format drift on repeated updates
- ✅ New/old notes split with visual differentiation
- ✅ Anki toggle hides all Anki UI when disabled
- ✅ Custom links replace hardcoded links page
- ✅ Tutor style picker (4 presets + custom note)
- ✅ Universal share system (share codes, native share, JSON export/import)
- ✅ Claude model ID corrected, API key validation, AI response validation
- ✅ Various game fixes (scaling, interaction distance, tutorial length)

---

## Roadmap

### Phase 1: Mobile Experience (High Priority)
- [x] Touch controls for games (virtual joystick / tap-to-move) — shipped April 2026 as reusable `<TouchOverlay>` (now only DrugMatch; Clinic Rush + Consults became Uro Rush, which has its own floating joystick)
- [x] Device detection + per-game fit hints in Games tab (device picker on onboarding + auto-detection fallback)
- [x] Snap Decision — touch-first swipe game (Bench or OR?) with AI-generated deck + seed fallback
- [ ] Responsive layout audit at 375px and 390px
- [ ] PWA support (inline service worker + manifest)
- [x] Touch-friendly Anki review (in-app Review tab, buttons + keyboard; swipe gestures not built)
- [ ] 44px minimum tap targets across non-game UI

### Parked: 🌌 Trail — learning-constellation map (tracker sub-tab)

Deferred 2026-08-24 (a full work-order ticket existed and was deliberately
deleted; rebuild from this summary when picked back up — re-verify all code
anchors, they drift).

**Concept:** canvas-2D 3D star map of the learner's actual path through the
study plan. Each completed topic = a star in its phase's constellation
(constellation centers on a gentle spine, per-topic deterministic hash
jitter); completion-order path threads them as a Catmull-Rom spline. Edge
classification by replaying completion order against the plan: `advance`
(exactly the next planned topic), `drift` (skipping within the phase), `jump`
(leapt to a later phase with an earlier one unfinished — drawn as a raised
pink arc), `return` (back to an open branch — same pink, dashed). Ghost stars
for planned-but-undone topics. Stats strip (on-rail %, jumps, peak parallel
phases) + a signature badge (Railrunner / Wayfinder / Comet by jump ratio).
Camera: fly mode (ease along spline, drag-orbit, pinch-dolly) and **step
mode** — zero rAF, one full draw per interaction, ‹ › node stepping.

**Data model:** `trailLog: []` appended in `markDone` (`{k,t,p,d,ts}`, cap
1500, shed to last 300 on localStorage quota), entries removed in
`unmarkDone`. Pure top-level functions (`buildTrail` / `layoutTrail` /
`catmullRom`) — deterministic, no `Date.now()`/`Math.random()` inside.

**Boox rules (load-bearing, from the 8/24 engine review):**
- Step mode is first-class, not a fallback. **`matchMedia("(update: slow)")`
  is Chrome 113+ — it silently never matches on NeoBrowser (≈Chromium ≤92)**,
  so auto-detection cannot carry the Boox: **persist the 🚀/🐢 toggle in
  localStorage** so one tap settles it permanently.
- Light theme must draw on a light canvas (dark bg = full-black e-ink
  rectangle). Dual palette, raw hex in JS (canvas can't read CSS vars; exempt
  from any var() sweep).
- No `shadowBlur` (fake glow via cached radial-gradient sprites), clamp DPR
  ≤ 2, stop the rAF loop when idle/hidden, ship nothing newer than ES2020 —
  one too-new token kills the ENTIRE single Babel script block at load, so
  smoke-test on the physical Boox before pushing.
- Go 7 is monochrome: phase colors flatten to gray — semantics must also live
  in geometry (raised arcs, dashes, labels), never color alone.

### Planned Game Sessions

#### Session B: On Call — Roguelike "Next Best Step" gauntlet
**Goal:** A run-based clinical reasoning game with meta-progression. The headline new game.

**Core loop:**
- Player picks a biome to start (Oncology / Stones / Infections / Trauma / Pediatrics). Each biome is a themed chain of cases with its own difficulty curve.
- Each case is a clinical vignette + 4 "next best step" options. Tap one. Wrong answer costs HP.
- Every 5 cases is a boss case — multi-step, higher HP cost, bigger reward.
- Between cases, pick 1 of 3 perks (loot-style choice): "+1 max HP," "First wrong answer per case is free," "Imaging questions reveal one wrong answer," "Drug-class hint for pharm questions," etc.
- Run ends at 0 HP → see stats → choose next run's starting biome.

**Meta-progression:**
- Start with 2 biomes unlocked; unlock more by completing runs.
- Cosmetic unlocks: themes, card backs, attending-personality voices for case narration.
- Persistent topic mastery — weak topics (from in-app confidence ratings) appear as "fortified" variants. As confidence improves, they get easier.

**AI integration:**
- Use existing `callAI` to generate fresh case content per biome.
- Bosses = longer multi-turn cases; cache a seed set of 5-10 per biome as fallback.
- "Attending voice" = system-prompt personality injection (chill / drill sergeant / old-school / research-minded) mapped to the tutor styles already in the app.

**Data model additions:**
- `ironlog_onCall_runs_{user}` — array of completed runs with biome picks, final stats.
- `ironlog_onCall_unlocks_{user}` — `{ biomes: [], perks: [], voices: [] }`.
- Game flag: `reqs: { touch: true }` — fully touch-first.

**Tech notes:**
- HP / streak state in component-local useState; run history via S namespaced storage.
- Boss cases: break the vignette into 3-4 sequential question objects; track subscore.
- Perk effects modeled as flags on the run object that mutate scoring/display logic.

**Estimated effort:** Medium-large. Plan for a dedicated session.

#### Session C: Stone Crusher → "Urolithiasis: Bullet Hell" (Gradius-style rework)
**Goal:** Retire the current asteroids-style Stone Crusher in favor of a side-scrolling bullet hell with unique staghorn bosses and urology-themed power-ups. Touch-first from the jump.

**Core loop:**
- Ship auto-scrolls right (or stays centered; enemies scroll left-to-right).
- Waves of small stones / crystals fly across with bullet patterns (simple linear at wave 1, spirals and scatter by wave 5).
- Every 3-4 waves: a boss fight. Staghorn calculus as boss art, 3 phases with distinct bullet patterns. Other bosses: Fournier's gangrene mass, BPH prostate wall, bladder tumor with muscle-invasion phase.
- Power-up pickups drop from destroyed enemies.

**Power-ups (urology-flavored):**
- **Suction URS** — cone-shaped vacuum that consumes incoming bullets in front of the ship (short cooldown).
- **Moses Mode** — beam splits into 3 with bonus damage on pulse.
- **PCNL Bomb** — full-screen clear, limited charges per run.
- **Dusting Laser** — faster fire, lower damage, good for crowds.
- **Popcorn Mode** — wide scatter spread.
- **Stent** — passive shield for 10 seconds.
- **Alpha Blocker** — slows enemy speed for 8 seconds.

**Controls:**
- Touch: virtual joystick (left thumb) + auto-fire + action buttons for PCNL bomb / ult.
- Desktop: WASD + spacebar / mouse click, preserves current muscle memory for users on laptop.

**Tech notes:**
- The old StoneCrusherGame ship/bullet/collision code is gone from the app (git history before 2026-11-09 has it); Stone Squadron's three.js scene is the live reference.
- Bullet patterns driven by JSON wave definitions — makes adding future bosses data-driven (aligns with Phase 4 specialty-agnostic goal).
- Side-scrolling simplifies physics: enemies move only on X axis at fixed speeds, bullets use simple parametric patterns.
- Stone Blaster (`blaster`) was retired on 2026-11-09 (`migrateArcade` refunds its upgrades/unlock), so a shooter would be a new game id and a new page in `games/` like Stone Squadron.

**Estimated effort:** Medium-large. ~1-2 weeks of focused work. Bullet patterns and boss phases are where time goes.

### Phase 2: Cross-Device Sync (Medium Priority)
**Recommended: Supabase (free tier)** — 500MB database, 50K monthly API requests, built-in auth, real-time subscriptions.

Sync: `done`, `conf`, `srs`, `xp`, `streak`, `ankiCards`, `attendingPrefs`, `rotationSites`, `savedLectures`, `customLinks`, `activityLog`.
Keep local: game state mid-session, UI state, pomodoro timer.

### Phase 3: AI-Generated Reference Cards (Core Product Differentiator)
- [ ] "Generate Card" button in Pocket Guide
- [ ] Card template system — existing cards as few-shot examples
- [ ] Inline card editor (WYSIWYG)
- [ ] "Regenerate section" and "Enhance with upload" buttons
- [ ] Card sharing/export as images or JSON
- [ ] Starter card packs per specialty

### Phase 4: Multi-Specialty Expansion
- [ ] **Rename app** (see note at top)
- [ ] Make all curriculum structures 100% user-defined/importable
- [ ] Strip AUA-specific naming from UI
- [ ] Specialty-agnostic reference card templates
- [ ] Community card pack sharing
- [ ] **Data-driven game engines** — game content loaded from JSON config per specialty (not hardcoded). Adding a specialty = adding a content pack, not new code.
- [ ] **Game content packs per specialty** — Clinic Rush scenarios, Drug Match drug sets, Buzzer question banks for EM, gen surg, IM, ortho, OB/GYN, peds, nursing/NCLEX, anesthesia, psychiatry, cardiology, derm, radiology, etc.
- [ ] **Game content authoring** — either manual specialty-specific content or AI-generated game scenarios from uploaded curriculum material
- [ ] **Specialty picker on onboarding** — sets default game content, reference card suggestions, and rank titles
- [ ] **Nursing edition** — NCLEX-focused variant with nursing-specific games (Med Pass, Floor Nurse Rush, Vital Sign Alert), nursing drug categories, and nursing-appropriate reference cards. Same engine, different content packs.
- [ ] **Per-specialty unique games** — 1-2 games per specialty that are specific enough to justify custom content (e.g., Rhythm Zapper for cardiology, Lesion Spotter for derm, Instrument Pass for surgery)

### Phase 5: Social & Accountability
- [ ] Study groups (opt-in progress visibility)
- [ ] Shared Anki decks
- [ ] Daily challenge
- [ ] Leaderboard

### Phase 6: Advanced Features
- [ ] AI-generated practice exams with score tracking
- [ ] Spaced repetition visualization / workload forecasting
- [ ] Complete AnkiConnect integration
- [ ] Prestige system UI
- [ ] Export to PDF
- [ ] Dark/light mode toggle

### Business / Pitch Strategy

**Near-term: QI Project**
- Frame as: "Gamified digital study tool to improve board prep engagement among residents"
- Measure: study hours, self-reported confidence, in-training exam score changes
- Publishable as QI research

**Medium-term: Multi-Specialty Medical Study Platform**
- Expand beyond urology to other medical/surgical specialties
- Core engine is reusable (gamification, SRS, AI tutor, reference cards, preference cards, site notes)
- Games need per-specialty content packs — Drug Match and Buzzer are easiest to adapt (swap content), Clinic Rush/Consults need specialty-specific scenarios, Stone Crusher engine reusable for identification/prioritization variants per specialty
- Realistic target: **medical trainees** (residents, fellows, med students on rotations) AND **nursing students** (NCLEX prep) — NOT general-purpose students. The clinical features (attending prefs, site notes, Sub-I toolkit, medical games) are too domain-specific for non-medical use, even though the study tracking core could work for anyone
- Nursing is a particularly strong adjacent market — large user base, high-stakes exam prep (NCLEX), and many game concepts translate directly (Med Pass, Vital Sign Alert, Floor Nurse Rush)

**Long-term: Acquisition target**
- Pitch after QI data proves engagement/outcomes
- What they'd buy: the design system and UX/engagement design
- Track development hours for valuation
- AI-provider-agnostic architecture is a selling point

### Technical Debt
- [ ] Split into modules (~10,700 lines in one file)
- [ ] Pre-compile JSX (replace Babel CDN)
- [ ] IndexedDB for large data (Anki cards, photos, activity logs)
- [ ] React error boundary
- [ ] Accessibility (ARIA labels, keyboard nav)
- [ ] Testing (SRS intervals, XP math, state persistence)

## Andrew's Setup Notes

- UroStudyHub.html lives at `/Users/andrew/Desktop/Claude's Stuff/UroStudyHub.html`
- AUA curriculum PDFs/EPUBs at `/Users/andrew/Desktop/Claude's Stuff/AUA core curriculum/`
- The aua-tracker/ React project and standalone JSX files are NOT the active version
- AI provider: likely Gemini (free tier) or Claude
- Currently single-user, localhost only
- No build step — just serve the HTML file
