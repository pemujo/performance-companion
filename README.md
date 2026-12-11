# Performance Review Companion (Demo created for Advent of Agents)

### *Always-On Performance Review Companion for [Gemini Agent](https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent)*

> [!IMPORTANT] **DEMO ONLY: NOT AN OFFICIALLY SUPPORTED GOOGLE PRODUCT** \
> This package is a technical demonstration and reference blueprint developed to
> illustrate agentic workflow patterns in **[Gemini Agent](https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent)**. This is **not an
> officially supported Google product**, nor is it an official human resources
> or performance evaluation system.
>
> This software is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR
> CONDITIONS OF ANY KIND. Users remain solely responsible for reviewing,
> verifying, and editing all self-reflection entries, metrics, and claims before
> submitting their official performance evaluation in their organization's
> review system.

---

## Always-On Companion vs. One-Off Prompts

Most AI assistants are ephemeral and turn-based: you ask a question, they
answer in ten seconds, and their session context vanishes.

**Performance Review Companion is fundamentally different: it is an always-on
companion that tracks your work across a multi-month and annual horizon.**

Dimension               | Standard One-Off Prompt / Chatbot    | Always-On Companion (Performance Review)
:---------------------- | :----------------------------------- | :-----------------------------------------
**Time Horizon**        | Minutes (single prompt/turn)         | **Months to an entire calendar year** (full review cycle)
**Execution Model**     | Interactive prompt -> response -> idle | **Autonomous background schedule** (`0 9 1 * *`) without manual prompting
**State Lifespan**      | Ephemeral (lost when context resets) | **Cross-session persistence** (Persisted natively in Gemini Agent Memory)
**Processing Paradigm** | Stateless point-in-time computation  | **Incremental delta tracking** (`last_scanned_timestamp` -> present)
**Strategic Reasoning** | Point-in-time summarization          | **Longitudinal gap analysis & Delivery Readiness tracking**
**Output Delivery**     | Chat message only                    | **Multi-channel outputs** (Primary Google Doc, Interactive HTML Dashboard, Calendar prep holds)

---

## Target Application & Platform Capabilities

This skill is designed to showcase the autonomous companion capabilities of
**Gemini Agent**:

1. **Native Google Workspace Integration:** Connects directly to **Google
   Drive, Google Docs, Google Sheets, Google Slides, Gmail, and Google
   Calendar** without custom ETL pipelines, external databases, or data
   migration.
2. **Persistent Memory & Recurring Schedules:** Saves your role profile, linked
   document IDs, and last scan timestamp in **Gemini Agent Memory** so repeat
   runs require zero setup questions, paired with a monthly recurring schedule
   (`0 9 1 * *`).
3. **Cloud Execution & Enterprise Data Protection (EDP):** Runs inside isolated
   Google Cloud sandboxes so scheduled passes can run without keeping a local
   laptop awake, with enterprise data governance and human-in-the-loop (HITL)
   safeguards.

---

## How This Companion Transforms Performance Reviews

* **Continuous Monthly Tracking vs. Point-in-Time Scrambles:** Logs
  accomplishments month-by-month (`0 9 1 * *`) so wins throughout the year are
  preserved effortlessly.
* **Strategic Gap Analysis & Delivery Readiness Coaching:** Evaluates goal
  coverage, flags 60+ day coverage gaps, and marks milestones as **`Ready to
  Mark Complete`**, **`In Progress`**, **`Needs Attention`**, or
  **`Completed`**.
* **Zero Custom Engineering:** Operates entirely through Google Workspace tools,
  Gemini Agent Memory, and reusable `SKILL.md` instructions.
* **Tailored for Diverse & Hybrid Roles:** Supports **Engineering & Technical**,
  **Customer Solutions & Sales**, and **Product Strategy & Planning** vectors.
* **4-Pillar Holistic Ingestion:** Combines Official Goals + Team OKRs +
  Personal Brag Docs + everyday Workspace activity and peer recognition.
* **Sample Quarterly Check-In Reflections (Customizable):** Pre-formats answers
  for sample reflection prompts (Top Highlights & Business Impact, Core Values &
  Cross-Functional Collaboration).
* **Proportional Impact Support:** Annotates declared extended leave periods so
  expectations are evaluated proportionally against active working time.

---

## Key Features

* **Setup-Once Memory Routing (First-Time Setup -> Resuming Runs):**
  * **First-Time Setup:** Silently discovers candidate Goal/Brag docs in
    Drive, presents **one** consolidated setup card, and saves state to Memory.
  * **Resuming Runs:** Restores state from Memory and runs the incremental
    delta scan with **zero setup questions**.
* **Strict Artifact Grounding & Anti-Fabrication Guardrails:** Every bullet must
  link to a verified Workspace artifact (`[Title](URL)`), copy metrics
  verbatim, avoid invented action verbs, and exclude `mock`/`test`/`sandbox`
  files.
* **Interactive HTML Dashboard (`deliverables/performance_dashboard.html`):**
  Responsive Tailwind dashboard with Delivery Readiness badges, category filter
  pills, search bar, and one-click copy buttons for reflection drafts.
* **Actionable Calendar Prep Holds:** Automatically schedules a non-duplicate
  15-minute solo Calendar prep block (linking back to your Primary Google Doc)
  only when a goal hits `Needs Attention` or an upcoming review 1:1 is on your
  Calendar.
* **Configurable Cycle Rollover & Early-Cycle Holding Mode:** Validates your
  company's review cycle start/rollover date (default Jan 1, or custom dates
  such as Apr 1 or Jul 1) during initial setup, freezes the prior cycle's
  Primary Doc cleanly on rollover, and captures early-cycle work in standby
  without false alerts until new-cycle Goals or OKRs are published.

---

## Architecture Overview

![Performance Review Companion Architecture & Workflow](generic_flow_diagram.jpg)

![Performance Review Process Comparison](comparison_visual.jpg)

---

## Setup in Gemini Agent

> **Prerequisites:** Uploading or creating custom skills requires an eligible
> Gemini Agent plan
> with **Skills** and **Connectors** enabled by your administrator.
> For company-wide rollouts, a Gemini admin can tailor `SKILL.md` once and
> publish it through admin-approved skill sharing so everyone, including
> Frontline users who cannot upload custom skills directly, can run it.

### Option 1: Upload `SKILL.md` or ZIP via the Skills UI (Recommended)

1. Open **Gemini Agent** on the web and navigate to **Customize > Skills**.
2. Click **Add skill > Upload skill** (or **Upload skill**).
3. Drag or browse for **`SKILL.md`** directly, or upload a **`.zip` archive**
   containing `SKILL.md` in the root directory.
4. Preview the skill file tree and click **Import** (Gemini turns imported skills
   on by default).
5. Navigate to **Customize > Connectors**, click **Connect** to authorize your
   Google Workspace connectors (**Google Drive**, **Gmail**, **Google
   Calendar**, etc.), and verify they are enabled in your task under **Add to
   this task > Connectors**.

### Option 2: Create Manually via the Skill Builder

1. Navigate to **Customize > Skills**, click **Add skill > Create skill**.
2. Enter the name (`perf-review-companion`), description, and copy the Markdown
   instructions (below the YAML `---` frontmatter) from `SKILL.md` into
   **Instructions**, then click **Create** / **Save**.

### Invoking the Skill

Once enabled, trigger the skill in any chat by typing **`/perf-review-companion`**,
asking Gemini directly to run it, or starting a natural-language performance
review prompt (automatic triggering).

> **Demo Staging Tip:** Because the skill's anti-leakage filter excludes files
> named `mock`, `test`, `sandbox`, or `simulated`, give all staged sample
> Drive docs realistic titles (e.g., `2026 Official Goals & Expectations`,
> `2026 Running Brag Doc`).

---

## Example Prompts to Trigger the Companion

* **Primary Setup Trigger:** *"Set up my monthly performance review companion.
  Here is the link to my official goals document: [paste Google Doc URL]."*
* **Natural Language Triggers:**
  * *"I need to work on my performance review."*
  * *"Update my accomplishments for this month and schedule my monthly review
    updates."*
  * *"Track my deliverables and prepare my self-review."*
  * *"Run review companion and summarize my top highlights for this quarter."*

---

## Supported Scenarios & Guardrails

The skill instructions are structured and tested around these core scenarios:
* Role parity across **Engineering & Technical**, **Customer Solutions & Sales**,
  and **Product Strategy & Planning**
* Verified clickable artifact links and verbatim metrics (`mock`, `test`,
  `sandbox`, and `simulated` files strictly excluded)
* Delivery Readiness classification (`Ready to Mark Complete`, `In Progress`,
  `Needs Attention`, `Completed`)
* Extended leave proportional evaluation banners (explicitly declared dates only)
* Strict Google Workspace boundaries (never fabricates data from unconnected
  external systems)

---

## File Structure

```text
performance_companion/
├── SKILL.md                  # Reusable Gemini Agent Web skill instructions
├── README.md                 # Documentation, architecture, and setup guide
├── generic_flow_diagram.jpg  # End-to-end architecture and workflow diagram
└── comparison_visual.jpg     # Before-and-after review cycle comparison visual
```

---

## License & Terms of Use

Copyright 2026 Google LLC

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    https://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND. See the License for the specific
language governing permissions and limitations under the License.

This package is shared for educational and demonstration purposes only and is
not an officially supported Google product.
