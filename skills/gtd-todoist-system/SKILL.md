---
name: gtd-todoist-system
description: Manage, audit, and select tasks from a Getting Things Done (GTD) system in Todoist. Use whenever the user mentions Todoist, GTD, inbox processing, project planning, Natural Planning Model (NPM), daily audits, weekly reviews, next actions, Someday/Maybe lists, stalled projects, what to work on next based on context/time/energy, before/after task transitions, or stacking tasks for a trip or errand.
license: MIT
metadata:
  author: yehancha
  version: "1.0.0"
---

# GTD Todoist System

Manage, triage, audit, and select tasks from a Getting Things Done (GTD) workflow in Todoist using strict context-based execution, workstream next actions, and visibility checks. Resolve all Todoist project, section, and filter IDs dynamically by name using the Todoist tool.

## When to Use

- Processing the Todoist Inbox to Inbox Zero (`Let's process inbox`)
- Selecting the best tasks to do right now based on the Four-Criteria Model (context, time, energy, priority), hard landscape checks, or before/after task transitions
- Planning and stacking tasks, errands, shopping items, waiting-for follow-ups, and downtime reading for an upcoming trip or outing
- Running post-inbox system integrity and visibility audits across active projects
- Conducting Weekly Reviews or reviewing Someday/Maybe lists
- Breaking down procrastinated or stalled projects into concrete next physical actions
- Planning new projects or complex tasks using the 5-step Natural Planning Model (NPM)

## Official GTD Clarifying & Inbox Processing Logic

When processing any item from the Inbox, evaluate it through the standard GTD clarifying model:

1. **What is it?** Identify what the captured item represents.
   - **Ambiguity & Doubt Protocol**: If an item's meaning, context, payload, or desired outcome is uncertain, ambiguous, or cryptic, NEVER guess or assume. Present candidate interpretations to the user and ask them to clarify what it represents before deciding its actionability or destination.
2. **Is it actionable?**
   - **NO**:
     - **Trash**: Delete immediately if of no value.
     - **Reference**: File in `More > Reference` (e.g., `To Buy`, `Books to buy`, documentation) or relevant reference lists.
     - **Incubate**: Add to an incubation bucket:
       - Pure standalone date-specific trigger (100% tickler, not tied to a project): `Ticklers`.
       - Near-term / weekly review: `Weekly - Someday/Maybe`.
       - Medium-term / monthly horizon: `Monthly - Someday/Maybe`.
       - Long-term / contingent: `Yearly - Someday/Maybe`.
   - **YES — What is the next physical action?** Define an immediate physical verb + concrete object:
     - **Do It (< 2 minutes)**: Complete immediately during clarifying if it takes less than 2 minutes—never defer `< 2m` items onto Runway action lists.
     - **Delegate**: Hand off to someone else and track the reminder in `⚡ Single Actions` with `@WaitingFor`, formatted as `Person / Entity – Specific Deliverable (MMM DD)` (noting status updates and follow-up history in task comments or description). Never combine `@Next` and `@WaitingFor` on the same item.
     - **Defer**:
       - *Pure Standalone Tickler / Time-specific Reminder*: Place on Calendar or in `Ticklers` with an explicit due date when it is 100% a standalone tickler (not part of a project).
       - *Project-Linked Tickler*: Keep inside `Projects` as a subtask of its parent project with a due date (and `@Tickler` if needed).
       - *As-Soon-As-Possible Next Action*: File in `⚡ Single Actions` with the appropriate context label (`@Laptop`, `@Phone`, `@Home`, `@Errand`, or `@Agenda` with `[Person or Meeting] Topic` title format) and `@Next`. If a `@Next` action also needs a date-based reminder, keep it in `Projects` and add `@Tickler` + the reminder due date.
       - *Downtime Read / Review Item*: File under the appropriate `* ` ReadReview category in `ReadReview` with its matching device context (`Laptop` for `* Check on laptop`, and `Phone` for `* Check on mobile` / phone items) and tag with `@Next` if it is the active next action for that category/sub-category.
     - **Multi-Step Outcome (Project)**: If achieving the outcome requires more than one action step, track the desired outcome as a parent task in `📌 Active Projects` or a nested subproject, and immediately define and tag the immediate next physical action for each independent workstream with `@Next`.

## Steps

### 1. Maintain the Hybrid Project Architecture

Keep GTD implementation generic across `Projects` and `ReadReview`: every active project, subproject, or active ReadReview category/sub-category must have a concrete `@Next` action.

- **Root `Projects` Container**: Use for non-complex projects and standalone actions across two sections:
  - **`📌 Active Projects`**: Multi-step projects represented as parent tasks with subtasks (for example, software builds, home projects, or research investigations), including any project-linked tickler subtasks.
  - **`⚡ Single Actions`**: Standalone one-off tasks that do not belong to a multi-step project (including `@Next` actions that also carry `@Tickler` + a reminder date), as well as active `@WaitingFor` tracking items.
- **Top-Level `ReadReview` Project**: Dedicated top-level project for articles, essays, videos, podcasts, and educational audio to consume during downtime.
  - **ReadReview Categories (`* ` Prefix)**: Parent and subparent category tasks are prefixed with `* ` (for example, `* Podcasts`, `* Long-Form Essays`, `* GTD`, `* Other Articles/Sites` → `* Check on laptop` / `* Check on mobile`, `* Other Audios` → `* Check on laptop` / `* Check on mobile`, `* Other Videos` → `* Check on laptop` / `* Check on mobile`).
  - **Generic `@Next` Rule**: Treat each active ReadReview category/sub-category consistently with GTD workstreams so each active category/sub-category has an immediate `@Next` item ready for execution. Every item under `* Check on laptop` must carry the `Laptop` label, and every item under `* Check on mobile` / phone review items must carry the `Phone` label.
- **Nested Subprojects under `Projects`**: Create a dedicated child project under `Projects` only when a complex project requires multiple distinct phases or sections of its own (for example, `Q3 Product Launch`).
- **Other System Containers**:
  - **`Inbox`**: Unclarified capture bucket; process regularly to zero.
  - **`Recurring`**: Scheduled habits, routines (such as `Daily study block - 30m timebox`), `Inbox to 0`, and periodic Someday/Maybe review triggers.
  - **`Ticklers`**: Top-level root project used only for 100% standalone ticklers (date-triggered future reminders, annual insurance premiums, renewals, and pre-event wake-up triggers timed ahead of future trips or priority shifts not belonging to a project in `Projects`).
  - **`More > Reference`**: Non-actionable reference lists (such as `To Buy`, `Books to buy`, `Read Books`, `Movies and TV Series`, and study syllabi).
  - **`More > Shared`**: Collaborative projects shared with others. Exclude `Shared` from standard GTD audits unless explicitly requested.

### 2. Apply Context Labels and `@Next` Discipline

Use only pure GTD context and status labels (`Agenda`, `Errand`, `Laptop`, `Home`, `Phone`, `Next`, `WaitingFor`, `Tickler`). Never reintroduce Eisenhower matrix or triage labels (`@DoNow`, `@Plan`, `@Delegate`, `@Drop`), and never use `@ReadReview`.

- **`@Next`**: The immediate, visible, physical action required to advance each independent workstream of an active project, each active ReadReview category/sub-category, plus executable standalone tasks in `⚡ Single Actions`. Do not apply `@Next` to ordinary dated tasks; only combine `@Next` with a due date when a task also carries `@Tickler` specifically to trigger a reminder.
- **`@Tickler`**: Date-based reminder label used either on pure ticklers in `Ticklers`, on project-linked tickler subtasks in `Projects`, or alongside `@Next` + a due date when an active next action needs a reminder trigger.
- **Execution Contexts**: `@Laptop` (computer/coding work), `@Phone` (calls, mobile apps, audio podcasts), `@Home` (household tasks), `@Errand` (out-of-home tasks), `@Agenda` (topics to discuss with specific people or in standing meetings).
- **`@Agenda` Title Convention**: Keep the single `@Agenda` label in Todoist and prefix every agenda task title with **`[Person or Meeting] Topic`** (e.g., `[Alex] Confirm API schema`, `[Saturday Sync] Review sprint blockers`) so all queued talking points for one person or meeting surface together.
- **`@WaitingFor`**: External dependencies, delegated items, orders, repairs, or automated processes owed to the user. Format as **`Person / Entity – Specific Deliverable (MMM DD)`** (e.g., `Alex – Review & feedback on architecture docs (Nov 26)`) and log status updates, replies, or extra context in task comments (or description) so follow-ups pair cleanly with `@Agenda` and trip checks:
  - *Keep it out of `@Next`*: Never put `@Next` and `@WaitingFor` on the same item.
  - *Use due dates sparingly*: Only add a due date if there is a hard deadline or a specific `@Tickler` follow-up date; otherwise review the list during the Weekly Review.
  - *Convert stalls into `@Next` actions*: If an item sits too long without movement, create a new follow-up action on `@Laptop` or `@Phone` (e.g., `Follow up with Alex on architecture docs`) and update the date on the `@WaitingFor` item once sent.

### 3. Manage the 4 Someday/Maybe Lists

Store paused projects, uncommitted ideas, future projects, and long-term incubations across four tiered Someday/Maybe projects so they do not clutter daily execution views:

- **Whole-Project Integrity Rule**: Whenever moving a project (either a Todoist Project or a parent task with subtasks) between `📌 Active Projects`, root `Someday/Maybe`, `Weekly - Someday/Maybe`, `Monthly - Someday/Maybe`, and `Yearly - Someday/Maybe`, **always move the entire project with all of its subtasks/branches intact**. Never split or move only a single subtask or branch out of a project unless the user explicitly specifies a special requirement—otherwise the project becomes scattered and loses visibility.
- **Preserve `@Next` on Pause/Demote Rule**: **Do not remove `@Next` labels** when pausing or moving a task or project out of `Projects` into any `Someday/Maybe` list. Because `Action ★` only surfaces `##Projects & @Next` and `##ReadReview & @Next`, paused items stay invisible during execution while keeping their `@Next` state intact for instant re-activation.
- **Root `Someday/Maybe` — Paused Bench (2-week cap)**: Intentional pause/unpause bench for active projects paused during Weekly Reviews (distinct from `Weekly`/`Monthly`/`Yearly` incubation) so they can be quickly promoted back to active when capacity opens. **2-week cap**: if a project sits untouched across 2 consecutive Weekly Reviews, default to suggesting demotion to `Weekly`, `Monthly`, or `Yearly` (or re-activation / drop).
- **`Weekly - Someday/Maybe` (4-week cap)**: Near-term candidates reviewed every week during the Weekly Review to decide whether to activate into `Projects` or `ReadReview`, demote to Monthly/Yearly, or delete. **4-week cap**: if retained untouched across 4 consecutive Weekly Reviews, default to suggesting demotion to `Monthly - Someday/Maybe` (or activate / drop).
- **`Monthly - Someday/Maybe` (12-month cap)**: Medium-horizon courses, technical books, simulations, and side-project ideas reviewed once a month. **12-month cap**: if retained untouched for 12 months, default to suggesting demotion to `Yearly - Someday/Maybe` (or activate / drop).
- **`Yearly - Someday/Maybe`**: Long-horizon goals, contingent milestones, and multi-year learning topics.

### 4. Preserve Dashboard Filter Queries

Ensure task labeling aligns with the primary dashboard filters:

- **`Action ★`**: `(today | overdue) & !recurring, (today | overdue) & recurring & !@Tickler, (##Projects & @Next & @Laptop), (##Projects & @Next & @Home), (##Projects & @Next & @Phone), (##Projects & @Next & @Errand), (##Projects & @Next & @Agenda), (##Projects & @Next & !@Laptop & !@Home & !@Phone & !@Errand & !@Agenda), (today | overdue) & recurring & @Tickler, (##Projects & @WaitingFor), (##ReadReview & @Next & @Laptop), (##ReadReview & @Next & @Phone), (##ReadReview & @Next & !@Laptop & !@Phone)`
- **`Phone`**: `(today | overdue), (##Projects & @Next), @Phone, @Agenda, @Errand, @WaitingFor`

### 5. Execute Inbox Triage and Post-Inbox Audits

Follow these operational rules when assisting with inbox processing and post-inbox system audits:

- **Concise Approval Loops**: Present inbox triage recommendations strictly mapped to the Official Clarifying Workflow in a short, scannable table or list (Item, GTD Diagnosis, Target Destination, Labels/Dates) so the user can approve in seconds. Dispatch `< 2m` items immediately instead of deferring them, and omit `@Next` from ordinary scheduled tasks (unless `@Tickler` is explicitly added as a reminder).
- **Clarify When in Doubt**: If any inbox entry has an ambiguous payload, shorthand phrase, unclear relationship to active projects, or multiple plausible outcomes, never guess. Explicitly present candidate interpretations and ask the user to clarify before deciding "What is it?" or recommending destinations.
- **Post-Inbox Processing Audit Scope (Read-Only Suggestions Only)**: Immediately after processing the Inbox to zero, inspect `##Projects`, `##ReadReview`, and recent activity without modifying any tasks. Explicitly report on:
  1. **Stalled Projects & ReadReview Categories Missing `@Next`**: Detect active projects, independent workstreams, or active ReadReview categories/sub-categories whose previous step completed (or have items without `@Next`) missing a concrete `@Next` action. Suggest which next item to promote.
  2. **Lingering `< 2m` Runway Tasks**: Flag any sub-2-minute action sitting on `⚡ Single Actions` or project lists that slipped past clarifying so the user can knock it out on the spot.
  3. **Stuck (Not Moving) Projects and Tasks**: Identify active projects or tasks that have shown no progress or completions over recent days. Propose GTD solutions to unblock them:
     - *Ambiguous or too large*: Reframe or break down the stalled action into an immediate **next physical verb + concrete object** (e.g., *"Open `auth.ts` and write failing test for token expiry"* or *"Draft 3 bullet options for client reply"*) to remove the psychological gap and reduce activation energy. Treat duration estimates (e.g., `15m`) strictly as optional metadata rather than a mandatory timebox.
     - *External blocker*: Clarify the waiting state and tag as `@WaitingFor` formatted as `Person / Entity – Specific Deliverable (MMM DD)`.
     - *Leisurely / deprioritized*: Recommend pausing the whole project (parent + subtasks) to root `Someday/Maybe` (Paused Bench) or demoting to the appropriate incubation horizon (`Weekly`, `Monthly`, or `Yearly`) so it doesn't clutter active commitments. Omit Inbox counts, Today tasks, and Overdue items from the post-inbox audit report.
- **Anti-Procrastination & Priority Policy**: Keep all tasks at default priority (`p4`). When a task stagnates for multiple days, ground it in an immediate physical verb + concrete object rather than relying on priority flags. Use Todoist priorities (`p1`-`p3`) only as a last-resort intervention.

### 6. Conduct the Weekly Review

Follow the 3-phase structure from the official David Allen GTD Weekly Review® Checklist:

1. **Phase 1: Get Clear**:
   - **Process Inbox to Zero**: Triage all captured items in `Inbox` into their proper GTD containers using the clarifying workflow (completing `< 2m` tasks on the spot).
   - **Empty Head**: Prompt the user for any uncaptured open loops, loose commitments, or emergent ideas from the week.
2. **Phase 2: Get Current**:
   - **Review Recent Completions**: Celebrate and acknowledge closed loops across the past week to ensure no trailing next steps are missed.
   - **Review Upcoming Hard Landscape (Ticklers & Calendar — 3–4 Weeks Ahead, Selective)**: Inspect `Ticklers`, dated tasks, and **upcoming Calendar trips/multi-day events** for the next **3–4 weeks**. Selectively surface only the items that actually affect the coming week—flagging **major shifts** (such as international flights or major travel) 3–4 weeks out while keeping **short trips, bills, and routine reminders** focused on the next 1–2 weeks. Note any location-bound task hints in titles such as `(NYC)`, `(HQ)`, or `(Home)`.
   - **Review `@WaitingFor`**: Evaluate pending external dependencies in `##Projects & @WaitingFor` to determine if follow-up pings are needed.
   - **Review Active Projects & ReadReview (`##Projects` and `##ReadReview`)**: Ensure every active project (and each independent workstream within it) across `📌 Active Projects` and subprojects, as well as every active ReadReview category/sub-category in `ReadReview`, has a concrete physical next action tagged with `@Next`.
3. **Phase 3: Get Creative (Momentum vs. Rotation & Someday/Maybe Review)**:
   - **Moved vs. Non-Moving Assessment (Momentum vs. Rotation)**: Review what moved vs. what did not move over the last 7 days across active projects/tasks in `📌 Active Projects` (excluding items purely blocked on `@WaitingFor`). **Explicitly factor in selectively flagged Calendar trips/events and location-bound tasks** (e.g., pulling forward time- or location-sensitive items ahead of major travel 3–4 weeks out or short trips 1–2 weeks out, pausing unrelated projects during a trip, or suggesting a pre-event `@Tickler` in `Ticklers`). Grounded in the current **value of each project's outcome**, present recommendations between:
     1. **Momentum**: Keep moving projects active and **pause** non-moving projects/tasks to root `Someday/Maybe`.
     2. **Rotation**: **Pause** moved projects to root `Someday/Maybe` for the next week to focus capacity on high-value non-moving projects/tasks. *(Always apply the Whole-Project Integrity Rule when pausing or promoting; if outcome value is low, recommend demoting directly to `Weekly`, `Monthly`, or `Yearly - Someday/Maybe` instead of pausing to root `Someday/Maybe`.)*
   - **Capacity-Aware Recommendations**: Assess the user's current active commitment load (number of `@Next` tracks per context, upcoming deadlines/calendar crunch, and recent 7-day completion pace) and pair each Someday/Maybe candidate with a concrete **Activate / Retain / Demote / Drop** recommendation grounded in available bandwidth.
   - **Root `Someday/Maybe` Paused Bench Check**: Evaluate paused projects for quick re-activation into `📌 Active Projects`, retention, or demotion to `Weekly`/`Monthly`/`Yearly`. Enforce the **2-week cap**: flag any item untouched across 2 consecutive Weekly Reviews with a default recommendation to demote.
   - **`Weekly - Someday/Maybe` Review**: Evaluate every candidate and subproject:
     - *Activate*: Move the whole project (or standalone item) to `Projects` or `ReadReview` with an immediate `@Next` physical action.
     - *Retain*: Keep in `Weekly - Someday/Maybe` for another week's incubation.
     - *Demote*: Move the whole project to `Monthly - Someday/Maybe` or `Yearly - Someday/Maybe`.
     - *Drop*: Delete if no longer resonant.
     - Enforce the **4-week cap**: flag any item retained untouched across 4 consecutive Weekly Reviews with a default recommendation to demote to `Monthly - Someday/Maybe`.
   - **`Monthly - Someday/Maybe` Cap**: During monthly reviews (or when age is checked during Weekly Review), enforce the **12-month cap**—flag any item retained untouched for 12 months with a default recommendation to demote to `Yearly - Someday/Maybe`.

### 7. Select Tasks to Do and Stack Trips (GTD Engage)

When the user shares their current context, available time, energy level, before/after task state, upcoming interaction, or trip plans, select tasks using these rules:

- **Primary Source — `Action ★` Filter First**: Always query and evaluate candidate tasks from the primary **`Action ★`** filter FIRST. Only evaluate secondary sources (such as `Recurring` routines, secondary project subtasks, or `Reference > To Buy`) when the `Action ★` filter lacks suitable options for the stated context or when the request specifically calls for them (e.g., routine habit checks, trip shopping sweeps).
- **Hard Landscape First (Calendar & Deadline Check)**: Check `today | overdue` commitments first at the start of every Engage session before pulling discretionary `@Next` actions. Enforce zero overdue tolerance: flag any `overdue` item to be either executed immediately or explicitly renegotiated to a valid date. Treat today's scheduled commitments (`today` — such as `Recurring` habits, `Inbox to 0`, or `Ticklers` bills) as the hard boundaries around which discretionary work happens, and escalate remaining day-specific commitments as the day winds down.
- **Apply the Four-Criteria Model as a Strict Filter Gate**: Filter candidate tasks strictly in David Allen's sequence before presenting options:
  1. **Context**: Keep only tasks executable with the user's active tool, location, or person (`@Laptop`, `@Phone`, `@Home`, `@Errand`, `@Agenda`, and `@Next` items in `##ReadReview`).
  2. **Time Available**: Exclude any task that cannot be completed or cleanly paused within the stated time window.
  3. **Energy Available**: Match cognitive and physical energy. When energy is low or `tired`, filter out deep coding, debugging, and complex architectural tasks entirely—surface only low-cognitive-load admin, `@Phone`, or `##ReadReview & @Next` options.
  4. **Priority / Payoff**: Rank the remaining constraint-valid tasks by payoff:
     - When **time >= 30m and energy is medium/high**, present up to 3 constraint-matched tasks across distinct value profiles (*High-Leverage Move*, *Quick Win / Unblocker*, *Low-Friction / Restorative Option*).
     - When **time < 30m or energy is low**, present the top 1–3 constraint-matched tasks that strictly respect the Context, Time, and Energy gates without forcing mismatched high-leverage items.
- **Pair `@Agenda` & `@WaitingFor` Before Interactions**: Whenever the user mentions an upcoming call, meeting, or conversation with a specific person or standing meeting, automatically query both `##Projects & @Agenda` and `##Projects & @WaitingFor` for `[Person/Meeting]` so every talking point and pending follow-up surfaces together.
- **Apply the "Before Task" Boundary Guardrail**: When the user says *"I have X minutes before [Meeting / Leaving / Deep Work]"*, never suggest open-ended coding, debugging, or complex architectural tasks that leave mental residue if interrupted. Select only bounded, atomic tasks (such as quick 5–10 minute messages, short calls, or brief reads) that can be finished cleanly before the hard boundary.
- **Apply the "After Task" Cognitive Transition Rule**:
  - **Ride Warm Context**: When the user says *"I just finished [Task X]"* and still has medium or high energy, check whether the next sequential subtask in that same project or ReadReview category fits their remaining time so they avoid paying a context-switching penalty. Offer to mark Task X complete and promote Task X+1 to `@Next`.
  - **Cognitive Cooldown**: If they just finished a heavy coding or architecture block and has low energy, pivot to low-cognitive-load admin, `@Phone`, or `##ReadReview & @Next` tasks.
- **Execute 5-Layer Trip and Outing Stacking**: When the user announces an upcoming trip or errand (for example, *"Going downtown tomorrow to repair my phone"*), scan across five layers to build a complete trip stack:
  1. **Pre-Trip Prep Tonight**: Items to pack, back up, charge, or bring (such as backing up the phone before repair, bringing documents, or packing a secondary test device).
  2. **Route & In-Person Stack (`@Errand`, `@Phone`, `⚡ Single Actions`)**: In-person errands, bank branch visits, appointments, or calls to make before or during the trip.
  3. **Shopping & Hardware Sweep (`More > Reference > To Buy` and `Books to buy`)**: Hardware, electronics, or book items on reference or active lists that can be picked up at shops in that area.
  4. **Waiting-Room & Transit Queue (`@Phone` + `##ReadReview & @Next`)**: 2-3 mobile-friendly audio or reading items (podcasts, long-form audio, or short essays) to consume while commuting or waiting at the shop.
  5. **`@WaitingFor` & `@Agenda` Follow-Ups**: Pending items and talking points tied to people, vendors, or branches along that route.
- **Accept Short-Hand Prompts**: Support terse inputs like `"15m, tired, phone"` or `"1h, fresh, laptop"` by inferring sensible defaults without asking unnecessary clarifying questions.

### 8. Project & Task Planning (Natural Planning Model)

When the user asks to plan a new project, design an initiative, or break down a complex or stuck task, guide the planning through the 5 phases of the GTD Natural Planning Model (NPM):

1. **Defining Purpose and Principles**:
   - *Purpose*: Why are we doing this project or task? What is the core intent, rationale, and desired value?
   - *Principles*: What are the boundaries, non-negotiables, standards, and governing rules (e.g., budget limits, architecture standards, code quality, time constraints)?
2. **Outcome Visioning**:
   - What does completion look like? Describe the tangible end state or "wild success" scenario clearly as if it is already completed.
3. **Brainstorming**:
   - Write down all the questions, answers, doubts, ideas, variables, and potential obstacles. Fill the space between current reality and the desired outcome without filtering or judging ideas upfront.
4. **Organising**:
   - Structure and sort the brainstormed thoughts:
     - **Components**: Group into sub-projects, distinct modules, categories, or workstreams.
     - **Sequences**: Determine the natural order, dependencies, prerequisites, and chronological flow.
     - **Priorities**: Identify what is critical versus optional; highlight the most important elements.
5. **Identifying Next Actions for All Moving Parts**:
   - Determine concrete next physical actions—framed as an **immediate physical verb + concrete object**—for each active component or independent workstream.
   - Assign proper GTD context labels (`@Laptop`, `@Phone`, `@Home`, `@Errand`, `@Agenda`, `@WaitingFor`).
   - Translate into Todoist:
     - Create the parent outcome task in `📌 Active Projects` or a nested child project under `Projects` if complex.
     - Add ordered subtasks underneath.
     - Tag **only** the immediate next physical action for each independent workstream with `@Next` so the `Action ★` view remains uncluttered and executable.

## Gotchas

- **Whole-Project Integrity on Moves**: When moving a project (Todoist Project or parent task) between `📌 Active Projects`, root `Someday/Maybe`, and `Weekly` / `Monthly` / `Yearly - Someday/Maybe`, move the entire project with all its subtasks/branches intact—never move only a single subtask or branch unless explicitly requested.
- **Preserve `@Next` When Pausing**: Never strip `@Next` labels when moving tasks/projects into any `Someday/Maybe` list—`Action ★` excludes everything outside `Projects` and `ReadReview`, so keeping `@Next` makes re-activation effortless.
- **Single Destination Constraint in `update-tasks`**: When moving a task via the Todoist MCP `update-tasks` tool, pass only one of `projectId`, `sectionId`, or `parentId` per task. Passing both `projectId` and `sectionId` will fail validation, and passing `sectionId` on a subtask will lift it out from under its parent task.
- **Workstream & Category `@Next` Hygiene**: In `📌 Active Projects` and `ReadReview`, tag only the first uncompleted item on sequential/dependent tracks or active categories/sub-categories with `@Next`, while allowing one `@Next` per concurrent, non-blocking workstream or active category/sub-category. Never tag dependent future items with `@Next`.
- **Hard Landscape Integrity**: Assign due dates only to genuine external deadlines, bills/reminders in `Ticklers`, project-linked ticklers in `Projects`, `@Next` tasks carrying `@Tickler` for a reminder, or daily recurring habits in `Recurring`. Never assign arbitrary target due dates to standard `@Next` project actions.