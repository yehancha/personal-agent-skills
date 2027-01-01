# Personal Agent Skills

A curated collection of portable AI agent skills for personal, day-to-day workflows, built on the open `SKILL.md` specification. Compatible with **Gemini App** (Web / Chrome), **Antigravity**, **Gemini CLI**, **Cursor**, **Claude Code**, and other `SKILL.md`-compatible agents.

## Available Skills

| Skill | Description | Prerequisites | Security |
| :--- | :--- | :--- | :--- |
| **[`news-curator`](./skills/news-curator/)** | High-signal personalized news briefings with multi-source synthesis, delta-only story tracking, followed-source polling with bounded source trust, a 5-section tag-scoring engine with time decay, and recurring schedule management. | Google Sheets + Web Search | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/yehancha-news-curator/badge)](https://www.skillsdirectory.com/skills/yehancha-news-curator) |
| **[`gtd-todoist-system`](./skills/gtd-todoist-system/)** | Strict Getting Things Done (GTD) operator for Todoist: Inbox Zero clarifying, 4-tier Someday/Maybe with age caps, Four-Criteria task selection, 5-layer trip stacking, Weekly Reviews, and Natural Planning Model (NPM). | Todoist MCP / Integration *(Optional: Google Calendar)* | [![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/yehancha-gtd-todoist-system/badge)](https://www.skillsdirectory.com/skills/yehancha-gtd-todoist-system) |

## Quick Install

### Option A: Gemini App (Web / Chrome)

1. Download the pre-packaged `.zip` for the skill you want from the [`v1.1.0` release](https://github.com/yehancha/personal-agent-skills/releases/tag/v1.1.0):
   - [`news-curator.zip`](https://github.com/yehancha/personal-agent-skills/releases/download/v1.1.0/news-curator.zip)
   - [`gtd-todoist-system.zip`](https://github.com/yehancha/personal-agent-skills/releases/download/v1.1.0/gtd-todoist-system.zip)

   *(Alternatively, open the skill's folder under `skills/` and download its `SKILL.md` directly.)*
2. In Gemini on the web, go to **Customize > Skills > Upload skill** (or open `chrome://skills` in Chrome) and upload the file.
3. Follow the skill's `README.md` to connect its required tools or templates.

### Option B: Antigravity / Gemini CLI / Compatible Agents

Install all skills (or select specific ones) via the open skills registry:

```bash
npx skills add yehancha/personal-agent-skills
```

Or install a single skill by cloning it into your local skills directory:

```bash
git clone https://github.com/yehancha/personal-agent-skills.git
cp -r personal-agent-skills/skills/<skill-name> ~/.gemini/antigravity/skills/
```

## Repository Structure

```text
.
├── README.md
├── LICENSE
└── skills/
    ├── news-curator/
    │   ├── SKILL.md
    │   └── README.md
    └── gtd-todoist-system/
        ├── SKILL.md
        └── README.md
```

## Contributing & Feedback

Issues, improvements, and PRs are welcome. If you adapt a skill for another tool stack (e.g., Notion, Linear, Obsidian), feel free to open a PR or share a link in Discussions.

## License

MIT — see [LICENSE](./LICENSE) for details.
