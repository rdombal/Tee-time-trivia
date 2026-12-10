# Tee Time Trivia

Three holes of trivia every day, scored like golf.

This is a static site: one `index.html` plus icons. No build step.

## Files
- `index.html` the game (answer lists, play, scoring, stats)
- `courses.js` the daily courses, loaded by the game and the admin page
- `admin.html` password-locked admin dashboard at `/admin`
- `favicon.svg`, `apple-touch-icon.png` site and home-screen icons
- `og-image.png` the preview image shown when the link is shared

## Deploy on Vercel
1. Push this folder to a GitHub repo.
2. In Vercel: Add New > Project > import the repo.
3. Framework preset: **Other**. Leave build and output settings empty. Deploy.
4. Optional: Project > Analytics > enable Web Analytics.
5. Optional: Project > Settings > Domains > add your domain.

## Adding courses
Courses live in the `COURSES` list in `courses.js`, one entry per date (`YYYY-MM-DD`).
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

## Admin dashboard
`/admin` shows players, returning players, field average vs par, per-hole results, play times, and the upcoming schedule.
The page itself holds no data. It sends the password to the Supabase function `admin_dashboard(pw)`, which checks it
against a bcrypt hash in the private `admin.secret` table and only then returns stats. 20 wrong tries in 15 minutes locks it
for the rest of that window. To change the password, run in the Supabase SQL editor:
`update admin.secret set hash = extensions.crypt('NEW PASSWORD', extensions.gen_salt('bf')) where id = 1;`
