# News Curator Skill (`news-curator`)

[![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/yehancha-news-curator/badge)](https://www.skillsdirectory.com/skills/yehancha-news-curator)

An AI agent skill (`SKILL.md`) for high-signal, personalized news curation backed by a Google Sheet. Instead of static topic lists or repetitive daily summaries, it synthesizes multi-source clusters, tracks ongoing stories with **delta-only** updates, and adapts to your interests using a 5-section tag-scoring engine with time decay and same-day diminishing returns.

## Key Features

- **5-Section Tag Scoring Engine:** Scores candidate stories across `category`, `subcategory`, `topic`, `entity`, and `keyword` with automatic time decay (`Effective_Score`) and a rebase-on-write rule so decayed points are never resurrected.
- **Delta-Only Story Tracking:** Follows ongoing incidents in `Tracked_Stories` and reports *only* material new facts, numbers, or rulings—omitting the story completely when nothing changed.
- **Threshold-Based Tiering:** No arbitrary 5-item cap. Strong stories get full multi-source clusters (`Full` tier); lower-scoring items drop into a compact one-line `Also Notable` overflow list, plus configurable `Exploration` slots.
- **One-Line Shorthand Feedback:** Train your feed directly in chat:
  - `+1` — Like item #1 (boosts its tags with same-day halving to prevent echo chambers)
  - `-3` / `-3 @Tag` — Dislike item #3 or penalize a specific tag
  - `track 2` — Add item #2 to `Tracked_Stories` with a baseline
  - `expand 6` — Deep-dive an `Also Notable` or `Exploration` item
  - `pin <tag>` / `mute <tag>` / `drop <story>` — Override scoring or resolve tracked stories

## Prerequisites

- **Google Sheets access** (via Gemini's Google Workspace extension or a Google Sheets MCP server)
- **Web Search** enabled in your agent runtime
- A Google Sheet named **`News Curator Ledger`** with 4 tabs (see [Ledger Setup](#1-create-the-news-curator-ledger-sheet))

## Setup

### 1. Create the `News Curator Ledger` Sheet

Create a Google Sheet named `News Curator Ledger` with the following four tabs and column headers:

| Tab | Required Columns |
| :--- | :--- |
| **`Tag_Scores`** | `Tag`, `Section`, `Raw_Score`, `Last_Updated`, `Effective_Score`, `Override`, `Notes` |
| **`Tracked_Stories`** | `Story_ID`, `Headline`, `Status`, `Known_Baseline`, `Last_Updated`, `Auto_Expire_Date`, `Sources_Seen` |
| **`Briefing_Log`** | `Item_ID`, `Date`, `Tier`, `Headline`, `Tags_JSON`, `Candidate_Score`, `Reaction`, `Source_URLs` |
| **`Config`** | `Key`, `Value`, `Description` |

**Recommended `Config` defaults:**

- `Full_Tier_Min_Score`: `2.0`
- `Overflow_Tier_Min_Score`: `0.5`
- `Weekly_Decay_Multiplier`: `0.95`
- `Same_Day_Boost_Decay`: `0.5`
- `Dismiss_Penalty`: `-0.1`
- `Category_Dislike_Penalty`: `-0.25`
- `Specific_Dislike_Penalty`: `-1.0`
- `Exploration_Slots`: `1`
- `Story_Auto_Expire_Days`: `14`

**`Effective_Score` formula (Row 2 of `Tag_Scores`):**

```excel
=IF(F2="Pin", 5, IF(F2="Mute", -999, C2 * (Config!$B$4 ^ ((TODAY() - D2) / 7))))
```

*(Adjust `Config!$B$4` to match the cell holding `Weekly_Decay_Multiplier`.)*

Copy your spreadsheet ID from the URL (`https://docs.google.com/spreadsheets/d/<SPREADSHEET_ID>/edit`) and replace `<YOUR_SPREADSHEET_ID>` in `SKILL.md` (or leave it out to let the agent locate `News Curator Ledger` by name).

## 2. Install the Skill

### Option A: Gemini App (Web / Chrome)

1. Download [`news-curator.zip`](https://github.com/yehancha/personal-agent-skills/releases/download/v1.0.0/news-curator.zip) from the [`v1.0.0` release](https://github.com/yehancha/personal-agent-skills/releases/tag/v1.0.0) (or download `SKILL.md` from this folder if you want to replace `<YOUR_SPREADSHEET_ID>` with your Sheet ID first).
2. In Gemini on the web, go to **Customize > Skills > Upload skill** (or open `chrome://skills` in Chrome) and upload the `.zip` or `SKILL.md` file.
3. Ensure Google Workspace is enabled in your Gemini Apps/Extensions settings.

### Option B: Antigravity / Gemini CLI / Compatible Agents

Install directly via the open skills registry:

```bash
npx skills add yehancha/personal-agent-skills
```

Or clone manually into your local skills directory:

```bash
git clone https://github.com/yehancha/personal-agent-skills.git
cp -r personal-agent-skills/skills/news-curator ~/.gemini/antigravity/skills/
```

Ensure your agent has a Google Sheets MCP server (with read/write access) and Web Search configured.

## Example Prompts

- `"Run my daily news briefing."`
- `"+1 +4 -2 @Crypto track 3"`
- `"expand 7"`
- `"mute Celebrity Gossip"`
- `"Check my tracked stories for any new developments."`

## License

MIT
