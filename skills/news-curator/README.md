# News Curator Skill (`news-curator`)

[![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/yehancha-news-curator/badge)](https://www.skillsdirectory.com/skills/yehancha-news-curator)

An AI agent skill (`SKILL.md`) for high-signal, personalized news curation backed by a Google Sheet. Instead of static topic lists or repetitive daily summaries, it synthesizes multi-source clusters, tracks ongoing stories with **delta-only** updates, polls followed publications with **bounded source trust**, adapts to your interests using a 5-section tag-scoring engine with time decay and same-day diminishing returns, and manages recurring briefing schedules.

## Key Features

- **5-Section Tag Scoring Engine:** Scores candidate stories across `category`, `subcategory`, `topic`, `entity`, and `keyword` with automatic time decay (`Effective_Score`), a rebase-on-write rule so decayed points are never resurrected, and same-day diminishing returns.
- **Followed-Source Polling & Bounded Source Trust:** Monitor specific publications and blogs via `Followed_Sources` in two modes:
  - `Always_Surface` — Every new non-muted post goes straight to the `Full` tier.
  - `Score_Boost` — Adds a learned, non-decaying trust `Boost` (default `+1.00`, clamped to `[-1.00, +2.50]`) to the story's tag score.
  - **Suggest-Only Lifecycle:** Surfaces at most one suggestion per briefing (with a 30-day cooldown) to prune underperforming `Score_Boost` sources, downgrade noisy `Always_Surface` feeds, or follow domains appearing in 3+ distinct liked/tracked stories over the last 60 days.
- **Delta-Only Story Tracking:** Follows ongoing incidents in `Tracked_Stories` and reports *only* material new facts, numbers, rulings, or corrections—omitting the story completely when nothing changed, and flagging stories silent past `Story_Auto_Expire_Days`.
- **Threshold-Based Tiering:** No arbitrary item cap. Strong stories (and new non-muted `Always_Surface` posts) get full multi-source clusters (`Full` tier); lower-scoring items drop into a compact one-line `Also Notable` overflow list, plus configurable `Exploration` slots—and a materiality gate (`"Nothing material today."`) when nothing clears the thresholds.
- **One-Line Shorthand Feedback:** Train your feed directly in chat:
  - `+1` — Like item #1 (boosts its tags and any matching `Score_Boost` source with same-day halving)
  - `-3` / `-3 @Tag` / `- @Tag` — Dislike item #3 or penalize a specific tag (targeted dislikes leave source `Boost` unchanged)
  - `track 2` — Add item #2 to `Tracked_Stories` with a baseline (and apply a Like boost)
  - `expand 6` — Deep-dive an `Also Notable` or `Exploration` item
  - `pin <tag>` / `mute <tag>` / `drop <story>` — Override scoring or resolve tracked stories
  - `follow <source> [Always_Surface|Score_Boost]` / `unfollow <source>` — Start polling a publication or pause an active source (rejecting a suggested source marks it `Ignored`)
- **Briefing Schedule Setup & Recovery:** Set up, recreate (if deleted), or reschedule recurring personalized news briefings with automatic deduplication and a self-contained schedule query template.

## Prerequisites

- **Google Sheets access** (via Gemini's Google Workspace extension or a Google Sheets MCP server)
- **Web Search** enabled in your agent runtime
- A Google Sheet named **`News Curator Ledger`** with 5 tabs (see [Ledger Setup](#1-create-the-news-curator-ledger-sheet))

## Setup

### 1. Create the `News Curator Ledger` Sheet

Create a Google Sheet named `News Curator Ledger` with the following five tabs and column headers:

| Tab | Required Columns |
| :--- | :--- |
| **`Tag_Scores`** | `Tag`, `Section`, `Raw_Score`, `Last_Updated`, `Effective_Score`, `Override`, `Notes` |
| **`Tracked_Stories`** | `Story_ID`, `Headline`, `Status`, `Known_Baseline`, `Last_Updated`, `Auto_Expire_Date`, `Sources_Seen` |
| **`Briefing_Log`** | `Item_ID`, `Date`, `Tier`, `Headline`, `Tags_JSON`, `Candidate_Score`, `Reaction`, `Source_URLs` |
| **`Followed_Sources`** | `Source_Name`, `Domain_or_URL`, `Mode`, `Boost`, `Status`, `Last_Post_Seen`, `Last_Checked`, `Last_Suggested`, `Health_Flag` |
| **`Config`** | `Key`, `Value`, `Description` |

**Recommended `Config` defaults:**

- `Full_Tier_Min_Score`: `2.0`
- `Overflow_Tier_Min_Score`: `0.5`
- `Weekly_Decay_Multiplier`: `0.95`
- `Same_Day_Boost_Decay`: `0.5`
- `Dismiss_Penalty`: `-0.1`
- `Category_Dislike_Penalty`: `-0.25`
- `Specific_Dislike_Penalty`: `-1.0`
- `Source_Default_Boost`: `1.0`
- `Source_Boost_Min`: `-1.0`
- `Source_Boost_Max`: `2.5`
- `Source_Like_Delta`: `0.25`
- `Source_Dislike_Delta`: `-0.25`
- `Source_Dismiss_Delta`: `-0.05`
- `Exploration_Slots`: `1`
- `Story_Auto_Expire_Days`: `14`

**`Effective_Score` formula (Column E, Row 2 of `Tag_Scores`):**

```excel
=IF(F2="Pin", 5, IF(F2="Mute", -999, C2 * (Config!$B$4 ^ ((TODAY() - D2) / 7))))
```

*(Adjust `Config!$B$4` to match the cell holding `Weekly_Decay_Multiplier`.)*

**`Health_Flag` formula (Column I, Row 2 of `Followed_Sources`):**

```excel
=IF(OR(E2<>"Active", B2=""), "", LET(
  neg, COUNTIFS(Briefing_Log!$H:$H, "*"&B2&"*", Briefing_Log!$B:$B, ">="&(TODAY()-30), Briefing_Log!$G:$G, "Dislike")
     + COUNTIFS(Briefing_Log!$H:$H, "*"&B2&"*", Briefing_Log!$B:$B, ">="&(TODAY()-30), Briefing_Log!$G:$G, "Dismiss"),
  pos, COUNTIFS(Briefing_Log!$H:$H, "*"&B2&"*", Briefing_Log!$B:$B, ">="&(TODAY()-30), Briefing_Log!$G:$G, "Like")
     + COUNTIFS(Briefing_Log!$H:$H, "*"&B2&"*", Briefing_Log!$B:$B, ">="&(TODAY()-30), Briefing_Log!$G:$G, "Track"),
  minBoost, VLOOKUP("Source_Boost_Min", Config!$A:$B, 2, FALSE),
  IF(C2="Score_Boost", IF(OR(D2<=minBoost, AND(neg>=3, pos=0)), "Prune?", ""),
  IF(C2="Always_Surface", IF(AND(neg>=3, pos=0), "Downgrade/Prune?", ""), ""))
))
```

*(Flags active `Score_Boost` sources at `Source_Boost_Min` or with 3+ `Dislike`/`Dismiss` and 0 `Like`/`Track` in 30 days as `"Prune?"`, and active `Always_Surface` sources with 3+ `Dislike`/`Dismiss` and 0 `Like`/`Track` in 30 days as `"Downgrade/Prune?"` without flagging quiet/dormant blogs.)*

Copy your spreadsheet ID from the URL (`https://docs.google.com/spreadsheets/d/<SPREADSHEET_ID>/edit`) and replace `<YOUR_SPREADSHEET_ID>` in `SKILL.md` (both in the header and in Workflow 3's schedule template—or omit it to let the agent locate `News Curator Ledger` by name).

## 2. Install the Skill

### Option A: Gemini App (Web / Chrome)

1. Download [`news-curator.zip`](https://github.com/yehancha/personal-agent-skills/releases/download/v1.1.0/news-curator.zip) from the [`v1.1.0` release](https://github.com/yehancha/personal-agent-skills/releases/tag/v1.1.0) (or download `SKILL.md` from this folder if you want to replace `<YOUR_SPREADSHEET_ID>` with your Sheet ID first).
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
- `"- @Hype"`
- `"expand 7"`
- `"mute Celebrity Gossip"`
- `"follow simonwillison.net Always_Surface"` / `"unfollow example.com"`
- `"Check my tracked stories for any new developments."`
- `"Set up my daily personalized news briefing around 7:30 AM."`

## License

MIT
