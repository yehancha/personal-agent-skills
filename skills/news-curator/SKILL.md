---
name: news-curator
description: Personalized news curation, multi-source synthesis, delta-only story tracking, and tag-based preference learning backed by a News Curator Ledger Google Sheet. Use when running daily or on-demand news briefings, processing user news feedback (+N, -N, track N, expand N, mute, pin), adding or checking tracked stories, or tuning news curator preferences.
---

# News Curator

Curate high-signal, personalized news briefings backed by a `News Curator Ledger` Google Sheet (`spreadsheet_id`: `<YOUR_SPREADSHEET_ID>`, or locate the sheet named `News Curator Ledger` in Google Drive). Synthesize multi-source clusters, track ongoing incidents with delta-only updates, and learn preferences through a structured 5-section tag-scoring engine.

## When to Use

- Running a scheduled or on-demand personalized news briefing.
- Processing user feedback on a briefing (e.g., `+1`, `-3`, `-3 @Tag`, `track 2`, `expand 6`, `mute <tag>`, `pin <tag>`, `drop <story>`).
- Adding, inspecting, or resolving ongoing incidents in `Tracked_Stories`.
- Auditing or tuning scoring weights, thresholds, or decay parameters in `Config` or `Tag_Scores`.

## Ledger Schema (`News Curator Ledger`)

Always read the `News Curator Ledger` spreadsheet before curating or applying feedback:

- `Tag_Scores`: `Tag`, `Section` (`category`, `subcategory`, `topic`, `entity`, `keyword`), `Raw_Score`, `Last_Updated`, `Effective_Score` (formula-driven decay), `Override` (`Pin`, `Mute`, or blank), `Notes`.
- `Tracked_Stories`: `Story_ID`, `Headline`, `Status` (`Active`, `Monitoring`, `Resolved`), `Known_Baseline`, `Last_Updated`, `Auto_Expire_Date`, `Sources_Seen`.
- `Briefing_Log`: `Item_ID`, `Date`, `Tier` (`Tracked_Delta`, `Full`, `Also Notable`, `Exploration`), `Headline`, `Tags_JSON`, `Candidate_Score`, `Reaction` (`Pending`, `Like`, `Dislike`, `Dismiss`, `Track`), `Source_URLs`.
- `Config`: Tunable thresholds, decay multipliers, same-day boost decay, penalties, exploration slots, and auto-expire days.

## Rebase-on-Write Scoring Rule

Whenever modifying an existing tag's `Raw_Score` (for Like, Dislike, Track, or implicit Dismiss), bank all prior decay before applying `delta` so resetting `Last_Updated` to today never resurrects decayed points:

- If `Override` is blank: set `Raw_Score = Effective_Score + delta` and `Last_Updated = today`.
- If `Override` is `Pin` or `Mute`: do not rebase from the override value (`5.0` or `-999`); instead decay `Raw_Score` using the `Config` weekly multiplier for days elapsed since `Last_Updated`, add `delta`, and set `Last_Updated = today`.

## Workflow 1: Running a Briefing

1. **Load state and settle implicit dismissals**: Read `Tag_Scores`, `Tracked_Stories`, `Config`, and the most recent 14 days of `Briefing_Log`. For any `Full`-tier items from the previous briefing still marked `Pending` (no user reaction), apply the `Dismiss_Penalty` (`-0.1`) to every tag in their `Tags_JSON` using the Rebase-on-Write rule, update `Last_Updated`, and mark `Reaction` as `Dismiss`. Do not penalize `Also Notable` or `Exploration` items that went un-reacted.

2. **Check `Tracked_Stories` (delta-only)**: For each `Active` or `Monitoring` story, search for new developments since `Last_Updated`. Compare strictly against `Known_Baseline`:
   - If no material new facts, numbers, rulings, or corrections occurred, omit the story completely.
   - If a material update or correction occurred, prepare a concise **Delta Only** bullet stating only what changed (never retell the backstory), then append the new fact to `Known_Baseline`, update `Last_Updated` and `Sources_Seen`.
   - If a story has been silent past `Story_Auto_Expire_Days`, note it briefly at the bottom and ask whether to mark it `Resolved`.

3. **Discover and deduplicate new stories**: Search for high-signal news from the past 24-48 hours aligned with top positive `Effective_Score` tags in `Tag_Scores`, plus `Exploration_Slots` (default 1) adjacent/wildcard stories for discovery. Exclude stories already covered in recent `Briefing_Log` entries unless there is a major new development.

4. **Extract structured tags and score candidates**: For each candidate story cluster, generate a tight 5-section tag JSON reusing existing `Tag_Scores` names whenever possible (cap at 1-2 `categories`, 1-2 `subcategories`, 2-3 `topics`, key `entities`, and 2-3 `keywords`). Compute `Candidate_Score` by summing the `Effective_Score` of matching tags from `Tag_Scores`. Immediately drop any story matching a `Mute` tag or having a negative `Candidate_Score`.

5. **Apply threshold-based tiering (no hard item cap)**:
   - **Full Tier**: Every story with `Candidate_Score >= Full_Tier_Min_Score` gets a full synthesized cluster (clear headline, 2-4 factual bullets merging multiple sources, a `Divergence` line only if credible sources disagree, epistemic tag such as `Verified` / `Developing` / `Correction` / `Analysis`, and 1-2 primary source links). Do not drop a strong 6th or 7th story just to hit a fixed cap.
   - **Also Notable (Overflow Tier)**: Remaining stories with `Overflow_Tier_Min_Score <= Candidate_Score < Full_Tier_Min_Score` (or lower-priority items on a heavy news day) appear as a compact one-line list at the bottom with headline, tags, and 1 primary link so nothing interesting is lost.
   - **Materiality gate**: If there are zero tracked-story deltas and zero stories clearing `Overflow_Tier_Min_Score`, output a single line: "Nothing material today."

6. **Log and deliver**: Append all surfaced items (`Tracked_Delta`, `Full`, `Also Notable`, and `Exploration`) to `Briefing_Log` with sequential `Item_ID`s (e.g., `YYYY-MM-DD-1`), `Tags_JSON`, `Candidate_Score`, `Reaction = Pending`, and `Source_URLs`. Number items `#1, #2, ...` cleanly in chat and include a 1-line shorthand legend at the bottom (`+N like | -N dislike | -N @Tag | track N | expand N | mute <tag> | pin <tag>`).

## Workflow 2: Processing User Feedback

Parse shorthand or natural-language replies against the latest `Briefing_Log` entries and update the Sheet atomically (always applying the Rebase-on-Write rule to existing tags):

- **Idempotency & reaction flips**: Always check `Briefing_Log.Reaction` before modifying `Tag_Scores`. If the target `Item_ID` already has the same reaction (e.g., `+3` on an item already marked `Like`, or `-3` on an item already marked `Dislike`), skip scoring and inform the user it was already recorded. If the user flips a reaction (e.g., `Like` to `Dislike`), reverse the prior delta on its tags before applying the new reaction.
- **Like (`+N`) with same-day diminishing returns**: For each non-empty tag section in item `N`'s `Tags_JSON` (`categories`, `subcategories`, `topics`, `entities`, `keywords`), compute the base boost `1 / sectionTagCount`. Count `priorBoostsToday` (how many other items dated today and marked `Like` or `Track` in `Briefing_Log` already boosted that same tag), then apply `(1 / sectionTagCount) * (Same_Day_Boost_Decay ^ priorBoostsToday)` (default `Same_Day_Boost_Decay = 0.5`, so repeat boosts on the same tag in one day halve: 100%, 50%, 25%, ...). Add new rows with the `Effective_Score` formula if a tag is new, set `Last_Updated` to today, and mark `Reaction = Like`.
- **Dislike (`-N`)**: Apply `Category_Dislike_Penalty` (`-0.25`) to tags in `categories` and `Specific_Dislike_Penalty` (`-1.0`) to tags in `subcategories`, `topics`, `entities`, and `keywords`. Set `Last_Updated` to today and `Reaction = Dislike`.
- **Targeted Dislike (`-N @Tag`)**: Apply `-1.0` only to the specified tag instead of all tags on item `N`.
- **Track (`track N` or `track <topic>`)**: Add a row to `Tracked_Stories` with `Status = Active`, a crisp 2-3 bullet `Known_Baseline` of facts already briefed, today's `Last_Updated`, and `Auto_Expire_Date` = today + `Story_Auto_Expire_Days`. Also apply a Like boost (subject to the same idempotency, rebase-on-write, and same-day halving rules) and mark `Reaction = Track`.
- **Expand (`expand N`)**: Fetch additional primary sources for an `Also Notable` or `Exploration` item and deliver a full multi-source synthesis in chat without penalizing other overflow items.
- **Mute / Pin (`mute <tag>`, `pin <tag>`)**: Set `Override` to `Mute` or `Pin` in `Tag_Scores` (creating the row if needed).
- **Drop (`drop <story>`)**: Set `Status = Resolved` in `Tracked_Stories`.

## Gotchas

- Never overwrite the `Effective_Score` formula column in `Tag_Scores` with hardcoded numbers; always copy the decay formula when inserting new tag rows.
- Strip sensationalism, clickbait adjectives, and speculation; report concrete actions, numbers, dates, and primary sources.
- Prefer primary sources (official releases, regulatory filings, engineering blogs, wire reports) over aggregator rewrites.
- Reuse canonical tag names already in `Tag_Scores` so scores do not fragment across near-duplicates (e.g., use `Electric Vehicles` consistently rather than mixing `EV`, `EVs`, and `Electric Cars`).