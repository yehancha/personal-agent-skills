---
name: news-curator
description: Personalized news curation, multi-source synthesis, delta-only story tracking, followed-source polling, tag-based preference learning, and briefing schedule setup/recovery backed by a News Curator Ledger Google Sheet. Use when running daily or on-demand news briefings, processing user news feedback (+N, -N, track N, expand N, mute, pin, follow, unfollow), adding or checking tracked stories, tuning news curator preferences, or setting up, recreating, or rescheduling the recurring news briefing.
license: MIT
metadata:
  author: yehancha
  version: "1.1.0"
---

# News Curator

Curate high-signal, personalized news briefings backed by a `News Curator Ledger` Google Sheet (`spreadsheet_id`: `<YOUR_SPREADSHEET_ID>`, or locate the sheet named `News Curator Ledger` in Google Drive). Synthesize multi-source clusters, track ongoing incidents with delta-only updates, poll followed publications, and learn preferences through a structured 5-section tag-scoring engine plus bounded source trust.

## When to Use

- Running a scheduled or on-demand personalized news briefing.
- Processing user feedback on a briefing (e.g., `+1`, `-3`, `-3 @Tag`, `- @Tag`, `track 2`, `expand 6`, `mute <tag>`, `pin <tag>`, `drop <story>`, `follow <source>`, `unfollow <source>`).
- Adding, inspecting, or resolving ongoing incidents in `Tracked_Stories` or publications in `Followed_Sources`.
- Auditing or tuning scoring weights, thresholds, or decay parameters in `Config` or `Tag_Scores`.
- Setting up, recreating (if deleted), or rescheduling the recurring personalized news briefing.

## Ledger Schema (`News Curator Ledger`)

Always read the `News Curator Ledger` spreadsheet before curating or applying feedback:

- `Tag_Scores`: `Tag`, `Section` (`category`, `subcategory`, `topic`, `entity`, `keyword`), `Raw_Score`, `Last_Updated`, `Effective_Score` (formula-driven decay), `Override` (`Pin`, `Mute`, or blank), `Notes`.
- `Tracked_Stories`: `Story_ID`, `Headline`, `Status` (`Active`, `Monitoring`, `Resolved`), `Known_Baseline`, `Last_Updated`, `Auto_Expire_Date`, `Sources_Seen`.
- `Briefing_Log`: `Item_ID`, `Date`, `Tier` (`Tracked_Delta`, `Full`, `Also Notable`, `Exploration`), `Headline`, `Tags_JSON`, `Candidate_Score`, `Reaction` (`Pending`, `Like`, `Dislike`, `Dismiss`, `Track`), `Source_URLs`.
- `Followed_Sources`: `Source_Name`, `Domain_or_URL`, `Mode` (`Always_Surface`, `Score_Boost`), `Boost` (bounded learned trust for `Score_Boost` sources; `0.00` for `Always_Surface`), `Status` (`Active`, `Paused`, `Suggested`, `Ignored`), `Last_Post_Seen`, `Last_Checked`, `Last_Suggested` (date of last prune/downgrade or add suggestion for 30-day cooldown), `Health_Flag` (formula-driven `"Prune?"` / `"Downgrade/Prune?"` flag from `Briefing_Log` + `Config`).
- `Config`: Tunable thresholds, decay multipliers, same-day boost decay, penalties, source-boost deltas and clamp bounds, exploration slots, and auto-expire days.

## Rebase-on-Write Scoring Rule

Whenever modifying an existing tag's `Raw_Score` (for Like, Dislike, Track, or implicit Dismiss), bank all prior decay before applying `delta` so resetting `Last_Updated` to today never resurrects decayed points:

- If `Override` is blank: set `Raw_Score = Effective_Score + delta` and `Last_Updated = today`.
- If `Override` is `Pin` or `Mute`: do not rebase from the override value (`5.0` or `-999`); instead decay `Raw_Score` using the `Config` weekly multiplier for days elapsed since `Last_Updated`, add `delta`, and set `Last_Updated = today`.

## Bounded Source Trust Rule (`Followed_Sources`)

For `Score_Boost` sources (`Status = Active`):

- Default initial `Boost` is `Source_Default_Boost` (`+1.00`), with no time decay, clamped strictly to `[Source_Boost_Min, Source_Boost_Max]` (`[-1.00, +2.50]`).
- When scoring a candidate post from a `Score_Boost` source, add its current `Boost` to the sum of matching tag `Effective_Score` values (`Mute` tags still drop the item immediately).
- When updating `Boost` on feedback:
  - **Like / Track (`+N`, `track N`)**: add `Source_Like_Delta * (Same_Day_Boost_Decay ^ priorSourceLikesToday)` (`+0.25`, `+0.13`, `+0.06`, ...).
  - **Full Dislike (`-N`)**: add `Source_Dislike_Delta * (Same_Day_Boost_Decay ^ priorSourceDislikesToday)` (`-0.25`, `-0.13`, `-0.06`, ...).
  - **Mixed same-day Like + Dislike on the same source**: each uses its own same-day counter so `+0.25` and `-0.25` net to `0.00` on the source while the 5-section topic tags absorb the split.
  - **Targeted Dislike (`-N @Tag` or `- @Tag`)**: `0` change to source `Boost`.
  - **Implicit Dismiss**: add `Source_Dismiss_Delta` (`-0.05`) for un-reacted `Full`-tier items from a `Score_Boost` source.
- `Always_Surface` sources are binary (`Active` / `Paused`) and never use `Boost` learning; any new post published since `Last_Post_Seen` surfaces directly in `Full` tier (unless blocked by a `Mute` tag).

## Source Suggestion Triggers (Suggest-Only)

Never auto-add, auto-downgrade, or auto-remove sources. During a briefing, check for at most **one** suggestion (tucked as a single line right above the shorthand legend), respecting a **30-day cooldown** via `Last_Suggested`:

1. **Prune `Score_Boost` source**: Any `Active` `Score_Boost` row with `Health_Flag = "Prune?"` (hit `Source_Boost_Min` or 3+ `Dislike`/`Dismiss` with 0 `Like`/`Track` in 30 days) → suggest `unfollow <source>` and set `Last_Suggested = today`.
2. **Downgrade/Prune `Always_Surface` source**: Any `Active` `Always_Surface` row with `Health_Flag = "Downgrade/Prune?"` (3+ `Dislike`/`Dismiss` with 0 `Like`/`Track` in 30 days; never flag quiet/dormant blogs) → suggest switching to `Score_Boost` or `unfollow <source>` and set `Last_Suggested = today`.
3. **Discover new source**: Scan the last 60 days of `Briefing_Log` for any domain **not** already in `Followed_Sources` (skipping `Active`, `Paused`, `Ignored`, or `Suggested` within 30 days, and excluding generic wire/aggregator domains) that appears in **3+ distinct `Like`/`Track` items**. Suggest `follow <domain> Score_Boost` and record it in `Followed_Sources` with `Status = Suggested`, `Mode = Score_Boost`, `Boost = 1.00`, `Last_Suggested = today` (copying the `Health_Flag` formula into Column I).

## Workflow 1: Running a Briefing

1. **Load state and settle implicit dismissals**: Read `Tag_Scores`, `Tracked_Stories`, `Followed_Sources`, `Config`, and the most recent 60 days of `Briefing_Log` (using the last 14 days for deduplication and 60 days for source-discovery checks). For any `Full`-tier items from the previous briefing still marked `Pending` (no user reaction), apply `Dismiss_Penalty` (`-0.1`) to every existing tag in their `Tags_JSON` using the Rebase-on-Write rule, apply `Source_Dismiss_Delta` (`-0.05`, clamped) if the item's `Source_URLs` matches an active `Score_Boost` source in `Followed_Sources`, update `Last_Updated`, and mark `Reaction` as `Dismiss`. Do not penalize `Also Notable` or `Exploration` items that went un-reacted.

2. **Check `Tracked_Stories` (delta-only)**: For each `Active` or `Monitoring` story, search for new developments since `Last_Updated`. Compare strictly against `Known_Baseline`:
   - If no material new facts, numbers, rulings, or corrections occurred, omit the story completely.
   - If a material update or correction occurred, prepare a concise **Delta Only** bullet stating only what changed (never retell the backstory), then append the new fact to `Known_Baseline`, update `Last_Updated`, `Auto_Expire_Date`, and `Sources_Seen`.
   - If a story has been silent past `Story_Auto_Expire_Days`, note it briefly at the bottom and ask whether to mark it `Resolved`.

3. **Poll `Followed_Sources` and discover new stories**:
   - Check every `Active` entry in `Followed_Sources` (e.g., via targeted `site:<domain>` searches) for new posts published since `Last_Post_Seen` (or within the past 48 hours if `Last_Post_Seen` is blank). Update `Last_Checked` to today and `Last_Post_Seen` whenever a new post is found. Never poll `Paused`, `Suggested`, or `Ignored` rows.
   - Search for high-signal news from the past 24–48 hours aligned with top positive `Effective_Score` tags in `Tag_Scores`, plus `Exploration_Slots` (default 1) adjacent/wildcard stories for discovery. Exclude stories already covered in recent `Briefing_Log` entries unless there is a major new development.

4. **Extract structured tags and score candidates**: For each candidate story cluster, generate a tight 5-section tag JSON reusing existing `Tag_Scores` names whenever possible (cap at 1–2 `categories`, 1–2 `subcategories`, 2–3 `topics`, key `entities`, and 2–3 `keywords`). Compute `Candidate_Score` by summing the `Effective_Score` of matching tags from `Tag_Scores` plus `Boost` if it comes from a `Score_Boost` source. Immediately drop any story matching a `Mute` tag or having a negative `Candidate_Score`.

5. **Apply threshold-based tiering (no hard item cap)**:
   - **Full Tier**: Every story with `Candidate_Score >= Full_Tier_Min_Score` (plus any new non-muted post from an `Always_Surface` source) gets a full synthesized cluster (clear headline, 2–4 factual bullets merging multiple sources, a `Divergence` line only if credible sources disagree, epistemic tag such as `Verified` / `Developing` / `Correction` / `Analysis`, and 1–2 primary source links). Do not drop a strong 6th or 7th story just to hit a fixed cap.
   - **Also Notable (Overflow Tier)**: Remaining stories with `Overflow_Tier_Min_Score <= Candidate_Score < Full_Tier_Min_Score` appear as a compact one-line list at the bottom with headline, tags, and 1 primary link so nothing interesting is lost.
   - **Materiality gate**: If there are zero tracked-story deltas, zero `Always_Surface` new posts, and zero stories clearing `Overflow_Tier_Min_Score`, output a single line: "Nothing material today."

6. **Log and deliver**: Append all surfaced items (`Tracked_Delta`, `Full`, `Also Notable`, and `Exploration`) to `Briefing_Log` with sequential `Item_ID`s (e.g., `YYYY-MM-DD-1`), `Tags_JSON`, `Candidate_Score`, `Reaction = Pending`, and `Source_URLs`. Number items `#1, #2, ...` cleanly in chat, append at most 1 source suggestion line if triggered (updating `Last_Suggested` in `Followed_Sources`), and include a 1-line shorthand legend at the bottom (`+N like | -N dislike | -N @Tag | track N | expand N | mute <tag> | pin <tag> | follow <source> | unfollow <source>`).

## Workflow 2: Processing User Feedback

Parse shorthand or natural-language replies against the latest `Briefing_Log` entries and update the Sheet atomically (always applying Rebase-on-Write to existing tags and Bounded Source Trust to matching `Score_Boost` sources):

- **Idempotency & reaction flips**: Always check `Briefing_Log.Reaction` before modifying `Tag_Scores` or `Followed_Sources`. If the target `Item_ID` already has the same reaction, skip scoring and inform the user it was already recorded. If the user flips a reaction (e.g., `Like` to `Dislike`), reverse both the prior tag deltas and any prior source `Boost` delta before applying the new reaction.
- **Like (`+N`) with same-day diminishing returns**: For each non-empty tag section in item `N`'s `Tags_JSON`, compute the base boost `1 / sectionTagCount`. Count `priorBoostsToday` (other items dated today marked `Like` or `Track` that boosted that tag), then apply `(1 / sectionTagCount) * (Same_Day_Boost_Decay ^ priorBoostsToday)`. If item `N`'s `Source_URLs` matches an active `Score_Boost` source, also update its `Boost` using `Source_Like_Delta * (Same_Day_Boost_Decay ^ priorSourceLikesToday)` clamped to `[Source_Boost_Min, Source_Boost_Max]`. Add new rows with the `Effective_Score` formula if a tag is new, set `Last_Updated` to today, and mark `Reaction = Like`.
- **Dislike (`-N`)**: Apply `Category_Dislike_Penalty` (`-0.25`) to `categories` and `Specific_Dislike_Penalty` (`-1.0`) to `subcategories`, `topics`, `entities`, and `keywords`. If item `N`'s `Source_URLs` matches an active `Score_Boost` source, also apply `Source_Dislike_Delta * (Same_Day_Boost_Decay ^ priorSourceDislikesToday)` clamped to `[Source_Boost_Min, Source_Boost_Max]`. Set `Last_Updated` to today and `Reaction = Dislike`.
- **Targeted Dislike (`-N @Tag` or `- @Tag`)**: Apply `-1.0` only to the specified tag (with zero change to any source's `Boost`).
- **Track (`track N` or `track <topic>`)**: Add a row to `Tracked_Stories` with `Status = Active`, a crisp 2–3 bullet `Known_Baseline` of facts already briefed, today's `Last_Updated`, and `Auto_Expire_Date` = today + `Story_Auto_Expire_Days`. Also apply a Like boost (tags + matching `Score_Boost` source, subject to idempotency, rebase-on-write, and same-day halving) and mark `Reaction = Track`.
- **Expand (`expand N`)**: Fetch additional primary sources for an `Also Notable` or `Exploration` item and deliver a full multi-source synthesis in chat without penalizing other overflow items.
- **Mute / Pin (`mute <tag>`, `pin <tag>`)**: Set `Override` to `Mute` or `Pin` in `Tag_Scores` (creating the row if needed).
- **Drop (`drop <story>`)**: Set `Status = Resolved` in `Tracked_Stories`.
- **Follow / Unfollow / Reject suggestion (`follow <source> [Always_Surface|Score_Boost]`, `unfollow <source>`)**: Add a row to `Followed_Sources` (defaulting to `Score_Boost` with `Boost = Source_Default_Boost` unless `Always_Surface` is specified, copying the `Health_Flag` formula into Column I)—or flip an existing `Suggested`/`Paused` row to `Status = Active`. On `unfollow`, set `Status = Paused`. If the user explicitly rejects a `Suggested` source, set `Status = Ignored` so it is never suggested again.

## Workflow 3: Recreating or Updating the Briefing Schedule

Use this workflow whenever the user asks to recreate a deleted briefing schedule or change its frequency/time:

1. **Deduplicate first**: List existing scheduled actions before creating a new one. If an active or paused personalized news briefing schedule already exists, update (and resume, if paused) that schedule instead of creating a duplicate.
2. **Apply user cadence & time**: Use the exact frequency and local time requested by the user (defaulting to daily around 7:30 AM local time, `30 7 * * *`, if unspecified). Always describe scheduled times as approximate (e.g., "around 7:30 AM").
3. **Set title & self-contained query**:
   - **Title**: `Deliver daily personalized news briefing` (adjust the cadence word if non-daily, e.g., `Deliver weekly personalized news briefing`).
   - **Lookback window**: Match the chosen cadence (e.g., past 24–48 hours for daily; past 7 days for weekly).
   - **Query template** (adapt cadence/lookback to match the user's frequency):
     ```text
     Run my <cadence> personalized news briefing using @news-curator.

     1. Read my "News Curator Ledger" Google Sheet (ID: <YOUR_SPREADSHEET_ID>) across Tag_Scores, Tracked_Stories, Briefing_Log, Config, and Followed_Sources.
     2. Apply implicit dismissal penalties from Config to any un-reacted Full-tier items from the previous briefing and update Tag_Scores, Followed_Sources (applying Source_Dismiss_Delta to matching Score_Boost sources, clamped to Source_Boost_Min..Source_Boost_Max), and Briefing_Log accordingly.
     3. Check every Active and Monitoring entry in Tracked_Stories for material new developments or corrections since Last_Updated; surface only the delta against Known_Baseline, update Known_Baseline and Last_Updated for changed stories, and flag any story silent past Story_Auto_Expire_Days.
     4. Search the web for high-signal news from the <lookback window> matching my top Effective_Score tags (plus the configured Exploration_Slots wildcard stories), and poll every Active entry in Followed_Sources for new posts published since Last_Post_Seen (updating Last_Post_Seen and Last_Checked), deduplicating against recent Briefing_Log entries.
     5. Score each synthesized multi-source cluster using the 5-section tag taxonomy plus Followed_Sources rules (Always_Surface non-muted posts go directly to Full tier; Score_Boost posts add their source Boost to Candidate_Score) and organize the briefing into Tracked Updates (Delta Only), Full Synthesized Clusters (every story clearing Full_Tier_Min_Score with no hard item cap), and Also Notable one-line rollover items (clearing Overflow_Tier_Min_Score). If nothing clears the thresholds and there are no tracked deltas, output only "Nothing material today."
     6. Log all surfaced items to Briefing_Log with their tags, scores, and source links, and deliver the numbered briefing directly to me in chat with the shorthand feedback legend (including follow/unfollow commands).
     ```

## Gotchas

- Never overwrite the `Effective_Score` formula column in `Tag_Scores` or the `Health_Flag` formula column in `Followed_Sources` with hardcoded numbers; always copy the formulas when inserting new rows.
- Keep publications/blogs in `Followed_Sources`, not as `entity` rows in `Tag_Scores`.
- Strip sensationalism, clickbait adjectives, and speculation; report concrete actions, numbers, dates, and primary sources.
- Prefer primary sources (official releases, regulatory filings, engineering blogs, wire reports) over aggregator rewrites.
- Reuse canonical tag names already in `Tag_Scores` so scores do not fragment across near-duplicates (e.g., use `Electric Vehicles` consistently rather than mixing `EV`, `EVs`, and `Electric Cars`).
