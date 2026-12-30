# GTD Todoist System Skill (`gtd-todoist-system`)

[![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/yehancha-gtd-todoist-system/badge)](https://www.skillsdirectory.com/skills/yehancha-gtd-todoist-system)

An AI agent skill (`SKILL.md`) that turns your assistant into a strict, faithful **Getting Things Done (GTD)** operator for Todoist. It enforces Inbox Zero clarifying, workstream-level `@Next` hygiene, a 4-tier Someday/Maybe bench with age caps, Four-Criteria task selection, 5-layer trip stacking, and the 5-step Natural Planning Model (NPM).

## Key Features

- **Strict GTD Clarifying & Inbox Zero:** Evaluates inbox items through the official GTD decision tree, dispatches `< 2m` tasks on the spot, and asks for clarification instead of guessing on cryptic captures.
- **Post-Inbox Integrity Audits:** Automatically flags stalled projects missing `@Next`, lingering `< 2m` tasks on runway lists, and stuck items—suggesting concrete physical next actions (`verb + object`).
- **4-Tier Someday/Maybe with Age Caps:** Separates a **Paused Bench** (2-week cap) from **Weekly** (4-week cap), **Monthly** (12-month cap), and **Yearly** incubation lists while preserving `@Next` labels and whole-project integrity on moves.
- **Context-Aware Engage & Transitions:** Filters your `Action ★` view strictly by Context → Time → Energy → Payoff, with guardrails for *"before a meeting"* boundaries, *"riding warm context"* after finishing a task, and **5-Layer Trip Stacking**.
- **3-Phase Weekly Review:** Runs *Get Clear → Get Current → Get Creative*, including Momentum vs. Rotation recommendations grounded in recent 7-day completions and upcoming Calendar events.
- **Natural Planning Model (NPM):** Guides complex projects from Purpose & Principles through Outcome Visioning, Brainstorming, Organizing, and Todoist task creation.

## Prerequisites

- A **Todoist** account connected via the official Todoist MCP server or Gemini's Todoist integration.
- *(Optional)* **Google Calendar** access for 3–4 week hard-landscape checks during Weekly Reviews.

## Setup

### 1. Prepare Your Todoist Structure

The skill resolves project, section, and filter IDs dynamically by name. Set up the following structure in Todoist:

**Projects & Sections**

- `Projects`
  - Section: `📌 Active Projects` *(parent outcome tasks with subtasks)*
  - Section: `⚡ Single Actions` *(standalone `@Next` tasks and `@WaitingFor` items)*
- `ReadReview` *(category parent tasks prefixed with `* `, e.g., `* Podcasts`, `* Other Articles/Sites` → `* Check on laptop` / `* Check on mobile`)*
- `Recurring` *(habits, `Inbox to 0`, weekly review triggers)*
- `Ticklers` *(100% standalone date-triggered reminders)*
- `Someday/Maybe` *(Paused Bench)*
  - `Weekly - Someday/Maybe`
  - `Monthly - Someday/Maybe`
  - `Yearly - Someday/Maybe`
- `More`
  - `Reference` *(non-actionable lists: `To Buy`, `Books to buy`, etc.)*
  - `Shared` *(collaborative projects, excluded from personal GTD audits)*

**Labels**

Create these 8 pure GTD labels:
`Next`, `WaitingFor`, `Tickler`, `Laptop`, `Phone`, `Home`, `Errand`, `Agenda`

**Saved Filters**

- **`Action ★`**

  ```text
  (today | overdue) & !recurring, (today | overdue) & recurring & !@Tickler, (##Projects & @Next & @Laptop), (##Projects & @Next & @Home), (##Projects & @Next & @Phone), (##Projects & @Next & @Errand), (##Projects & @Next & @Agenda), (##Projects & @Next & !@Laptop & !@Home & !@Phone & !@Errand & !@Agenda), (today | overdue) & recurring & @Tickler, (##Projects & @WaitingFor), (##ReadReview & @Next & @Laptop), (##ReadReview & @Next & @Phone), (##ReadReview & @Next & !@Laptop & !@Phone)
  ```

- **`Phone`**

  ```text
  (today | overdue), (##Projects & @Next), @Phone, @Agenda, @Errand, @WaitingFor
  ```

## 2. Install the Skill

### Option A: Gemini App (Web / Chrome)

1. Download [`gtd-todoist-system.zip`](https://github.com/yehancha/personal-agent-skills/releases/download/v1.0.0/gtd-todoist-system.zip) from the [`v1.0.0` release](https://github.com/yehancha/personal-agent-skills/releases/tag/v1.0.0) (or download `SKILL.md` from this folder).
2. In Gemini on the web, go to **Customize > Skills > Upload skill** (or open `chrome://skills` in Chrome) and upload the `.zip` or `SKILL.md` file.
3. Connect your Todoist MCP server / integration (and optionally Google Calendar).

### Option B: Antigravity / Gemini CLI / Compatible Agents

Install directly via the open skills registry:

```bash
npx skills add yehancha/personal-agent-skills
```

Or clone manually into your local skills directory:

```bash
git clone https://github.com/yehancha/personal-agent-skills.git
cp -r personal-agent-skills/skills/gtd-todoist-system ~/.gemini/antigravity/skills/
```

Connect the official Todoist MCP Server in your agent's MCP configuration so the skill can read, audit, and update your projects, tasks, and filters.

## Example Prompts

- **Inbox Zero:** `"Let's process my Todoist inbox."`
- **Quick Engage (Shorthand):** `"15m, tired, phone"` or `"1h, fresh, laptop"`
- **Before/After Transitions:** `"I have 20m before my 3pm meeting"` / `"I just finished drafting the API spec, still have medium energy"`
- **Meeting Prep:** `"I'm about to hop on a call with Alex — pull my agenda and waiting-for items."`
- **Trip Stacking:** `"Going downtown tomorrow to get my phone repaired. Stack my trip."`
- **Weekly Review:** `"Let's run my Weekly Review."`
- **Project Planning:** `"Help me plan my home office renovation using the Natural Planning Model."`

## License

MIT
