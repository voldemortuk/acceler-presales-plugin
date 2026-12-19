# Changelog

This repo hosts two plugins in one marketplace: `acceler-presales` (root) and `acceler-post-sales` (`post-sales/`). Each versions independently in its own `.claude-plugin/plugin.json`; entries below are labeled by plugin. Bump the relevant plugin's `version` on every release so teammates' `/plugin marketplace update` picks up the change.

## acceler-presales [0.6.43] — 2026-12-19
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.42] — 2026-12-18
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.41] — 2026-12-17
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.40] — 2026-12-16
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.39] — 2026-12-15
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.38] — 2026-12-14
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.37] — 2026-12-13
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.36] — 2026-12-12
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.35] — 2026-12-11
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.34] — 2026-12-10
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.33] — 2026-12-09
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.32] — 2026-12-09
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.31] — 2026-12-07
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.30] — 2026-12-04
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.29] — 2026-12-01
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.28] — 2026-11-28
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.27] — 2026-11-25
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.26] — 2026-11-22
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.25] — 2026-11-19
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.24] — 2026-11-16
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.23] — 2026-11-13
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.22] — 2026-11-10
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.21] — 2026-11-07
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.20] — 2026-11-04
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.19] — 2026-11-01
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.18] — 2026-10-31
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.17] — 2026-10-27
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.16] — 2026-10-27
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.15] — 2026-10-25
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.14] — 2026-10-22
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.13] — 2026-10-19
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.12] — 2026-10-16
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.11] — 2026-10-13
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.10] — 2026-10-10
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.9] — 2026-10-07
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.8] — 2026-10-04
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-post-sales [0.4.9] — 2026-10-06

### Run notes, and where the instructor photo comes from
- **Run notes at the end of every run** (`content-generation/SKILL.md` §6d). A fix approved on someone's laptop fixes that one file, the plugin's instructions don't change. Each run now appends a short entry to the client's `run-notes.md`: what each reviewer found and what happened to it, what the person changed by hand that no reviewer raised, and what could not be carried over from a reference. The file belongs in `PostSalesPluginOutput` with the other working files, so maintainers can read it and turn repeat problems into rules. Only maintainers edit the plugin; doing this automatically, through a shared memory, is v2.
- **Instructor photo source order** (`live-session-deck/SKILL.md` §3.2): a photo the person gives, else the photo from a PowerPoint reference deck, else an earlier output for the same instructor, else initials and a line in "still to add". A Slides link or PDF cannot supply it, and the Knowledge Graph has no photos yet.

## acceler-post-sales [0.4.8] — 2026-10-06

### Works for someone who only installed the plugin
- **Save folder when there is no local copy of the repo** (`content-generation/SKILL.md` §1a). The save rule looked for the plugin's own folder under the work folder, which only exists on a maintainer's machine. Someone who installed from GitHub now gets their outputs in `Post-Sales Outputs/[Client]/...` inside the folder they opened Claude in, and is told the full path. Outputs are never saved inside the installed plugin copy, which is replaced on every update. Reference files (template backgrounds, fonts, logo, catalog) are read from the installed copy.
- **Reading a reference a person hands over** (`content-generation/SKILL.md` §6b). States what a Google Slides link, a PowerPoint file and a PDF each deliver (tested on real decks), that the reference supplies content while the house template supplies the look, and that anything that could not be carried over (diagrams, screenshots, speaker notes) must be listed for the person, never dropped silently.

## acceler-post-sales [0.4.7] — 2026-10-01

### Picking up an engagement someone else started
- **The start-up check now looks in Drive before calling a stage missing** (`content-generation/SKILL.md` §6c). `Outputs/[Client]/` only exists on the laptop that ran the earlier stages, so a second person picking the work up had an empty folder. When Drive is connected, the plugin checks the client's `PostSalesPluginOutput` folder (working files) and `B2B AI Programs` folder (learner-facing files), says what it found, asks before using it, and saves a local copy. It only finds what was uploaded before the handover; automatic two-way sync is v2.

## acceler-post-sales [0.4.6] — 2026-10-01

### First full eval run, and two small follow-ups from it
- **All 20 eval cases run for the first time, 20 of 20 passed** on the behaviour each one tests (before this, only 2 of the original 18 had ever been run). How the run was done and what it does not cover is recorded in `post-sales/evals/README.md`.
- **A first-pass FAIL now has a name** (`agent-loops/SKILL.md` §2): "not approvable, fix proposed, waiting on human approval." Review skills' verdict tables only describe end states, and several reviewers in the run had to work this out for themselves.
- **`mcq-legitimate-multiselect-not-flagged` clarified**: it measures the ambiguous-best-answer rule only; other findings on its deliberately minimal sample do not fail the case.
- **Pre-sales `setup` command**: removed an old line that symlinked a June workspace file over `post-sales/skills/live-session-deck/SKILL.md`. Post-sales skills are authored in the repo only.

## acceler-post-sales [0.4.5] — 2026-10-01


### Start-up check, scoped reviews, and a consistency pass
- **Start-up check for every generation command** (`content-generation/SKILL.md` §6c). Before building anything, the command names its mode in one line (fresh build, adapt from a reference, or tweak), checks what already exists under `Outputs/[Client]/`, and asks at most 3 to 5 questions for facts it can't work out. In adapt or standalone runs it writes and shows a short light brief (`Outputs/[Client]/light-brief.md`) first. In a fresh pipeline build a missing upstream stage still stops the command, which now offers two choices: run that stage, or go ahead standalone with a light brief.
- **Reviews are scoped to what was asked for** (`agent-loops/SKILL.md` §4). The handoff carries the mode, the scope and the light brief. A deliberately partial artifact (for example a 7-slide opening deck) is no longer failed for parts nobody asked for; what sits outside the scope is noted once, as information.
- **Demo link rule reconciled** between `deck-review/SKILL.md` §1.1 and `live-session-deck/SKILL.md` §3.20, which used to disagree. The learner's demo guide link sits on the slide's button. The speaker notes carry that link again plus the instructor's own link. The instructor version never goes on the visible slide.
- **`session-deck` command de-staled.** It no longer restates structure, colours or components; `live-session-deck/SKILL.md` is the single source for those.
- **Drive upload happens only on request in v1** (`content-generation/SKILL.md` §1b). A run ends with a list of the files it produced and the Drive folder each belongs in. A human uploads them, or asks the plugin to. Automatic, unattended upload through a service account is planned for v2.
- **Real e& Day 1 deck PDF removed from the repo** (`knowledge/deck-reference/eand-lowcode-day1-real/`). The written summary and the slide-types contact sheet stay; the deck itself lives in Drive only.
- **Plugin descriptions updated.** `post-sales/.claude-plugin/plugin.json` and the `acceler-post-sales` entry in `marketplace.json` now describe the full delivery pipeline instead of the old four-command scope. The `acceler-presales` description now points at this plugin for the delivery pipeline (wording only, no pre-sales behaviour change).
- **Consistency pass** across every skill, command and agent (three independent read-only audits, about 110 findings, then fixes). Commands that had drifted from their skills were realigned (Orientation and Closing commands no longer say to build through the HTML deck engine; the quiz command's pre-test/post-test difficulty is no longer reversed; slide planning lists the Demo as a mandatory input). Old Hungary and Nucleus-era sections of `live-session-deck/SKILL.md` are labelled alternate-only and its checklist matches the e& template. Reviewers now take objectives from the Lesson Plan, Facts Sheet or light brief, and apply the shared baseline on top of their own rubric. Assignments, impact reports and recaps save one file or folder per day. Two eval cases added for the new scope and demo-link rules (20 cases). Every cross-reference between files was checked by script and resolves.
- **Docs brought in line.** `README.md` now lists the whole pipeline (33 commands, 34 skills, 15 reviewers plus one fixer, 20 eval cases) and drops two commands that do not exist. `CONTRIBUTING.md` lists where the post-sales folders live and adds the "update your own installed copy after a bump" step. The pre-sales `setup` command's "what to run next" list now names `session-impact-report`.

## acceler-post-sales [0.4.4] — 2026-09-29

### Generation commands always find `Outputs/[Client]/` from the plugin root
- Fourteen commands (every `*-generation` command, `deep-research`, `discovery-checklist`, `instructor-finalization`, `dry-run-feedback`, `session-impact-report`) now state how to resolve the save path, per `content-generation/SKILL.md` §1a: find the folder that contains `post-sales/.claude-plugin/plugin.json`, build the full path from there, and read the file back after saving.
- **Why:** a real run on 2026-09-29 started in the workspace root, and a bare `Outputs/[Client]/` path saved into an unrelated client folder that happened to have its own `Outputs` subfolder.

## acceler-post-sales [0.4.3] — 2026-09-29

### `session-deck` detects the build mode and always hands off to review
- `/acceler-post-sales:session-deck` now works out which of the three build modes a run is in (fresh build, adapt, tweak) from what the human handed over, and says so in one line at the start.
- Fresh and adapt runs always end in the full `deck-reviewer` handoff. A tweak gets a targeted check of what changed.
- The command points at the e& Low-Code Day 3 template (`knowledge/deck-reference/eand-lowcode-day3-replica/`) as the default reference, and takes its design tokens from `live-session-deck/SKILL.md` instead of a palette hardcoded in the command.

### Also first shipped in 0.4.3: what landed after 0.4.2 without a version bump (2026-09-11 to 2026-09-29)
The version stayed at `0.4.2` for this whole period, so installed copies did not receive any of the following until this bump. Recorded here from the git history.

- **The generation pipeline (2026-09-11 onward).** A shared pattern skill, `content-generation/`, plus one skill and one command per stage: `discovery-checklist`, `onboarding-form-generation`, `deep-research`, `lesson-plan-generation`, `instructor-finalization`, `mcq-generation`, `demo-generation`, `assignment-generation`, `project-generation`, `hands-on-guide-generation`, `orientation-generation`, `closing-ceremony-generation`. Generated artifacts are handed to the matching existing reviewer agent where one exists (Deep Research is approved by a human read). `dry-run-feedback` was added as a bridge step that routes dry-run findings through the same fix loop.
- **`slide-content-planning` (2026-09-16).** A new stage that decides each slide's content and component before the deck is built, so `session-deck` only renders the plan. Added after three real attempts to fix a thin, plain-text-heavy deck through instructions alone.
- **Handoff to review is a completion condition (2026-09-16).** A generation run is not finished until its reviewer has been invoked (`agent-loops/SKILL.md` §2a-2). `session-deck` gained the explicit handoff it was missing.
- **Fixes from the first real pipeline test (2026-09-13 to 2026-09-14).** `Outputs/` anchored to the plugin root, roster counting and break-time conventions corrected, instructor picks need human confirmation, a concept-teaching content library added to `live-session-deck/`, and `knowledge/testing-rubric.md` distilled from that test.
- **Pipeline order and MCQ types (2026-09-18).** `mcq-generation` produces three separate reviewed files (pre-test, post-test, per-day in-session quiz). Demo and the in-session quiz now come before Slide Content Planning, so the plan reads both.
- **`session-recap-report` renamed to `session-impact-report` (2026-09-18).** The old name read as a variant of the learner recap; it is a stakeholder report, and the new name matches its output file (`impact-report.md`) and its reviewer (`impact-report-review`).
- **Save and export rules in `content-generation/` (2026-09-18).** Where each output belongs in Drive (§1b), HTML as the source with PPTX/PDF as on-request exports (§1c), and "explicit human input always wins" (§2a). Demo build guides moved from `.docx` to HTML. Deep Research and Slide Content Planning now read `knowledge/curriculum-graph.json`.
- **e& deck template (2026-09-18, rebuilt 2026-09-27).** The default deck reference changed from Nucleus to the real e& Low-Code Day 3 deck, with Nucleus and Hungary kept as named alternates. On 2026-09-27 the deck skill was matched to the real template: fixed 1280×720 canvas, the five real background images, the real type scale, and the real cover, divider, demo and timing layouts.
- **`post-sales/knowledge/` (NEW).** `engagement-catalog.md` (past engagements and the real content that exists for each, 2026-09-11), `testing-rubric.md` (2026-09-13), `curriculum-graph.json` (updated from outside this repo by the KG sync), and on 2026-09-27 `brand-assets/` (Acceler and PowerUp logos) and `deck-reference/` (the e& Day 3 template and a summary of the real e& Day 1 deck).
- **Three build modes and branding default (2026-09-27).** Every generation skill handles a fresh build, an adaptation of a real reference (full review) and a tweak in place (targeted check), per `content-generation/SKILL.md` §6b. Acceler branding is the default, asked once at discovery, with PowerUp only on explicit request.
- **MCQ changes (2026-09-27).** Real pre-test and post-test shape (10 single-correct plus 2 subjective, no multi-select), human-configurable counts, and five defect patterns found on generated sets written into `generation-learnings/mcq.md` as creation-time rules.
- **Orientation and Closing Ceremony rebuilt (2026-09-27).** Both are now edits of a real precedent PPTX (copy the real deck, change only the engagement-specific text in place), not fresh HTML builds. Both reviewers were updated to match.
- **`live-session-deck-builder` is not part of the plugin.** The 0.4.0 entry below presents it as new. As of this entry the repo contains no `post-sales/skills/live-session-deck-builder/` folder and no `live-session-deck-builder` command, and the git history on `master` and `post-sales/tanmaya` has no commit that adds or removes those files. The live delivery deck is built by `session-deck` with the `live-session-deck/` skill. The 0.4.0 entry is left as written.

## acceler-presales [0.6.7] — 2026-10-01
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.6] — 2026-09-28
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.5] — 2026-09-25
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-presales [0.6.4] — 2026-09-23
- Automated Knowledge Graph refresh (dynamic sync from Google Drive + instructor sheets).

## acceler-post-sales [0.4.2] — 2026-09-11

### Universal prose-quality baseline — embedded in every reviewer, not just documented
- **`agent-loops/SKILL.md` §2a-1 (NEW)** — every generated artifact this family reviews must read as human-written, technically strong, and instructionally sound. Two layers: the user's exact 5 style bans (no em-dashes, no 3-item rhetorical cadence, no "it's not an X, it's a Y," no "X is not just a Y, it's the whole point," no antithesis-as-a-crutch — prose only, never code/quotes) applied absolutely, plus an AI-tell density check verified against real external research rather than assumed: Wikipedia's actively-maintained "Signs of AI writing" page (cross-checked against independent word-frequency studies; called "the best guide to spotting AI writing" by TechCrunch, Nov 2025). The load-bearing caveat carried over faithfully: no single word or phrase proves AI authorship, only 3+ signals co-occurring in the same passage is a real signal — the rule explicitly bans failing a passage for one occurrence of "robust."
- **Citation/factual-claim integrity, elevated severity.** Grounded in a real, documented failure mode for AI-assisted technical/instructional content specifically: Springer Nature retracted a 2025 ML textbook after roughly two-thirds of its sampled citations were fabricated or substantially wrong. Any cited claim in reviewed content now gets the same escalate-immediately treatment as `impact-report-review`'s attribution-integrity rule, not a routine fix-loop round.
- **Specificity as the actual counter-signal**, not just a style rule — fluent-but-generic prose next to genuinely specific content (exact tool versions, real dataset names, actual sample sizes) is itself flagged, per a real academic AI-detection heuristic, independent of the word list.
- **Structurally embedded, not just documented in one shared file:** every reviewer agent's `skills:` frontmatter now lists `agent-loops` alongside its own skill (e.g. `skills: mcq-review, agent-loops`), so this preloads into every agent's context automatically — matching how the request was framed ("embed in all the Agents"), not left as a cross-reference an agent might or might not follow at runtime.
- **`generation-learnings/README.md`** gets one pre-seeded universal candidate ahead of the usual ≥3-occurrence promotion threshold — this rule applies identically to every content type once generation connects, and the evidence backing it is already stronger than a typical single-type fix-loop pattern.

## acceler-post-sales [0.4.1] — 2026-09-10

### Full eval coverage + the generation-side improvement loop
- **`post-sales/evals/` brought to full coverage**: 10 new golden cases added (was 8/16 agents covered, now 18 cases across all 16 — `mcq-reviewer` and `impact-report-reviewer` get extra cases where real-world risk is highest). New cases: `code-demo-no-run-evidence`, `hands-on-guide-real-credential-leak`, `discovery-thin-brief-missing-success-metric`, `orientation-missing-outcomes-section`, `closing-ceremony-embedded-mcq-handoff`, `session-recap-wrong-quiz-component`, `impact-report-fabricated-quote`, `coherence-tool-list-drift`, `audience-fit-fundamentals-mismatch`, and `content-fixer-refuses-to-weaken-objective` — the last one tests the single most safety-critical behavior in the whole family (the fixer refusing to "resolve" a finding by weakening the objective/rubric it's checked against), not a content defect.
- **`post-sales/generation-learnings/` (NEW)** — the generation-side half of "how do we improve over time," built as ready-to-wire infrastructure per the user's own stated plan ("once Tanmaya has created the generation I will connect it"), not guessed at. One file per content type (deck/code-demo/mcq/assignment/project/hands-on-guide/lesson-plan), structurally parallel to each reviewer's Memories log but pointed the other direction — stops the *generator* repeating a mistake instead of stopping the *reviewer* re-flagging one. Promotion rule: same rule fails ≥3 times across different generated artifacts → promotes from a routine fix-loop occurrence to a directive the generator should follow proactively. Three files seed a *candidate* entry ahead of that threshold (mcq, project, lesson-plan) where legacy-content evidence from this session's grounding pass was already overwhelming — explicitly marked as unpromoted, since no live generation fix-loop history exists yet to confirm it.
- **`agent-loops/SKILL.md` gains §8 (eval coverage) and §9 (the two-sided improvement loop)** — formalizes reviewer-side improvement (eval set + Memories + future impact-report data, already partly running) and generation-side improvement (the new `generation-learnings/` mechanism, infrastructure only) as the canonical "how this gets more robust over time" answer, rather than leaving it implicit across several files.

## acceler-post-sales [0.4.0] — 2026-09-10

### `live-session-deck-builder` (NEW) — learn a native-PPTX live-class template from a real reference deck
> **Note added 2026-10-01:** this skill and command are not in the plugin today, see the 0.4.3 entry above. The entry below is kept as originally written.
- **New skill + command** (`skills/live-session-deck-builder/`, `/acceler-post-sales:live-session-deck-builder`) targeting a genre `session-deck` doesn't cover: the **lecture-style native PPTX** an instructor presents while teaching concepts (LLM/RAG/agents-style content, or a business-scenario-driven demo walkthrough), interleaved with quizzes and timed breaks — built in Google Slides, not the KASE HTML engine. `session-deck` stays the right tool for the build-lab/VM-setup HTML arc; this is the other, more common live-delivery format.
- **Method:** copy-don't-rebuild (same philosophy as `pptx-deck`'s reference-matching approach), but at the *layout* level — `extract_template.py` classifies every slide into a recurring shell role (cover, instructor_intro, schedule_table, ground_rules, agenda_divider, quiz_time, break, thank_you, …) or a generic content-layout kind, emitting a structural `template_manifest.json` with **no extracted text/images/instructor photos** — safe to check in even though the source reference decks carry real names and proprietary curriculum content. `build_live_session_pptx.py` then copies the reference, does paragraph-level find/replace text swaps on shell slides, and appends new content slides on the template's own generic layouts.
- **Two templates registered and verified end-to-end**, both derived from real e& AI Builder programs (structural manifests only; the source `.pptx` files are never copied into this repo, referenced by path in each template's `reference.json`):
  - `lowcode-ai-builder` (e& AI Builder Low Code, Day 3 — 85 slides, 13.33×7.5in, concept-teaching style)
  - `nocode-ai-builder` (e& AI Builder No Code, Day 2 — 53 slides, 16×9in, business-scenario/demo style)
- **Cross-deck finding:** both decks share the same underlying shell-role → layout-name grammar (documented as the "Acceler default grammar" in the skill's SKILL.md) despite different clients, topics, and canvas sizes — confirming this is one underlying Google Slides master reused across programs, not two unrelated designs. Where they diverge (e.g. `nocode-ai-builder`'s workhorse content layout is `SECTION_HEADER`, not `lowcode-ai-builder`'s `SECTION_HEADER_1` — genuinely different layouts, and `nocode-ai-builder`'s layouts split across 2 slide masters) is documented per-template rather than papered over.
- **Each registered template gets its own `SKILL.md` addendum** (`templates/<name>/SKILL.md`) — the intended edit target when asked to "update the skill.md" for one specific template, keeping per-client-skin detail out of the shared method doc.
- Fixed a real bug found while proving the second template: layout-name lookup only scanned `slide_masters[0]`, which raised `KeyError` on `nocode-ai-builder` (its layouts live across two masters) — now scans all masters.

## acceler-post-sales [0.3.0] — 2026-09-10

### Content review (NEW) — per-type quality gates + session-level coherence check, before content ships
- **4 new single-artifact skills**, each independently reviewable right after that artifact is generated: `post-sales/skills/deck-review/`, `code-demo-review/` (notebooks + standalone code share one skill, checks overlap almost entirely), `mcq-review/` (kept separate from assignments — item-writing defects are a different failure mode from rubric defects), `assignment-review/`. Each SKILL.md splits into a tunable plain-English **Rules** section and a separate **Memories** log of human-dismissed findings (Kodus Kody Rules / Learnings pattern) so the rubric stays editable without touching orchestration logic, and repeat human dismissals stop being re-flagged.
- **`post-sales/skills/content-review/SKILL.md`** (rebuilt as orchestrator, v2) — runs the four per-type skills first, then adds the one check none of them can do alone: cross-artifact coherence (does the MCQ test what the deck taught, does the assignment reinforce the notebook, does difficulty escalate day-over-day). Includes risk tiering (high-stakes vs standard — borrowed from "tier by risk, not artifact type" production review practice) that scales *human attention depth*, never which hats run.
- **Human-gated fix loop, not autonomous auto-fix**: every FAIL is proposed with a suggested fix and requires explicit human approval before a fresh fixer agent applies it; the same original hat re-verifies fresh (never self-graded); max 2 rounds before escalating. Hard guardrail in every skill: the fixer may only edit the artifact, never the stated objectives or the rubric itself — the content equivalent of an agent "fixing" a failing test by rewriting the assertion (flagged in Addy Osmani's agentic-review writeup).
- **PR-vocabulary tier** (✅ Approve / 💬 Comment / 🔴 Request Changes) presented explicitly as a recommendation for the human checklist, never an auto-ship decision ("AI review is a sensor, not a verdict"). The 5-item human sign-off checklist reuses the honest GAP/THIN/partial-style flagging convention from `requirement-mapping`, preceded by a short plain-language walkthrough; a lightweight human command vocabulary (`explain` / `resolve` / `re-review`, borrowed from CodeRabbit) supplements plain approve/reject on each finding.
- **6 new commands**: `/acceler-post-sales:deck-review`, `:code-demo-review`, `:mcq-review`, `:assignment-review`, `:hands-on-guide-review`, `:project-review` for fast single-artifact feedback, plus `:content-review` for the full session-bundle pass.
- **Grounded against a 5-thread survey of ~15 real Acceler program folders** (Bosch, Nucleus, Cornerstone, Deloitte, ETS, 6 e& AI Builder variants, Lowe's, LVT, Yettel, PPF Hungary), not assumptions. Real findings folded into the rubrics: `hands-on-guide-review` (5th artifact type — standalone tool-access/setup docs, e.g. VM & AI Tools SetUp) and `project-review` (6th artifact type — capstone/multi-milestone projects with planted-bug grading and a verified reference-solution answer key; its central rule, quoting the source material directly, is that a rubric must distinguish "the agent complied" from "I saw the guardrail actually block it"); `code-demo-review` broadened to cover no-code/low-code build guides (Copilot Studio, Figma Make — confirmed across 3 independent program folders, not code-only); `mcq-review` gained multi-select-format detection (fixes a false-positive risk in the ambiguous-answer rule), explanation-completeness (a confirmed widespread gap — 3 of 4 sampled legacy sets had zero solution explanations), and topic-tag/difficulty-label/reuse-still-gets-checked rules; `assignment-review` gained the "starter kit gives you ~40%, state the split" rule and a weighted-rubric-table target shape; `deck-review` gained an explicit carve-out for Orientation/Closing Ceremony decks (logistics content, not Bloom's-taxonomy teaching content) and session-scoped alignment for single 60-90min masterclasses; the bundle orchestrator now excludes fixture/input data and post-delivery records (gradesheets, learner responses) from review scope. One open item, deliberately unresolved: a hybrid lesson/demo/assignment doc found in Cornerstone's content doesn't fit any of the 6 skills — flagged for more evidence before deciding if it's a genuine 7th type.
- **`post-sales/skills/agent-loops/SKILL.md`** (NEW) — the fix-loop mechanics (round bound, progress/spin-detection, maker/checker separation, the human-approval gate, the fixer guardrail) were duplicated near-identically across all 5 review skills; factored into one shared reference grounded in Addy Osmani's practical loop-engineering framework, so a mechanics change is one edit instead of five. Also documents the terminology distinction that matters here: every fix loop in this plugin is a bounded *goal* (runs until a condition is met), not a cadence *loop* — meant to be the shared pattern generation agents (Lesson Plan, Slide) reference too, not just review.
- Design grounded in real instructional-design frameworks (backward design/UbD, Bloom's Revised Taxonomy, worked-example/scaffolding-fade research, NBME item-writing guide) and checked against production multi-agent review practice (Qodo/CodeRabbit/Kodus architecture, Conventional Comments severity tiers, Quality Matters' 3-reviewer precedent, production code-review risk-tiering/human-in-the-loop lessons, and Osmani's loop-engineering framework) before locking — not guessed.
- **7 more pipeline-stage reviewers added**, each with its own skill/agent/command, grounded in either an existing in-repo spec or real local samples (Learner Onboarding Form response headers, Lesson Plan xlsx, Orientation/Closing Ceremony decks across 5 programs): `discovery-fit-review` (wires the existing `acceler-presales:discovery-checklist` into post-sales as a pipeline gate, extracts a Discovery Facts Sheet downstream reviewers check against), `onboarding-form-review` (checks the Learner Onboarding Form is actually tied to the stated program outcome, not generic intake), `lesson-plan-review` (the internal minute-level facilitator table — genuinely distinct from a Day-by-Day proposal or a deck; catches a real unchecked gap: row-duration sums never verified against stated session length), `orientation-review` and `closing-ceremony-review` (split into two skills, not one — Closing must hand off embedded assessment slides to `mcq-review` rather than duplicating that check; also resolved: a "Dry Run" deck is the same Closing deck rehearsed internally, not separate reviewable content — Live Tracker/Dry-Run ops tracking stays Control Panel territory as already agreed), `session-recap-review` and `impact-report-review` (post-delivery review of the two `session-recap` artifacts — the impact-report reviewer treats a fabricated quote attributed to a real, named learner as a high-severity factual-accuracy defect, escalated to a human immediately rather than run through the normal 2-round fix loop).
- **Folded in Acceler's own real module-creation checklist and historical review feedback** (Primary Research → Curriculum Design → Timeline Planning → SME Mapping → Module Creation → Module Review → Module Upload → Before/During/After the Class, plus real slide/notebook/MCQ/assignment feedback logs) as concrete rubric rules, not just the checklist headings: a new shared **Baseline Quality Bar** in `agent-loops/SKILL.md` (§2a) that every reviewer applies — zero spelling/grammar errors, formatting/notation consistency, no undefined acronyms, no duplicate slides, image citations — all grounded in real, repeated findings from actual review logs, not hypothetical nitpicks. `deck-review` gained a critical rule (no links to instructor-only solutions/notebooks accessible from student-facing slides, treated at security-finding severity), boilerplate/placeholder-demo-slide checks, and a slide-count-vs-duration sanity check (150+ slides for a 4-hour class was a real flagged pattern). `code-demo-review` gained explicit environment-setup and large-code-block-commenting checks. `assignment-review` gained a Setup & Resourcing Clarity rule (data-file docs, hardware spec, reference links). `project-review` now recognizes two legitimate house shapes, not one — the milestone/trap pattern (LVT) and a documentation-brief pattern (confirmed real: Motivation/Objectives/**role-relevance mapping**/Dataset/Prerequisites/Setup/Milestones/FAQs). `agent-loops` also now documents a dual human gate (internal review, then separately SME review — both real, distinct checkpoints per the house checklist, not one generic "human approves").
- **`audience-fit-review` (NEW, 8th artifact-adjacent reviewer)** — runs inside `content-review` alongside `coherence-reviewer`, but checks a genuinely different question: not "do the artifacts agree with each other" but "is this calibrated to the actual cohort and what the program promised them." Grounded in real threaded review comments on an actual e& Lesson Plan ("Cut the basic fundamentals... focus on practical," "Add more examples relevant to engineers") — direct evidence this class of defect is real, not hypothetical. Checks depth calibration against aggregated onboarding-form proficiency data, example/context relevance to the cohort's actual role, program-expectations fidelity against the Discovery Facts Sheet, and concern-responsiveness (does the content address what learners said they were worried about).
- **`onboarding-form-review` upgraded from reconstructed headers to a real pristine reference** (LVT's "Engineer Onboarding Form") — added Stack & Environment coverage for technical cohorts, a per-tool familiarity ratings matrix, and resolved an earlier open question: the "Discovery Form / Questions From Team Leads" the team asked about isn't a missing standalone artifact, it's a real, confirmed pattern — a conditional "FOR TECH LEADS · optional" section embedded inside the same onboarding form, not a separate document. No new skill needed for it; folded into `onboarding-form-review` §1.4.
- **Discovery Fidelity made a universal baseline check (`agent-loops` §2b), not just one reviewer's job** — direct response to the explicit ask: "matching the details we have from the discovery checklist... are we making sure that it is filled? That should be a proper pipeline." Every reviewer in the family now checks its artifact against the Discovery Facts Sheet where one exists, distinct from (and in addition to) each skill's own curriculum-alignment rule.
- **`lesson-plan-review` gained a cross-day demo-load-balancing rule**, grounded in a real threaded comment thread on an actual e& Lesson Plan xlsx ("Demos have to be lightweight as there are dedicated sections for demos in day 3") — a pacing defect only visible across the whole plan, not row-by-row.
- **`post-sales/evals/` (NEW) — golden test cases for the reviewer family**, grounded in real defects surfaced during this build (the MCQ Q11 near-duplicate distractors, the zero-explanation MCQ pattern confirmed in 3 legacy sets, a legitimate-multi-select negative case, the leaked-solution-link deck pattern, the undisclosed starter-kit split, LVT's compliance-vs-verified-enforcement rule, the missing-outcome-tie onboarding form, and the lesson-plan duration-sum gap). Investigated Claude Code's native `claude plugin eval` harness directly (`case.yaml`/`graders/*.md`) rather than guessing — it's real but gated to early access on this account (confirmed via `claude plugin eval init --bare`, returned "currently in early access"), so these cases run as a manual protocol for now, written to migrate cleanly once access opens rather than inventing a parallel custom runner.
- **Live-data boundary documented honestly (`agent-loops` §2c), not oversold.** Investigated `acceler-kg-sync` directly: `knowledge/files.json`/`graph.json`/`instr_candidates.json` are genuinely live (12h cron, Drive+4 Sheets→Supabase→republished into this plugin's `knowledge/` folder automatically, 1,833 files as of this check) and now documented as query-able by any reviewer needing to locate a real artifact. The separate "Delivered Curriculum Graph" is **not** yet machine-readable — it exports as `index.html` only, no JSON — so the existing "ask for objectives, never invent" behavior across this whole skill family is confirmed still correct, not a stopgap. Concrete next step named, not built here (different repo): extend `acceler-kg-sync`'s export to emit a `curriculum.json`.
- **Continuous-improvement mechanism defined** (`evals/README.md`): three feedback sources — the eval set (regression protection, grows on every real false negative/positive), per-skill Memories logs (repeated dismissals signal a rubric miscalibration to fix, not a one-off to keep dismissing), and impact-report data (PRD Phase 3, not yet flowing — the intended future input for recalibrating the Pacing/Difficulty and Engagement Ratio lenses against real outcomes instead of static rules).
- **Explicitly out of scope, not silently dropped:** the checklist's Module Upload section (Uplevel folder/access/resource-collection steps) and Before/During/After-the-Class Ops-team steps are platform/ops-tracking concerns — Control Panel/Live Tracker territory, consistent with the existing plugin/Control-Panel boundary. The checklist's Primary Research / Curriculum Design / Timeline Planning / SME Mapping section is a pre-content process-readiness gate conceptually adjacent to `discovery-fit-review` but not yet built out as its own check — flagged for a future pass, not invented now without real grounding.
- **`post-sales/agents/` (NEW)** — every hat is now a real, plugin-namespaced subagent (`acceler-post-sales:deck-reviewer`, `:code-demo-reviewer`, `:mcq-reviewer`, `:assignment-reviewer`, `:hands-on-guide-reviewer`, `:project-reviewer`, `:coherence-reviewer`), not prose telling a generic agent to "act independently." All 7 reviewer agents ship with `disallowedTools: Write, Edit(, NotebookEdit)` — they cannot edit a file even if instructed to try. Only `:content-fixer` has edit access, and it's only ever invoked with one pre-approved finding. This closes a real gap: a research subagent in this same session ignored a plain-language "don't edit files" instruction earlier during grounding research — a tool-level restriction can't be talked past the way a prompted one can. Every skill's §2/§3 and every command now name the actual agent instead of saying "independent Agent call." Caveat documented in `agent-loops/SKILL.md` §3: `content-fixer`'s edit access can't be scoped to "only this artifact" at the frontmatter level (no path-based tool restriction exists), so that specific boundary is still instruction-enforced — any fixer output touching a rubric/objectives file should be treated as an automatic escalation, not reviewed as a normal fix.

## acceler-presales [0.6.3] — 2026-09-09
- `knowledge/files.json` file records now carry a `drive_url` (direct `drive.google.com/open?id=...` link) — v0.6.2 shipped file citations with no way to actually open the source in Drive.

## acceler-presales [0.6.2] — 2026-09-09

### Knowledge Graph is now dynamic — first automated refresh
- `knowledge/graph.json`, `files.json`, `instr_candidates.json`, `INDEX.md` regenerated from a new live pipeline (Google Drive + 4 instructor rating sheets → Supabase → this snapshot), replacing the manually-run static build. See `voldemortuk/acceler-kg-sync` (private repo) for the sync job — runs on a 12h schedule going forward.
- Corpus grew from the prior static snapshot: 1,833 files (was ~1,072–1,394), 32 clients, 13 programs, 40 tools, all 30 canonical topics, 351 instructors.
- New: instructor records now carry live class ratings/assignment history from 4 Google Sheets (career, DSA/SSD, domain, MLSU/Agentic classes) where available — not present in any prior snapshot.
- Caveat: the legacy instructor-roster docs (bios/LinkedIn/expertise) weren't found in the two Drive folders this pipeline currently syncs, so only 131 of the 351 instructors have full profile data (backfilled from the previous static snapshot by name match); the remaining 220 are name-only until the real roster source is located and connected.

## acceler-post-sales [0.2.0] — 2026-08-06

### Pick your use case (NEW) — standalone Build Lab chooser
- **`post-sales/skills/build-lab-picker/SKILL.md`** (NEW) — how to build a standalone "pick your use case" page for a leadership Build Lab, pulled out of `live-session-deck`'s inline pick-cards slide (§3.11) into its own shareable URL. Documents when to use a standalone page vs. the inline slide, the shared `pick`/`pcard` component spec, content-sourcing rules (real use cases from the engagement brief, never placeholders), and the per-engagement Vercel deployment pattern.
- **`/acceler-post-sales:pick-use-case`** (NEW) — generates the standalone page; reuses design tokens and build-phase use cases from a session deck generated earlier in the same session, if one exists.
- Worked reference: `copilot-leadership-lab.vercel.app/pick-your-use-case` (CETIN × Yettel × Acceler "Build your AI team" Build Lab, e& PPF Hungary engagement).

## acceler-presales [0.6.1] — 2026-08-06

### Display name — "Acceler Atlas"
- Added `displayName: "Acceler Atlas"` to `plugin.json` and the `acceler-presales` entry in `marketplace.json`; `acceler-post-sales` gets `"Acceler Atlas · Delivery"`. This is purely a UI label — `/plugin` browse and install screens now show "Acceler Atlas" instead of the auto-humanized "Acceler presales".
- **`name` is unchanged on both plugins** — install commands (`/plugin install acceler-presales@acceler-local`, `/plugin install acceler-post-sales@acceler-local`), command namespacing (`/acceler-presales:proposal`, `/acceler-post-sales:session-deck`, etc.), and `enabledPlugins`/`pluginConfigs` entries all keep working exactly as before. `displayName` requires Claude Code v2.1.143+; older clients silently fall back to showing `name`.
- `acceler-presales` description now opens with what Acceler Atlas is and names all 7 remaining root skills explicitly, instead of a bare feature-arrow list.

## acceler-post-sales [0.1.0] — 2026-07-28

### New plugin — split out of acceler-presales
- **`acceler-post-sales`** (NEW plugin, same repo, `post-sales/` subdirectory) — delivery/post-sales artifacts now version and install separately from the pre-sales pipeline: `session-deck` (live delivery deck), `session-recap` (post-delivery learner recap), `session-recap-report` (post-delivery stakeholder analytics).
- **Why:** `acceler-presales` is a pre-sales orchestrator by name and by the majority of its commands (discovery, similar, proposal, proposal-deck, pricing, instructors). Session deck and session recap are delivery-phase artifacts generated after the deal closes, for a different moment in the lifecycle and often a different user. Splitting them into their own plugin makes both names accurate and lets either be installed/updated independently.
- Moved from `acceler-presales` into `acceler-post-sales`: `commands/session-deck.md`, `commands/session-recap.md`, `commands/session-recap-report.md`, `skills/live-session-deck/`, `skills/session-recap/`.
- Both plugins are listed in the same `.claude-plugin/marketplace.json` (`acceler-local`), so one `/plugin marketplace add` still gets you both; install either or both with a separate `/plugin install`.
- `commands/setup.md` (in `acceler-presales`) updated: the `live-session-deck` workspace symlink now targets `acceler-post-sales`'s own plugin cache path, and the "what to run next" listing is split by plugin.

## acceler-presales [0.6.0] — 2026-07-28

### Delivery/post-sales commands moved out (see acceler-post-sales above)
- `session-deck`, `session-recap`, `session-recap-report` and their skills (`live-session-deck/`, `session-recap/`) moved to the new `acceler-post-sales` plugin. `acceler-presales`'s own description and pipeline now cover only discovery → similar → proposal → proposal-deck → pricing → instructors.
- `commands/full-cycle.md`'s post-sales cross-reference updated to point at `/acceler-post-sales:session-deck` in the companion plugin instead of a command that no longer lives in this plugin.

## acceler-presales [0.5.0] — 2026-07-28

### Session recap skill (NEW) — post-delivery, learner + stakeholder artifacts
- **`skills/session-recap/SKILL.md`** (NEW) — how to build the two artifacts that follow every live delivery day: the learner-facing `dayN-learner-recap` (topics covered, quiz/discussion, cheat sheet, hands-on labs, parked Q&A, resources) and the stakeholder-facing `dayN-recap-report` (KPIs, per-learner tier categorisation with evidence, engagement by topic, feedback breakdown, action items). Documents the exact data pointers to ask for upfront for each, the design system/component library for each (they're deliberately distinct palettes), section-by-section structure with last-day branching logic (Wrapping Up + assessment link vs Before Day N+1), and the tier-assignment rule (behavior that day, never tenure).
- **`/acceler-presales:session-recap`** (NEW) — learner recap command.
- **`/acceler-presales:session-recap-report`** (NEW) — stakeholder report command.
- Both reference the standing prose style rules (no em-dashes, no 3-item rhetorical cadence, no antithesis-as-crutch constructions) so recap prose stays consistent with house style.
- Extracted from the LVT AI-Assisted Development Program's 4-day recap series (learner recaps + Day 3 stakeholder report) as the worked reference.

## acceler-presales [0.4.0] — 2026-07-01

### HTML→PPTX converter is now bundled + deck sources locked to canonical folders
- **`skills/pptx-deck/build_pptx.py`** (NEW) — the image-fidelity assembler (per-slide 2× PNGs → 16:9 PPTX) is now bundled next to its SKILL.md, so the converter is self-contained. Previously the SKILL referenced `build_pptx.py` "in this folder" but the script was missing — teammates couldn't run the export.
- **Deck sources verified byte-identical** to the canonical Pre-Sales Product builder folders:
  - `skills/proposal-deck/` ← `Deck Proposal Builder /HTML-Deck-Builder/` (KASE engine + Images + e& reference)
  - `skills/pptx-deck/` ← `Deck Proposal Builder /HTML-to-PPTX Converter/` (HTML→PPTX)
  - `skills/live-session-deck/` ← `Live Session-Deck-Builder/`
- README: corrected the `pptx-deck/` description (it is the HTML→PPTX image-fidelity converter that exports the **proposal-deck**, not a match-a-reference rebuild).

## acceler-presales [0.3.0] — 2026-07-01

### Deck commands split — pre-sales vs post-sales
- **`/acceler-presales:proposal-deck`** (NEW) — the pre-sales PITCH deck. Client-facing proposal/solution deck on the KASE engine (data-driven `SLIDE_DATA` slides, ~80 templates). The engine (`Slide_Library_v2/kase-render.js` + `kase-styles.css`), brand images, and the e& AI Builder reference deck are bundled in `skills/proposal-deck/` so the command is self-contained.
- **`/acceler-presales:session-deck`** (RENAMED from `/deck`) — the post-sales DELIVERY deck. The live hands-on session deck an instructor presents during delivery (VM setup, screenshots, build steps).
- **Why:** the old single `/deck` command only built the delivery deck and was mislabeled "live session deck," while the KASE proposal deck — the thing you actually pitch with — had no command at all.
- `full-cycle` Stage 4 now generates the pre-sales proposal deck; the session deck is documented as a later post-sales artifact.
- README, setup listing, plugin + marketplace descriptions updated.

## acceler-presales [0.2.0] — 2026-06-26

### Pricing skill
- **Excel (.xlsx) is now the default deliverable** for `/acceler-presales:pricing` (markdown demoted to an in-chat summary). Sheet is formula-driven off yellow assumption cells.
- **FX rule:** always pull the live USD→INR rate before quoting — never hardcode (≈ ₹94.5/$ as of Jun 2026; old ₹84 retired for new quotes).
- **Infra = VMs + Tools** combined into one line. Client-provisioned tools (e.g. Claude Code seats) excluded.
- **VM-days window:** cost VMs over program-days + 3–4 buffer days (not just in-session days); call the buffer out to the user.
- **Assignment Review** is now explicitly optional (drop when not grading / releasing solutions).

### Instructors command
- Fixed query to read instructor nodes from `graph.json` (not the file-index `instr_candidates.json`).
- Added **pre-sales vs post-sales (deliverable)** split with a deliverability heuristic.
- New `knowledge/instructor_delivery_flags.json` — human override of who is actually staffable; current `pre_sales_only`: Cassie Kozyrkov, Michelle K. Lee, Eric Siegel.
- Caveat header added to `skills/mini-ut-context/Instructor_Pool.md`.

## acceler-presales [0.1.0]
- Initial plugin: discovery → similar → proposal → deck → pricing → instructors, powered by the Acceler Knowledge Graph.
