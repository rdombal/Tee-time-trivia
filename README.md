# Tee Time Trivia

Three holes of trivia every day, scored like golf.

This is a static site: one `index.html` plus icons. No build step.

## Files
- `index.html` the whole game (courses, answer lists, animation)
- `favicon.svg`, `apple-touch-icon.png` site and home-screen icons
- `og-image.png` the preview image shown when the link is shared

## Deploy on Vercel
1. Push this folder to a GitHub repo.
2. In Vercel: Add New > Project > import the repo.
3. Framework preset: **Other**. Leave build and output settings empty. Deploy.
4. Optional: Project > Analytics > enable Web Analytics.
5. Optional: Project > Settings > Domains > add your domain.

## Adding courses
Courses live in the `COURSES` list inside `index.html`, one entry per date (`YYYY-MM-DD`).
Each day has three holes with `cat`, `answer`, `par`, five `clues`, an `explain` and a `fact`.
The `answer` must match a name in that category's list exactly.
After the last scheduled date the schedule loops from the first.

## Testing a future day
Add `#dYYYYMMDD` to the URL, for example `/#d20261210`.

## Past courses
Every day from `ARCHIVE_FROM` (Dec 4, 2026) through yesterday is listed under **Past courses**
(footer link, or the link on the scorecard after a round). Each course can be played once per browser.
Past-course rounds are never sent to Supabase and are stored apart from live history
(`ttt:arch` instead of `ttt:hist`), so they don't affect the daily leaderboard, field averages,
the week box, streaks, or the handicap. A day already played live shows its score instead of a replay.

## Saved progress
Each player's round is saved in their own browser, so refreshing keeps their progress
and a finished round can't be replayed that day.
