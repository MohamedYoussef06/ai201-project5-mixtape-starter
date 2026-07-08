# Mixtape Bug Hunt — Submission

## AI Usage

I used Claude Code throughout this project, primarily as a navigation and explanation aid rather than to generate fixes blindly:

- **Codebase orientation**: asked it to read `app.py`, `models.py`, and each file in `routes/` and `services/` and summarize responsibilities, and to trace the call chain for rating a song and for reading a playlist's songs. This produced the data-flow description below, which I verified myself by reading the actual route/service code before trusting it.
- **Test-suite-first diagnosis**: rather than guessing at bugs from the issue text alone, I ran `pytest tests/ -v` immediately, which failed 3 tests (`test_playlist_returns_all_songs`, `test_playlist_returns_songs_in_order`, `test_streak_increments_on_sunday`). This pointed straight at the exact lines to inspect in `playlist_service.py` and `streak_service.py` instead of speculating.
- **Confirming a non-bug**: I asked it to explain why `search_service.py`'s join against `song_tags` didn't actually produce duplicate rows in this SQLAlchemy version (Issue #3). It correctly explained that modern SQLAlchemy ORM queries (`session.query(Song).join(...)`) deduplicate full-entity results by primary key even when the underlying SQL join fans out, unlike Core/raw SQL queries. I verified this myself by running the existing duplicate-focused tests directly (`test_search_no_duplicates_multi_tag_song`, etc.), which all passed against the unmodified code — confirming the bug does not currently reproduce in this environment, so I did not "fix" code that wasn't broken.
- **Pattern comparison for Issue #4**: asked it to diff `add_to_playlist()` against `rate_song()` line-by-line, which is what surfaced that `rate_song()` saves a `Rating` row and returns, but never calls `create_notification()` the way `add_to_playlist()` does. I verified this by reading both functions myself afterward.

Where AI was not reliable: it initially suggested treating Issue #3 as needing a `.distinct()` fix without me first confirming the tests already passed on unmodified code — I overrode that by actually running the tests, which is why that issue is documented below as "investigated, not reproducible" rather than fixed.

---

## Codebase Map

**`app.py`** — Flask application factory (`create_app`). Initializes `SQLAlchemy`, registers the four blueprints (`songs`, `playlists`, `users`, `feed`) under their URL prefixes, and calls `db.create_all()`. This is the only place `db` is instantiated; every other module imports `db` from here.

**`models.py`** — All SQLAlchemy models: `User`, `Tag`, `Song`, `ListeningEvent`, `Rating`, `Playlist`, `Notification`, plus three association tables (`friendships`, `song_tags`, `playlist_entries`). Notably, `playlist_entries` is not a plain many-to-many table — it carries extra columns (`position`, `added_by`, `added_at`), which is what lets playlists preserve song order and track who added what.

**`routes/`** — one blueprint per resource (`songs.py`, `playlists.py`, `users.py`, `feed.py`). Every route does request parsing and JSON response formatting only; all business logic is delegated to a same-named function in `services/`. None of the routes talk to `db` directly.

**`services/`** — business logic layer, one file per concern:
- `streak_service.py` — `record_listening_event()` creates a `ListeningEvent` and calls `update_listening_streak()`, which compares `today` against `user.last_listened_at.date()` to decide whether to increment, reset, or no-op the streak.
- `feed_service.py` — `get_friends_listening_now()` / `get_activity_feed()` query `ListeningEvent` rows for a user's friends.
- `search_service.py` — `search_songs()` matches title/artist via `ilike`, joined against `song_tags` so tags can be included in results.
- `notification_service.py` — `create_notification()` is the single write path for `Notification` rows. `add_to_playlist()` and `rate_song()` both perform their primary action (add song / save rating) and are each supposed to call `create_notification()` afterward to alert the song's original sharer.
- `playlist_service.py` — `get_playlist_songs()` queries the `playlist_entries` join table ordered by `position` to return songs in the order they were added.

**`tests/`** — one file per service (`test_streaks.py`, `test_search.py`, `test_playlists.py`), each spinning up an in-memory SQLite app via a `pytest` fixture.

**Pattern noticed**: routes are thin and always delegate to a service function of (almost) the same name; services are the only layer that touches `db.session` directly (aside from `app.py`'s setup). Two services (`playlist_service.add_to_playlist` is actually in `notification_service.py`, not `playlist_service.py`) share responsibility for a single user action — worth noting because Issue #4's bug is exactly a missing half of that shared responsibility.

**Data flow — a friend rates your shared song** (traced for Issue #4):
`POST /songs/<song_id>/rate` → `routes/songs.py::rate()` parses `user_id`/`score` from the JSON body → calls `notification_service.rate_song(user_id, song_id, score)` → that function validates the score, looks up the `Song` and rater `User`, upserts a `Rating` row (update if one already exists for that user/song, unique-constrained on `(user_id, song_id)`), commits, and returns the `Rating`. Compare with `add_to_playlist()` in the same file, which performs its primary action (appending the song to `playlist.songs`) and then explicitly calls `create_notification(user_id=song.shared_by, ...)` if the actor isn't the song's original sharer. `rate_song()` was missing that second half entirely — it returned right after `db.session.commit()`.

---

## Root Cause Analysis

### Issue #1 — My listening streak keeps resetting (Sunday)

**How I reproduced it**: Ran the existing test suite (`pytest tests/ -v`) before touching any code. `tests/test_streaks.py::test_streak_increments_on_sunday` was already failing: it calls `update_listening_streak(user, saturday)` (streak → 1), then `update_listening_streak(user, sunday)` the next calendar day, and asserts the streak becomes 2. It stayed at 1. I also reproduced it manually via the Python REPL by importing `streak_service` and calling `update_listening_streak` with two consecutive `datetime`s straddling a Saturday→Sunday boundary.

**How I found the root cause**: Opened `services/streak_service.py` and read `update_listening_streak()` top to bottom, per the README's guidance to trace from symptom to cause rather than guess. The function computes `days_since_last = (today - last_date).days` and branches on that value. The `elif` branch read:
```python
elif days_since_last == 1 and today.weekday() != 6:
    user.listening_streak += 1
```
The `and today.weekday() != 6` condition was the tell — `datetime.weekday()` returns `6` specifically for Sunday, and this condition explicitly excludes Sundays from the "consecutive day" branch even when `days_since_last == 1` is true. That's the exact moment I was confident: the increment logic is otherwise correct (checks a genuine 1-day gap), but this extra clause has nothing to do with correctness and only matches the reported symptom (breaks specifically on Sundays).

**The root cause**: `update_listening_streak()` only incremented the streak on a 1-day gap if the current day was *not* Sunday (`today.weekday() != 6`). Any time a user listened on a Sunday after listening the day before (Saturday), the 1-day-gap increment branch was skipped, and execution fell through to the `else` branch, which resets `listening_streak` to 1 — even though the user had listened on consecutive calendar days. Listening again on Monday then hit the normal 1-day-gap branch and incremented from 1, matching kenji's report that Monday "bumped it to 2."

**Fix and side-effect check**: Removed the `and today.weekday() != 6` condition entirely — `elif days_since_last == 1:` now increments on any 1-day gap regardless of weekday, since there was no legitimate reason in the spec ("increments on consecutive calendar days... resets if more than one day has passed") for Sunday to be special-cased. After the fix, `test_streak_increments_on_sunday` passes. I re-ran the full `test_streaks.py` file to confirm the other boundary cases still hold: same-day no-op, normal consecutive-day increment, and reset-after-skipped-day all still pass, so the fix didn't loosen the reset condition for actual multi-day gaps.

---

### Issue #4 — I got notified when a friend added my song to a playlist but not when they rated it

**How I reproduced it**: Called `notification_service.rate_song(user_id, song_id, score)` directly for a song shared by a different user than the rater (via a REPL, using seeded users/songs), then called `get_notifications(shared_by_user_id)`. The `Rating` row was created/updated correctly, but the notifications list came back empty. Compared this against calling `add_to_playlist()` the same way, which does produce a `song_added_to_playlist` notification — confirming the asymmetry described in the report.

**How I found the root cause**: Per the hint that this bug is "architectural, not a typo," I opened `services/notification_service.py` and read `add_to_playlist()` and `rate_song()` side by side, since both are meant to notify the original sharer of an interaction on their song. `add_to_playlist()` ends with:
```python
if song.shared_by != added_by_user_id:
    create_notification(user_id=song.shared_by, notification_type="song_added_to_playlist", body=...)
```
`rate_song()` ends with `db.session.commit()` and `return rating` — there is no corresponding call to `create_notification()` anywhere in the function. That absence, compared line-by-line against the working function, was the root cause — not a broken condition, but a missing call entirely.

**The root cause**: `rate_song()` persists the `Rating` (insert or update) and commits, but never invokes `create_notification()`. The notification-creation step that every other "friend interacts with my song" action performs (as seen in `add_to_playlist()`) was simply never written for the rating path, so ratings are saved and visible on the song itself but never surface a notification to the original sharer, regardless of who does the rating.

**Fix and side-effect check**: Added a `create_notification()` call after the commit in `rate_song()`, guarded by `song.shared_by != user_id` (mirroring `add_to_playlist()`'s self-notification guard so users don't get notified about rating their own songs), using a new `"song_rated"` notification type and a body describing the rater, song, and score. I checked `get_notifications()` and `mark_as_read()` afterward — neither assumes anything about `notification_type` values, so adding a new type doesn't require changes elsewhere. I also re-ran the existing rating-related assertions (`rating.to_dict()` still returns the same shape) to confirm the return value of `rate_song()` is unaffected by the added notification side effect.

---

### Issue #5 — The last song in a playlist never shows up

**How I reproduced it**: Ran the test suite first — `test_playlist_returns_all_songs` and `test_playlist_returns_songs_in_order` in `tests/test_playlists.py` were already failing against a 5-song seeded playlist: `get_playlist_songs()` returned only 4 songs, missing "Track 5" (the last one added by position). This matches darius's report that the playlist always hides exactly the most-recently-added song.

**How I found the root cause**: Opened `services/playlist_service.py::get_playlist_songs()`. The query itself was correct — it joins `Song` against the `playlist_entries` table and orders by `playlist_entries.c.position` ascending, which is the right way to get insertion order (per the `position` column added specifically for this in `models.py`). The bug was in the return statement:
```python
return [song.to_dict() for song in songs[:-1]]
```
`songs[:-1]` slices off the last element of the ordered list before converting to dicts — after ordering ascending by position, the last element is always the most recently added song. This matched the report exactly (adding a new song "frees" the previous last song because it's no longer last, and hides the new one instead), so I was confident this was the root cause rather than a query/ordering issue.

**The root cause**: The function queries and orders the songs correctly, but the final list comprehension iterates over `songs[:-1]` instead of `songs`, unconditionally dropping the last song in position order from the response — regardless of playlist size or content. The function's own docstring even claims "this function returns all songs in the playlist," contradicting the slice.

**Fix and side-effect check**: Changed `songs[:-1]` to `songs` so all songs are converted and returned. Confirmed `test_playlist_returns_all_songs` (checks count == 5) and `test_playlist_returns_songs_in_order` (checks exact title order) both pass. Also re-ran `test_empty_playlist_returns_empty_list` to confirm the fix doesn't break the zero-songs case (slicing `[][:-1]` vs `[]` are both empty, but worth confirming the empty-list path is unaffected). Checked `get_playlist()` and `get_user_playlists()` in the same file — neither touches the song list, so they're unaffected by this change.

---

## Issue #3 — investigated, not reproducible in this environment

I traced Issue #3 (duplicate songs in search) per the hint that "the bug is conditional — think about what conditions trigger the second code path." `search_songs()` in `search_service.py` does an `outerjoin` against `song_tags`, which in raw SQL would fan out one row per tag — the classic cause of a song with 3 tags appearing 3 times. However, the existing tests (`test_search_no_duplicates_multi_tag_song`, seeded with a 3-tag song) already pass against the unmodified code, and I confirmed this by running them directly and inspecting results manually via the REPL: `session.query(Song).join(...)` in this version of SQLAlchemy (Flask-SQLAlchemy 3.1.1) deduplicates full ORM entities by primary key automatically, even though the underlying generated SQL does fan out rows. Since I could not reproduce the reported duplication with the seeded data or any query I constructed, I did not modify `search_service.py` — changing code without a reproducible failure would risk masking a real issue elsewhere or introducing an unnecessary change. I focused my three required fixes on Issues #1, #4, and #5, all of which I could reproduce via the failing test suite before making any change.

---

## Commits

On branch `bugfix/mixtape`:

```
a0c10be fix: return the last song in a playlist
df36808 fix: notify song sharer when their song is rated
19daae7 fix: correct Sunday boundary condition in streak reset logic
```

All 13 tests in `tests/` pass after these three fixes (`pytest tests/`).
