# Mixtape Bug Hunt — Submission

## AI Usage

Used AI assistance throughout for codebase navigation and debugging support. For orientation, had the codebase's routes and services explained and traced (e.g., how `POST /songs/<id>/rate` flows into `notification_service.rate_song()`, and how `playlist_entries` differs from a plain many-to-many join table by adding `position`, `added_by`, and `added_at` columns). For each bug, read the suspicious service file myself first, then used AI to help design reproduction scripts for `flask shell` — calling functions like `update_listening_streak()`, `rate_song()`, and `get_playlist_songs()` directly with controlled inputs rather than through the HTTP layer, since two of the bugs were conditional (date-based for #1, count-based for #5) and hard to trigger reliably live. I ran every script myself and verified the actual outputs rather than trusting AI's prediction of what would happen — this mattered directly, since along the way I hit an unrelated bug in `add_to_playlist()` (a `NOT NULL constraint failed: playlist_entries.position` error, caused by the ORM `.append()` call never setting `position`/`added_by`) that wasn't part of the three bugs I chose to fix, and had to work around it to finish testing Issue #5's edge case. For fixes, AI proposed the specific code change for each bug (removing the Sunday weekday check, adding the missing `create_notification()` call, removing the `[:-1]` slice), matching each fix to a pattern already present elsewhere in the codebase; I applied each edit myself, verified with side-effect checks (adjacent boundary cases, self-notification guards, ordering checks) before committing, and confirmed nothing else broke.

---

## Codebase Map

`models.py` defines the core entities: `User`, `Song`, `ListeningEvent`, `Rating`, `Playlist`, `Notification`, plus three association tables. Notably, playlist membership isn't a simple many-to-many — `playlist_entries` adds `position`, `added_by`, and `added_at` columns, so song order and provenance within a playlist are explicit, not inferred from insertion order alone.

Routes are thin — each one parses the request, calls a service function, and formats the JSON response. All business logic lives in `services/`.

**Data flow — a user rates a song:**
`POST /songs/<song_id>/rate` (`routes/songs.py`) → `notification_service.rate_song(user_id, song_id, score)`. That function validates the score, looks up the song and rater, then either updates an existing `Rating` row (enforced unique per `user_id`+`song_id`) or creates a new one, and commits. Despite living in `notification_service.py`, this function only touches the `Rating` table — it never calls `create_notification()`.

**Pattern noticed:** `notification_service.py` bundles two responsibilities — the underlying data mutation (rating, adding to playlist) *and* the resulting notification — into single functions like `add_to_playlist()` and `rate_song()`. `add_to_playlist()` follows the full pattern (mutate data → conditionally call `create_notification()`); `rate_song()` only does the first half.

---

## Root Cause Analysis Entries

### Issue #1 — My listening streak keeps resetting

- **How you reproduced it:**
  Used `flask shell` to isolate `update_listening_streak()` and call it directly with controlled inputs instead of going through the HTTP layer, since the bug is date-conditional and hard to trigger live. Took an existing user (`nova`), set `listening_streak = 12` and `last_listened_at` to exactly one calendar day before a computed Sunday (`2026-07-11 22:34:28+00:00`), then called `update_listening_streak(user, sunday)` with `sunday = 2026-07-12 22:34:28+00:00` (a real one-day-apart, consecutive-day case). Expected the streak to increment to 13; instead it reset to `1`, confirming the bug.

- **How you found the root cause:**
  Started from the README's issue table, which points Issue #1 at `services/streak_service.py`. Read `update_listening_streak()` top to bottom, since the README explicitly warns against jumping straight to a suspected function without reading the call chain. The docstring lays out the intended rule ("consecutive day → increment, gap → reset to 1"), which made the actual `elif` condition stand out immediately: `days_since_last == 1 and today.weekday() != 6` adds a weekday check that has nothing to do with the documented rule. Confirmed it was the actual cause (not just suspicious) by reproducing the bug directly in `flask shell` — setting up a real one-day gap that landed on a Sunday and watching the streak reset to 1 instead of incrementing, which matched kenji's report exactly.

- **The root cause:**
  In `services/streak_service.py`, `update_listening_streak()` only increments the streak when `days_since_last == 1 and today.weekday() != 6`. Python's `datetime.weekday()` returns `6` for Sunday (Monday=0 ... Sunday=6). So on a Sunday, even a legitimate consecutive-day listen (`days_since_last == 1`) fails the `!= 6` check and falls through to the `else` branch, which resets `listening_streak` to 1. The condition was clearly meant to guard against something else, but as written it treats every Sunday as a week boundary regardless of whether the user actually skipped a day.

- **Your fix and side-effect check:**
  Removed the `and today.weekday() != 6` clause from the `elif days_since_last == 1` condition in `update_listening_streak()`, so any consecutive-day listen increments the streak regardless of which weekday it falls on. Re-ran the original reproduction (streak 12, one-day gap ending on a Sunday) and confirmed it now correctly increments to 13. Checked two adjacent cases to confirm nothing else broke: a 3-day gap still resets the streak to 1, and a same-day listen still leaves the streak unchanged (no double-counting).

---

### Issue #4 — I got notified when a friend added my song to a playlist but not when they rated it

- **How you reproduced it:**
  Used `flask shell` to call `rate_song()` directly. Found a song ("Midnight Drive") shared by user `nova`, and a different user `darius` to act as the rater. Checked `get_notifications(nova.id)` before rating — count was `1`. Called `rate_song(darius.id, song.id, 5)`, which returned a valid `Rating` (score 5, correct `user_id`/`song_id`), confirming the rating itself saved correctly. Checked `get_notifications(nova.id)` again afterward — count was still `1`, with no new notification created despite the rating succeeding.

- **How you found the root cause:**
  Traced the call chain from `routes/songs.py`: `POST /<song_id>/rate` calls `rate_song()`, which — notably — lives in `notification_service.py` rather than a separate ratings module. That placement was the first hint. Read `rate_song()` fully and saw it only touches the `Rating` table (lookup, create-or-update, commit) with no call to `create_notification()` anywhere in the function body. Compared it line-by-line against `add_to_playlist()` in the same file, which follows a two-step pattern: mutate the data, then conditionally call `create_notification()` for the song's sharer. `rate_song()` only implements the first half of that pattern. Confirmed this was the actual cause (not just a missing docstring note) by reproducing directly in `flask shell`: rating a song left the sharer's notification count unchanged, while the equivalent playlist-add call correctly increased it.

- **The root cause:**
  In `services/notification_service.py`, `add_to_playlist()` follows a two-step pattern: mutate the underlying data (append the song to the playlist), then call `create_notification()` for the song's original sharer if they weren't the one who made the change. `rate_song()` only performs the first half of that pattern — it validates and saves the `Rating` row and commits, but never calls `create_notification()` anywhere in its body. This isn't a conditional bug or typo; the notification step for the ratings path was never written, even though the function lives in the module responsible for creating notifications.

- **Your fix and side-effect check:**
  Added a `create_notification()` call at the end of `rate_song()`, following the same pattern already used in `add_to_playlist()`: notify the song's original sharer with a `song_rated` notification, guarded by `if song.shared_by != user_id` so users don't get notified about rating their own songs. Verified the fix directly resolves the reproduction: notification count went from 1 to 2 after darius rated nova's song. Checked two related paths for side effects: rating your own song does not create a notification (count stayed at 2, confirming the self-notification guard works), and the existing playlist-add notification still fires correctly afterward (count went from 2 to 3), confirming the shared `create_notification()` helper wasn't broken by the change.

---

### Issue #5 — The last song in a playlist never shows up

- **How you reproduced it:**
  Used `flask shell` to compare ground truth against the service function's output. Queried the `playlist_entries` join table directly for playlist "Late Night Vibes" (7 entries, ordered by position 1–7). Then called `get_playlist_songs(playlist.id)` and found it returned only 6 songs. Diffed the returned song IDs against the raw entry IDs — the one missing ID matched `all_ids[-1]`, the song at position 7 (the most recently added), confirming the newest song is always the one dropped.

- **How you found the root cause:**
  Followed the README's traced call chain for viewing a playlist: `GET /playlists/<id>/songs` → `routes/playlists.py` → `playlist_service.get_playlist_songs()`. Read the function and noticed its own docstring explicitly claims "This function returns all songs in the playlist" — a strong signal to check whether that claim actually held. The query itself (join on `playlist_entries`, filter by playlist, order by `position` ascending) looked correct, but the return statement sliced the result with `songs[:-1]`, silently dropping the last element regardless of playlist size. Confirmed this was the actual cause, not just a suspicious line, by reproducing directly: comparing a raw count of `playlist_entries` rows (7) against the function's output (6), and confirming the missing song's ID matched the highest-position entry every time.

- **The root cause:**
  In `services/playlist_service.py`, `get_playlist_songs()` correctly queries and orders songs by `position` ascending, but the return statement is `[song.to_dict() for song in songs[:-1]]` — the `[:-1]` slice unconditionally drops the last element of the ordered list. Since songs are ordered ascending by position, the last element is always the most recently added song, which is why the missing song is always "whichever was added most recently," and why adding another song shifts which song gets dropped.

- **Your fix and side-effect check:**
  Changed the return statement in `get_playlist_songs()` from `[song.to_dict() for song in songs[:-1]]` to `[song.to_dict() for song in songs]`, removing the slice that dropped the last (most recently added) song. Re-ran the reproduction: the join-table entry count and the function's returned count both matched at 7. Checked two side effects: confirmed the returned song order still exactly matches position order (not just the count), and tested a single-song playlist to make sure the fix didn't introduce an off-by-one in the other direction — it correctly returned 1 song rather than 0.

  **Note (out of scope, flagged for follow-up):** while constructing a test playlist for the single-song edge case, `add_to_playlist()` in `notification_service.py` threw a `NOT NULL constraint failed: playlist_entries.position` error. It calls `playlist.songs.append(song)`, which only inserts `playlist_id`/`song_id` via the ORM relationship and never sets `position` or `added_by`, both non-nullable columns. This means `add_to_playlist()` is currently broken for any *new* addition — the songs already in seeded playlists were inserted directly by `seed_data.py`, bypassing this function, so the bug was never exercised until now. This wasn't one of the three bugs selected for this submission, but it's a real defect worth reporting separately.

---

## Commit History

`git log --oneline` on `bugfix/mixtape`, showing one commit per bug fix:

```
da0f3df (HEAD -> bugfix/mixtape, main) fix: remove slice that dropped the most recently added playlist song
df434f3 fix: create notification when a song is rated, matching playlist-add pattern
8fe5d6f fix: remove incorrect Sunday check that reset legitimate consecutive-day streaks
2dfdeaa (origin/main, origin/HEAD) Add .gitignore file and update README with setup instructions
7b64551 initial commit
```

![git log --oneline on bugfix/mixtape](docs/git-log-screenshot.png)
