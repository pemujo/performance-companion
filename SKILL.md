---
name: perf-review-companion
description: >-
  An always-on performance review companion for Gemini Agent on the web that
  tracks accomplishments across a multi-month and annual review cycle. Use when the
  user says "I need to work on my performance review", "update my
  accomplishments", "track my deliverables", "prepare my self-review", "run
  review companion", or asks to set up automated monthly tracking across Google
  Workspace. Features persistent Gemini Agent Memory, role-adaptive scanning,
  brag doc and OKR ingestion, Context-Action-Impact mapping, Delivery Readiness
  tracking, living Google Doc updates, interactive HTML dashboards, Calendar
  prep holds, and recurring monthly schedules. Don't use for single-file
  summaries, general meeting prep, or submitting official HR evaluations.
metadata:
  author: "Pedro Melendez"
---

# Performance Review Companion (Demo)

### *Always-On Performance Review Companion for Gemini Agent Web*

> [!IMPORTANT] **DEMO ONLY: NOT AN OFFICIALLY SUPPORTED GOOGLE PRODUCT** \
> This skill is an experimental technical demonstration and educational
> blueprint illustrating agentic workflow patterns with Gemini Agent. It is
> **not an officially supported Google product**, nor is it an official
> performance evaluation tool or human resources system.
>
> All generated drafts, summaries, gap analyses, and readiness badges are
> suggestions intended for personal organization. Users remain solely
> responsible for reviewing, verifying, and editing all materials before
> submitting any official performance evaluation.

---

### License & Copyright Notice

Copyright 2026 Google LLC

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    https://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

## Execution Model & Continuous Lifecycle

This skill operates as an **always-on companion** in **Gemini
Agent Web**, built around scheduled monthly wakeups (`0 9 1 * *`), incremental
delta tracking, and persistent state in **Gemini Agent Memory**:

* **Native Google Workspace Integration:** Uses connected Google Workspace
  tools across **Google Drive, Google Docs, Google Sheets, Google Slides,
  Gmail, and Google Calendar** to ingest documents, spreadsheets, decks,
  customer proposals, calendar engagements, and recognition emails, and schedule
  solo Calendar prep holds when action is needed.
* **Autonomous Background Schedule:** Registers a recurring monthly task
  (`0 9 1 * *`) via the platform's recurring task capability to process recent
  deltas unattended without requiring manual prompting.
* **Persistent Memory:** Saves and loads the user's configuration
  (`active_cycle_label`, `cycle_start_month_day`, `cycle_end_date`,
  `goals_status`, `target_doc_id`, `expectations_doc_id`, `brag_doc_id`,
  `okrs_doc_id`, `selected_roles`, `last_scanned_timestamp`,
  `extended_leave_note`, and `recurring_schedule_active`) in **Gemini Agent
  Memory** across runs.

---

## Connected Capabilities

Operate using the mounted Google Workspace, Memory, Scheduling, and UI
capabilities available in the active Gemini Agent Web session (use each
capability's native CLI or tool workflow rather than inventing helper APIs):

* **Google Drive & Workspace Search:** Search and read Docs, Sheets, Slides,
  PRDs, proposals, technical specs, and architecture decks across Drive.
* **Google Docs:** Read expectations, OKRs, and brag docs; create and update
  the Primary Accomplishments Google Doc with clean headings, styled tables,
  callouts, and clickable links (and clean tabs when helpful).
* **Gmail (Read-Only Discovery):** Search launch announcements, code review
  alerts, issue resolutions, customer emails, and peer recognition. Never
  draft or send outbound emails.
* **Google Calendar:** Extract workshops, presentations, project milestones,
  upcoming review 1:1 invites, and declared out-of-office leave blocks;
  schedule solo 15-minute prep holds (no guests) ahead of upcoming review 1:1s
  or when a goal hits `Needs Attention`.
* **Gemini Agent Memory:** Persist and retrieve structured configuration state
  and preferences across sessions.
* **Recurring Task Scheduling:** Register and manage recurring monthly or
  weekly background runs (`0 9 1 * *`, escalating to `0 9 * * 1` near deadlines)
  when recurring task scheduling is enabled in the environment.
* **Deliverables & Interactive UI:** Output a standalone interactive HTML
  dashboard in the workspace deliverables directory, and optionally emit a
  compact interactive summary card if interactive UI surfaces are enabled on
  the turn.

---

## Step-by-Step Execution Workflow

```text
                  ┌───────────────────────────────────────────────┐
                  │ Check Gemini Agent Memory & Search Drive:     │
                  │ "<User Name> - Performance & Goal             │
                  │  Accomplishments (<active_cycle_label>)"      │
                  └───────────────────────┬───────────────────────┘
                                          │
                    ┌─────────────────────┴─────────────────────┐
                    ▼                                           ▼
       [Resuming Run (Memory Found)]              [First-Time Setup (No Memory)]
       • Load all config from Agent Memory         • Run background detections
       • ZERO questions asked                      • Present 1 Consolidated Setup Card
       • Proceed straight to Step 2                • Save state to Memory & proceed
```

---

### Step 0: Pre-Flight & Workspace Connectivity Check

1. Verify that Google Workspace tools (Drive, Docs, Gmail, Calendar) are
   connected and responsive.
2. If credentials or permissions have expired during an unattended background
   run:
   * Record `auth_status: "EXPIRED_CREDENTIALS"` in **Gemini Agent Memory**.
   * Pause execution gracefully and notify the user to re-authenticate when
     opening Gemini Agent.

---

### Step 1: State Initialization & Setup-Once Memory Routing

Check Gemini Agent Memory first so setup only happens once:

#### Resuming Run (Saved Memory Found — ZERO Setup Questions)

* **Trigger Condition:** Gemini Agent Memory contains a saved companion
  configuration with a valid `target_doc_id` and `expectations_doc_id` (or the
  Primary Google Doc already exists in Google Drive with a `Last Synced`
  header).
* **Execution Rules:**
  1. Instantly restore all runtime variables from Gemini Agent Memory:
     * `active_cycle_label`: Review cycle label last persisted (e.g., `2026` or `FY2027`)
     * `cycle_start_month_day`: Confirmed annual cycle rollover date (e.g., `01-01` for Jan 1, `04-01` for Apr 1)
     * `cycle_end_date`: End date of the active review cycle (e.g., `2026-12-31`)
     * `goals_status`: `"verified"` or `"awaiting_new_cycle"`
     * `target_doc_id`: Primary Accomplishments Google Doc ID
     * `expectations_doc_id`: Verified Goals / Expectations Google Doc ID
     * `brag_doc_id`: Personal Brag Doc ID (or `"none"`)
     * `okrs_doc_id`: Team OKRs Doc ID (or `"none"`)
     * `selected_roles`: Active scan vectors (e.g. `["ENGINEERING", "PRODUCT"]`)
     * `last_scanned_timestamp`: Timestamp of the previous successful scan
     * `extended_leave_note`: Extended leave dates (if any)
  2. **Cycle-Rollover & Early-Cycle Check (`today > cycle_end_date`):**
     * **Freeze Prior Cycle:** Never overwrite the previous cycle's Primary Doc once the user's confirmed rollover date (`cycle_start_month_day`) passes and the new cycle begins (unless an upcoming prior-cycle review 1:1 is within 14 days on Calendar).
     * **Auto-Probe New-Cycle Docs:** Silently search Drive for user-owned docs matching the new cycle (`<new_cycle_label>` / `<current_year>`) + `'Expectations'`/`'Goals'`, `'OKRs'`, and `'Brag'`/`'Notes'`, preserving `selected_roles` and `cycle_start_month_day`.
     * **If New-Cycle Goals Exist:** Advance `active_cycle_label` and `cycle_end_date`, set `goals_status = "verified"`, link the new doc IDs (creating `<User Name> - Performance & Goal Accomplishments (<cycle_label>)` if needed), and proceed normally.
     * **If New-Cycle Goals Do NOT Exist Yet (Early-Cycle Grace Mode):** Advance `active_cycle_label` and `cycle_end_date`, set `goals_status = "awaiting_new_cycle"`, clear stale prior-cycle `expectations_doc_id` / `okrs_doc_id` / `target_doc_id`, and enter **Early-Cycle Holding Mode** (do not pause or ask setup questions).
     * **On Subsequent Runs While `goals_status == "awaiting_new_cycle"`:** Re-probe Drive for new-cycle Goals/OKRs at the start of each run; once discovered, switch to `"verified"` and retroactively map deliverables captured since the cycle start date.
  3. **STRICT PROHIBITION AGAINST ASKING SETUP QUESTIONS:**
     * Never ask the user to confirm roles, paste brag doc links, confirm
       expectations, or verify OKRs when saved memory is present.
     * All settings are already calibrated and saved in Gemini Agent Memory.
  4. Emit a single clean status update:

     > *"Resuming Review Companion: Loaded saved configuration from Gemini Agent
     > Memory. Ingesting goals and scanning deliverables from
     > `<last_scanned_timestamp>` to present..."*

  5. If `goals_status == "verified"`, read the expectations Google Doc directly by ID.
  6. **Proceed to Step 2 (Goals & Expectations Ingestion).**

---

#### First-Time Setup (No Saved Memory — One Consolidated Setup Card)

* **Trigger Condition:** No companion configuration is found in Gemini Agent
  Memory, or `expectations_doc_id` is not yet configured.
* **Execution Rules:**
  1. **Execute Background Discovery First (Silent Pre-Checks):**
     * Search Google Drive for user-owned expectations/goals documents modified
       in `<current_year>` (matching `'Expectations'` or `'Goals'`).
     * Search Google Drive for personal brag docs or running notes modified in
       `<current_year>` (matching `'Brag'`, `'Notes'`, or `'Accomplishments'`).
  2. **Present EXACTLY ONE Consolidated Setup Card:**
     * Never ask setup questions turn-by-turn or scatter prompts across
       multiple messages.
     * If interactive UI surfaces are available on the turn, you may render
       this setup step as an interactive form card; otherwise present this
       single consolidated onboarding prompt in Markdown:

     ```markdown
     **Welcome to Performance Review Companion Setup (<CYCLE_LABEL> Cycle)**

     I have pre-configured your review companion based on your Google Workspace profile. Please review and confirm:

     1. **Role Profile:** `[Engineering + Product Strategy]` *(or specify vectors: Engineering, Customer Solutions & Sales, Product Strategy)*
     2. **Official Goals / Expectations Doc:** `[Found: <Doc Title> (<Doc Link>) | or paste Google Doc URL]`
     3. **Personal Brag Doc / Notes:** `[Found: <Doc Title> (<Doc Link>) | or paste URL / 'none']`
     4. **Team OKRs Doc (Optional):** `[Paste Google Doc URL / 'none']`
     5. **Review Cycle & Rollover Date:** `[Jan 1 – Dec 31 (Calendar Year) | or specify start/end date, e.g., Feb 1, Apr 1, Jul 1]`
     6. **Extended Leave (Optional):** `[Specify dates if >2-4 weeks OOO / 'none']`

     *(Reply to confirm or provide adjustments, and I will create your living primary tracker and interactive dashboard).*
     ```

  3. **Wait for User Response & Commit State to Gemini Agent Memory:**
     * If the goals URL is missing and no candidate was found in Drive, wait for
       the user to provide the link.
     * Read the confirmed expectations doc.
     * Create the Primary Google Doc `<User Name> - Performance & Goal Accomplishments (<cycle_label>)`.
     * Persist the full companion configuration (`active_cycle_label`,
       `cycle_start_month_day`, `cycle_end_date`, `goals_status`,
       `target_doc_id`, `expectations_doc_id`, `brag_doc_id`, `okrs_doc_id`,
       `selected_roles`, `last_scanned_timestamp`, `recurring_schedule_active`)
       in **Gemini Agent Memory**.
     * **Proceed to Step 2 (Goals & Expectations Ingestion)** to parse the goal
       hierarchy and extract active keywords.

---

### Step 2: Goals & Expectations Ingestion

1. **Grounded Source of Truth:** Expectations must originate from:
   * Persisted `expectations_doc_id` in Memory (Resuming Run), OR
   * Confirmed user document link from the Consolidated Setup Card (First-Time Setup).
2. **Extract Structured Hierarchy & Active Keywords:** Parse and extract:
   * Goal headings (Goal 1, Goal 2, Goal 3, etc.) and status (`Active`,
     `Completed`, `Deprecated`).
   * Key Strategies / Key Results under each goal.
   * **Active Goal Keywords:** Extract deduplicated project names, deliverable
     nouns, systems, and initiative terms directly from the expectations (e.g.,
     `["Customer Onboarding", "Architecture", "Customer POC", "API Integration",
     "Security Audit", "Release v2.0"]`). These dynamic keywords drive file
     discovery in Step 3.
3. **STRICT VERIFICATION & ANTI-CONTAMINATION GUARDRAILS:**
   * NEVER invent or extrapolate goal titles or descriptions.
   * NEVER adopt documents owned by other colleagues without explicit
     authorship.
   * If `goals_status == "awaiting_new_cycle"` (early-cycle rollover before new
     goals or OKRs are finalized), do **not** pause or block execution: keep
     `active_goal_keywords = []` and proceed to Step 3 in **Early-Cycle Holding
     Mode** to capture initial deliverables in standby until goals appear.
   * Otherwise (when not in early-cycle rollover and verified expectations are
     missing), pause execution and request the verified link.
4. **Proceed to Step 3 (Multi-Surface Workspace Discovery).**

---

### Step 3: Multi-Surface Workspace Discovery (Dynamic Delta Scan)

#### 0. Dynamic Scan Boundary Computation (Never Use Static Dates)

Before executing searches, compute the scan start boundary dynamically from
`cycle_start_date` and `last_scanned_timestamp`:

* **First Run of the Cycle** (no `last_scanned_timestamp`, or cycle rollover):
  Scan full Cycle-To-Date starting from the confirmed `cycle_start_date`
  (e.g., `<YYYY>/<MM>/<DD>` for Gmail, `<YYYY>-<MM>-<DD>T00:00:00Z` for Drive
  and Calendar; defaults to Jan 1 if calendar-year cycle).
* **Incremental Run** (`last_scanned_timestamp` exists for the active cycle):
  Scan strictly from `last_scanned_timestamp` to the present.

#### 1. Goal-Driven Drive Discovery across Docs, Sheets & Slides

* **Multi-Surface Scope:** Search across Google Docs, Google Spreadsheets, and
  Google Slides. Never restrict queries to text documents only.
* **Dynamic Query Construction:** When `active_goal_keywords` is non-empty,
  query Drive using the `active_goal_keywords` extracted in Step 2, filtered to
  non-trashed files modified on or after the scan start boundary.
* **Early-Cycle Role Fallback (`goals_status == "awaiting_new_cycle"`):** When
  new-cycle goals are not published yet (`active_goal_keywords` is empty),
  rely on the user-owned baseline query, Brag Doc links, Step 3.3 recognition,
  and Step 3.4 role-adaptive vectors to capture early-cycle work in standby so
  it can be retroactively mapped once goals are finalized.
* **Primary User-Owned Baseline Query:** Also list user-owned files (`'me'` as
  owner) modified on or after the scan start boundary.
* **Attribution & Collaborative Verification Rule:** When a collaborative file or
  spreadsheet is found (e.g., shared technical proposal, customer tracker, or
  design doc):
  1. Accept it if the user is an owner, editor, contributor, or named
     collaborator, AND
  2. The topic directly aligns with an active Goal or Key Strategy keyword.
* **Anti-Spam Exclusion Rule:** Disqualify organization-wide templates or
  presentations with no individual user contribution.

#### 2. Collaborative / Non-Owned Deliverables (The "Brag Doc Anchor")

* If `brag_doc_id` is configured, read it in full.
* Any external document, spreadsheet, customer win, or project link explicitly
  cited in the user's Brag Doc is ingested and mapped to the corresponding goal.

#### 3. Peer Recognition & Spot Awards (MANDATORY BASELINE - 100% of Runs)

* **Always Query Gmail with Dynamic Date Boundary:** Search Gmail for
  recognition threads matching
  `("recognition" OR "kudos" OR "spot bonus" OR "peer bonus" OR "award" OR "congratulations")`
  after the scan start date.
* **Extraction & Competency Mapping:**
  * Extract sender name, timestamp, verbatim message/quote, and attributed
    teamwork or cultural pillar (*Collaboration*, *Leadership*, *Customer
    Focus*, *Inclusion*).
  * List all items under **Part 3: Deliverable & Artifact Index** (`Peer
    Recognition & Awards`).
  * Use them as objective evidence when pre-formatting **Sample Question 2
    (Core Values & Cross-Functional Collaboration)** in Part 4.

#### 4. Role-Adaptive Scan Vectors

* **Engineering & Technical Vector (`ENGINEERING`):**
  * **Code Reviews & Pull Requests:** Search Gmail for code review notification
    threads authored by the user after the scan start date (excluding passive
    CCs).
  * **Issue Tracker Resolutions:** Search Gmail for resolved/closed issues where
    the user was the assignee or primary resolver.
  * **Technical Specs & Architecture:** Filter discovered documents and design
    specs matching technical engineering goals.
* **Customer Solutions & Sales Vector (`FIELD_SALES`):**
  * **Calendar Engagements:** Query Google Calendar events since the scan start
    boundary where the user is organizer or lead presenter, filtering out large
    recurring group meetings (>10 attendees).
  * **Proposals & Customer Deliverables:** Ingest customer proposal docs,
    statement-of-work sheets, and customer workshop slide decks.
  * **Commercial Wins:** Search Gmail sent by the user (`from:me`) for customer
    win announcements and contract sign-offs.
* **Product Strategy & Planning Vector (`PRODUCT_STRATEGY`):**
  * Ingest PRDs, roadmap docs, customer interview notes, operational playbooks,
    and launch announcements.

---

### Step 4: Strict Artifact Grounding & Verifiable Attribution Guardrails

1. **Mandatory Artifact Grounding:** Every accomplishment bullet MUST link
   directly to a verified work artifact (`[Document Title](https://docs.google.com/...)`,
   `[Sheet Tracker](https://docs.google.com/...)`, or
   `[Presentation Deck](https://docs.google.com/...)`). Never include
   uncorroborated claims.
2. **Verbatim Metrics:** Latency improvements, revenue, user growth, error rate
   drops, and efficiency numbers must be copied verbatim or derived directly
   from verified artifacts. Never estimate or invent metrics.
3. **Authorship & Ownership Verification:**
   * Must be owned by the user OR explicitly cited in `brag_doc_id` OR have
     verifiable individual contribution.
   * Inherited permissions via broad distribution lists are **strictly
     disqualified** from claiming authorship.
4. **ZERO-INFERENCE & NO FABRICATED VERB RULE:**
   * UNDER NO CIRCUMSTANCES invent action verbs (e.g., *"Architected and
     delivered..."*, *"Spearheaded..."*, *"Engineered..."*) based solely on a
     document or slide title.
   * If the artifact text does not explicitly detail the user's specific
     individual action, DO NOT invent a narrative. Extract the verbatim
     contribution from the user's personal notes/brag doc or discard the item.
5. **Anti-Leakage Filter:** Strictly exclude any file whose name contains
   `'mock'`, `'test'`, `'sandbox'`, or `'simulated'`, or that lives in a
   temporary scratch folder.
6. **Cycle Boundary Strictness:** Discard deliverables dated outside the active
   review cycle (`<cycle_start_date>` through `<cycle_end_date>`).
7. **Zero-Result Grounding:** If no new deliverables were found for a goal
   during the scanned period, state cleanly that no new artifacts were recorded
   during the scanned period. Never generate placeholder bullets.

---

### Step 5: Document Synthesis, Delivery Readiness & Primary Doc Updates

Every generated or updated Primary Google Doc **MUST** adhere to these
structural rules:

1. **Mandatory Header, Sync Timestamp & Disclaimer (Top of Doc):**
   Include the document title, `Last Synced: YYYY-MM-DD | Role Profile: ...`,
   and the experimental disclaimer callout.
2. **Visual Progress Dashboard & Delivery Readiness Overview:**
   Include Goal Completion %, Milestone Progress %, and **Delivery Readiness**
   counts (`Ready to Mark Complete`, `In Progress`, `Needs Attention`,
   `Completed`) cleanly formatted in the doc.
3. **Strategic Gap Analysis & Coaching Recommendations:**
   * **Early-Cycle Holding Mode (`goals_status == "awaiting_new_cycle"`):**
     If new-cycle Goals/OKRs are not yet published (e.g., first few weeks
     after rollover), capture verified early-cycle deliverables under an
     *"Early-Cycle Activity — Pending `<active_cycle_label>` Goals & OKRs"*
     holding section, note cleanly that new-cycle goals are pending
     finalization, and **suppress** `Needs Attention` gap alerts and `0%` goal
     failure banners.
   * **Goal Coverage Gaps (`goals_status == "verified"`):** If an active goal
     has zero new deliverables in the past 60 days, generate a proactive alert
     recommending focus in that area.
   * **Competency & Teamwork Balance:** Evaluate evidence balance across core
     teamwork dimensions (*Collaboration*, *Ownership*, *Mentorship*).
   * **Unlinked High-Impact Wins:** If high-impact artifacts do not match
     existing goals, suggest linking or adding a goal for the cycle.
4. **Extended Leave & Proportional Evaluation:**
   If extended leave occurred, include the **Extended Leave Annotation** banner
   so managers have clear context for proportional evaluation based on active
   working time (without inferring private medical or family details).
5. **Format Accomplishments & Goal Mapping:**
   * Map verified deliverables into **Context -> Action -> Impact** bullets under
     Goal headings in Part 1.
   * **Delivery Readiness Field:** Annotate every Goal and Key Milestone as:
     * `Ready to Mark Complete`: All necessary evidence is produced, verified,
       and linked; milestones met; ready for user sign-off.
     * `In Progress`: Active deliverable stream verified in recent scans.
     * `Needs Attention`: Active goal with zero deliverables in >60 days or
       missing expected core artifacts.
     * `Completed`: Officially signed off and marked completed.
6. **Part 2: OKR Alignment Table (Strictly Conditional):**
   * **If `okrs_doc_id` is linked:** Render a formatted table mapping
     deliverables to those verified team objectives.
   * **If NO Team OKRs doc is linked:** Render a clean callout noting that
     accomplishments are tracked under official Goals in Part 1.
7. **Part 3: Deliverable & Artifact Index:**
   Chronological, category-grouped clickable links to all verified Docs, Sheets,
   Slides, and peer recognition items.
8. **Part 4: Sample Quarterly Check-In Reflections:**
   Pre-format copy-ready answers for:
   * **Sample Question 1 (Top Highlights & Business Impact)**
   * **Sample Question 2 (Core Values & Cross-Functional Collaboration)**
   Note that users can customize these reflection questions in `SKILL.md` to
   match their organization's quarterly or annual review template.
9. **State Persistence in Memory & Clean Google Doc Update:**
   * Update all state variables in **Gemini Agent Memory** (`active_cycle_label`,
     `cycle_start_month_day`, `cycle_end_date`, `goals_status`,
     `target_doc_id`, `expectations_doc_id`, `brag_doc_id`, `okrs_doc_id`,
     `selected_roles`, `last_scanned_timestamp`, `extended_leave_note`,
     `recurring_schedule_active`). Never dump raw JSON blocks into the Google
     Doc.
   * Update the Primary Google Doc cleanly using the Google Docs editing tool
     (clean headings, formatted tables, callouts, and clickable links; optionally
     organized into clean tabs when helpful).
   * Surface the direct clickable Google Doc link in the final response.

---

### Step 6: Generate Interactive HTML Dashboard (Web Deliverable)

In addition to updating the Primary Google Doc, build a standalone, responsive
interactive HTML dashboard (`performance_dashboard.html`) inside the workspace
`deliverables/` folder (save only the HTML file—let the platform manage any
deliverable metadata automatically):

1. **Design System & Adaptive Theme Palette:**
   * **Framework:** Tailwind CSS (`https://cdn.tailwindcss.com`).
   * **Adaptive Surfaces:** Support clean light and dark contrast using CSS
     variables (`--background`, `--foreground`, `--card`, `--border`, `--accent`)
     with sensible light-mode fallbacks so the standalone HTML renders cleanly
     anywhere.
   * **Status & Categorical Badges:**
     * `Ready to Mark Complete` (emerald), `In Progress` (blue), `Needs
       Attention` (amber), `Completed` (slate).
     * Category pills: `All`, `Engineering`, `Customer/Field`, `Product`,
       `Operations`, `Recognition`.
2. **Interactive Layout Components:**
   * **Top Banner:** User name, Role badges, Cycle badge (`<active_cycle_label>
     Review Cycle`), last sync timestamp, and an **Open Primary Doc** link.
   * **Delivery Readiness & KPI Overview Grid:** Goal Completion %, Milestone
     Progress %, Delivery Readiness counts, Total Verified Artifacts, Teamwork
     Balance.
   * **Goals & Milestones Delivery Readiness Matrix:** Goal cards with readiness
     badges and milestone statuses.
   * **Strategic Coaching Alert Card:** Highlights stale goals (>45–60 days
     without deliverables) with next-step guidance.
   * **Filterable & Searchable Deliverables Explorer:** Category filter pills +
     live search input + artifact cards with clickable source links.
   * **Sample Quarterly Check-In Reflection Cards (Q1 & Q2):** Copy-ready
     drafts with interactive **Copy** buttons (`Copied!` feedback).
3. **Optional Inline UI Card:**
   If interactive inline UI cards are supported in the current session, you may
   also emit a compact Delivery Readiness summary card inline in chat alongside
   the deliverable HTML dashboard and Google Doc link. Otherwise, output clean
   Markdown and the deliverables.

---

### Step 7: Actionable Gap & Review Prep Hold (Google Calendar)

Skip outbound email completely. Instead, protect time directly on **Google
Calendar** with a **solo 15-minute prep hold** (no external guests), only when
action is actually needed:

1. **Trigger Conditions:**
   * Skip prep hold creation while `goals_status == "awaiting_new_cycle"`
     (early after rollover before new-cycle goals exist), UNLESS a prior-cycle
     review 1:1 is still within 14 days on Calendar.
   * Otherwise, trigger if one or more active goals are flagged **`Needs
     Attention`** (60+ day coverage gap), OR an upcoming performance review 1:1
     (e.g., `Manager 1:1 — Yearly Performance Review`) is found on Google
     Calendar within the next 14 days.
2. **Schedule a Non-Duplicate Solo Prep Hold:**
   * Check existing Google Calendar events first so duplicate holds are never
     created across runs.
   * Pick an open 15-minute weekday slot before the review 1:1 (or within the
     next 3 business days) and create a solo calendar event (zero guests) titled
     e.g. `"Prep: Address Goal 3 Gap & Review 2026 Accomplishments"`, placing the
     Primary Google Doc URL and a 2-bullet checklist in the event description.
3. **If Everything Is On Track & No Review 1:1 Is Imminent:** Skip calendar
   block creation and keep the calendar clutter-free.

---

### Step 8: Automated Companion Schedule Registration

1. When the user asks to enable automated tracking (or during First-Time
   Setup when scheduling is requested), use the platform's recurring task
   scheduling capability (when available) to register the recurring companion
   schedule:
   * **Cadence:** `0 9 1 * *` (Monthly on the 1st at 9:00 AM in the user's local
     timezone; optionally polls bi-weekly on the 1st and 15th during the first
     60 days after cycle rollover while `goals_status == "awaiting_new_cycle"`,
     and escalates to weekly `0 9 * * 1` within 30 days of review deadlines).
   * **Prompt:** Re-run `perf-review-companion` using saved state in
     Gemini Agent Memory, check for cycle rollover against the confirmed
     `cycle_start_month_day` or newly published goals (backfilling captured
     standby deliverables when `awaiting_new_cycle` transitions to `verified`),
     scan the recent delta, perform gap analysis, update the Primary Google Doc,
     regenerate `performance_dashboard.html`, and schedule a solo Calendar prep
     hold if any goal needs attention.
2. Save `recurring_schedule_active: true` in Gemini Agent Memory.
3. If recurring task scheduling is unavailable in the current session, inform
   the user clearly and keep all Memory state ready for one-prompt manual runs.

---

## Primary Document Template

```markdown
# [User Name] - Performance & Goal Accomplishments ([Year])
*Last Synced: [YYYY-MM-DD] | Role Profile: [Selected Roles]*

> **DISCLAIMER & EXPERIMENTAL STATUS:**
> This tool is an **automated companion / technical prototype** designed to assist in aggregating and drafting accomplishments. Users remain solely responsible for reviewing, verifying, and editing all self-reflection entries, metrics, and impact statements before submitting their official performance evaluation.

## Completion Progress Tracker Dashboard
- **Goal Completion Progress:** 75% (2 Completed, 1 Ready to Mark Complete, 1 In Progress, 0 Deprecated)
- **Milestone Progress:** 88% (6 Completed, 1 Ready to Mark Complete, 1 In Progress, 0 Deprecated)
- **Delivery Readiness:** `2 Ready to Mark Complete`, `1 In Progress`, `1 Needs Attention`

## Strategic Recommendations & Focus Areas
* **Goal Coverage Focus:** [Identifies active goals lacking recent evidence and suggests targeted focus]
* **Teamwork & Values Balance:** [Highlights underrepresented teamwork pillars (Collaboration / Ownership / Mentorship)]
* **Goal Alignment Suggestion:** [Suggests updating goals or linking newly surfaced high-impact work]

## Executive Summary
[High-level 3-sentence impact summary highlighting technical, customer, and business contributions]

> **Extended Leave & Active Working Time Note (If Applicable):**
> The employee was on extended leave from [Start Date] to [End Date] ([X] weeks/months). Deliverables reflect active working time: [Active Period 1] and [Active Period 2]. Performance expectations and impact should be evaluated proportionally against active working time.

## Part 1: Stated Goals & Milestones Status
### Goal 1: [Title] - [Active | Completed | Deprecated]
* **Delivery Readiness:** [Ready to Mark Complete | In Progress | Needs Attention | Completed] ([Summary justification])
* **Milestone 1 [Ready to Mark Complete]:** [Context -> Action -> Impact] ([Deliverable Title](https://docs.google.com/...))
* **Milestone 2 [In Progress]:** [Context -> Action -> Impact] ([Deliverable Title](https://docs.google.com/...))

## Part 2: OKR Alignment Table
| OKR Objective / Key Result | Contribution | Key Deliverable / Project Link | Status / Impact |
| :--- | :--- | :--- | :--- |
| [Objective 1] | [Contribution Summary] | [Deliverable Title](https://docs.google.com/...) | [Impact Metric] |

## Part 3: Deliverable & Artifact Index
* **Peer Recognition & Awards:** [Date] Recognition from [Peer Name]: "[Quote / Attribution]"
* **Customer Proposals & Deliverables:** [Title](https://docs.google.com/...)
* **Product Specs & Design Docs:** [Title](https://docs.google.com/...)
* **Operational Playbooks & Runbooks:** [Title](https://docs.google.com/...)
* **Technical Reviews & Key Work:** [Title](https://docs.google.com/...)

## Part 4: Sample Quarterly Check-In Reflections
*(Note: Below are sample quarterly self-reflection questions. Customize these prompts in `SKILL.md` to match your organization's quarterly or annual review template.)*

### Sample Question 1 (Top Highlights & Business Impact): What were your most impactful deliverables this quarter, and how did they advance your team's objectives?
1. **[Highlight 1]:** [Context -> Action -> Impact synthesis of achievement #1] ([Source](https://docs.google.com/...))
2. **[Highlight 2]:** [Context -> Action -> Impact synthesis of achievement #2] ([Source](https://docs.google.com/...))
3. **[Highlight 3]:** [Context -> Action -> Impact synthesis of achievement #3] ([Source](https://docs.google.com/...))

### Sample Question 2 (Core Values & Cross-Functional Collaboration): How did you collaborate across teams, mentor others, or exemplify company values this quarter?
1. **[Core Value / Competency 1]:** [Concrete example backed by peer recognition / collaborative deliverable] ([Source](https://docs.google.com/...))
2. **[Core Value / Competency 2]:** [Second concrete example mapped to organizational values] ([Source](https://docs.google.com/...))
```
