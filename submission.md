# Mixtape Bug Hunt — Submission

## AI Usage

I used Claude to help navigate the codebase during orientation. Specifically:

- I asked Claude to walk through `models.py` and summarize what each model represents and how the entities relate to each other (e.g. the `playlist_entries` association table carrying extra columns like `position`, `added_by`, `added_at` rather than being a plain join table).
- I asked Claude to trace the "user rates a song" call chain using the README's example (`POST /songs/<song_id>/rate` → `routes/songs.py` → `services/notification_service.py`) after I pasted the contents of both files.
- While tracing that chain, Claude pointed out that `rate_song()` and `add_to_playlist()` — two sibling functions in `notification_service.py` — follow different patterns: `add_to_playlist()` explicitly calls `create_notification()` after adding the song, while `rate_song()` commits the rating and returns without ever calling `create_notification()`. This gave me a strong lead on Issue #4 before I'd opened the issue description in detail.
- For Issues #1 and #2, I pasted the relevant service file (`streak_service.py`, `feed_service.py`) and asked Claude to help spot where the code diverged from its own docstrings. For Issue #1, this surfaced the `and today.weekday() != 6` condition in the streak-increment branch, which isn't mentioned anywhere in the function's stated rules. For Issue #2, it pointed out that `RECENT_THRESHOLD = timedelta(hours=24)` didn't match what a "listening now" feature should mean, even though the comparison logic using that threshold was technically correct. In both cases I verified the diagnosis myself by reproducing the bug with real seed data in `flask shell` before writing any fix, and I made the actual code edits and ran all commands myself.

I verified the notification-service observation myself by reading both functions side by side rather than taking the AI's summary at face value, then confirmed it empirically: I reproduced the bug using real seed data (rating a song as one user and checking the sharer's notifications came back empty), wrote the fix, and re-ran the same steps to confirm a new `song_rated` notification appeared. Claude helped me debug several PowerShell/Flask environment issues along the way (Windows env var syntax, `flask shell` REPL block syntax, and reconnecting after the dev server had stopped) but did not run any commands on my behalf — I ran every command and captured the actual output.

---

## Codebase Map

**Main files and their roles:**

- `app.py` — Flask app factory and DB setup.
- `models.py` — SQLAlchemy models for all entities: `User`, `Song`, `Tag`, `ListeningEvent`, `Rating`, `Playlist`, `Notification`, plus three association tables (`friendships`, `song_tags`, `playlist_entries`).
- `routes/songs.py` — Song search, detail lookup, rating, and listening-event endpoints. Each route parses the request, delegates to a service function, and formats the response — no business logic lives in the route itself.
- `routes/playlists.py` — Playlist creation and song management endpoints (per README; I didn't need to open this file since none of my three bugs required it).
- `routes/users.py` — User profiles, streaks, notifications (per README; not opened directly, though `services/streak_service.py`, which it presumably calls into, was central to Issue #1).
- `routes/feed.py` — Friends listening now, activity feed (per README; not opened directly, though `services/feed_service.py`, which it presumably calls into, was central to Issue #2).
- `services/streak_service.py` — Listening streak logic. Contains `record_listening_event()` (creates a `ListeningEvent` row and calls `update_listening_streak()`), `update_listening_streak()` (the streak increment/reset rules), and `get_streak()`. This is where Issue #1 lived.
- `services/feed_service.py` — Friends listening now feed logic. Contains `get_friends_listening_now()` (filters friends' `ListeningEvent` rows to a recency window, deduplicating to one entry per friend) and `get_activity_feed()` (returns the most recent N events with no recency filter at all). This is where Issue #2 lived.
- `services/search_service.py` — Song search logic (per README; not opened, since I focused my three fixes on Issues #1, #2, and #4).
- `services/notification_service.py` — Creates and retrieves notifications. Contains `create_notification()`, `add_to_playlist()`, `rate_song()`, `get_notifications()`, and `mark_as_read()`. This is where Issue #4 lives.
- `services/playlist_service.py` — Playlist retrieval logic (per README; not opened, since I focused my three fixes on Issues #1, #2, and #4).

**Data model notes:**

`User.listening_streak` and `User.last_listened_at` are stored directly on the user record rather than computed on the fly — something updates these fields, likely in `streak_service.py`, probably driven by rows in `ListeningEvent`. The `playlist_entries` table is not a plain many-to-many join — it carries a `position` column (plus `added_by` and `added_at`), which is almost certainly relevant to Issue #5 ("the last song in a playlist never shows up" — suggests an off-by-one or incorrect boundary condition on `position` in whatever query builds the ordered song list). `Rating` has a unique constraint on `(user_id, song_id)`, so rating logic is an upsert, not a plain insert.

**Data flow — user rates a song:**

`POST /songs/<song_id>/rate` in `routes/songs.py` reads `user_id` and `score` from the JSON body, then calls `notification_service.rate_song(user_id, song_id, score)`. That function validates the score is between 1 and 5, looks up the `Song` and `User` records, checks for an existing `Rating` for that (user, song) pair, and either updates it or creates a new one, then commits and returns the `Rating`.

Notably, this function does **not** call `create_notification()` — unlike its sibling `add_to_playlist()`, which performs a similar "someone interacted with your shared song" action and explicitly notifies the original sharer (`if song.shared_by != added_by_user_id: create_notification(...)`). This asymmetry is the root cause I'm tracking down for Issue #4.

**Pattern I noticed:** every route in `routes/songs.py` delegates immediately to a service function and wraps it in a try/except for `ValueError`, translating that into a 400 or 404 JSON response. Business logic and validation all live in the `services/` layer, not in the routes. In `models.py`, the many-to-many relationships for `Playlist`↔`Song` and `Song`↔`Tag` use `lazy="subquery"`, while `User`'s relationships use plain `lazy=True` and `friends` uses `lazy="dynamic"` — a deliberate-looking distinction, though I didn't need to dig into why for the bugs I fixed.

---

## Root Cause Analysis Entries

### Issue #4: Notified when a friend adds my song to a playlist, but not when they rate it

**How you reproduced it:**
Using `flask shell`, I pulled the seeded users and songs (`User.query.all()`, `Song.query.all()`). I picked the song "Midnight Drive" (id `9d33d855-0731-495e-b21d-941b0a7f2260`), shared by user **nova** (`5d34b505-2682-4633-94ac-b8e1fcce336b`). I then submitted a rating as a different user, **darius** (`3cf8d9c4-b865-4b72-98c2-7a248ae5da24`), via `POST /songs/9d33d855-0731-495e-b21d-941b0a7f2260/rate` with body `{"user_id": "3cf8d9c4-...", "score": 5}`. The request succeeded (201, returned the new `Rating` row). I then called `get_notifications("5d34b505-...")` (nova's id) directly in `flask shell` and got back only one notification — an older `song_added_to_playlist` entry from the seed data timestamped `2026-07-01`. There was no new notification for the rating darius had just submitted, confirming the bug: rating a song does not notify its sharer, even though adding it to a playlist does.

**How you found the root cause:**
I traced the call chain starting from `routes/songs.py`: the `POST /<song_id>/rate` route calls `notification_service.rate_song(user_id, song_id, score)`. Opening `notification_service.py`, I compared `rate_song()` against `add_to_playlist()`, since both functions represent a friend interacting with a user's shared song. `add_to_playlist()` ends with an explicit guard and call: `if song.shared_by != added_by_user_id: create_notification(...)`. `rate_song()` has no equivalent — it validates the score, upserts the `Rating` row, commits, and returns, with no call to `create_notification()` anywhere in the function. That absence, confirmed by reading both functions side by side, was the moment I was confident I'd found the actual cause rather than just a suspicious area.

**The root cause:**
`rate_song()` in `services/notification_service.py` never calls `create_notification()`. Every other "friend interacts with your shared song" action in this file (i.e. `add_to_playlist()`) notifies the original sharer via `create_notification()` after the interaction is saved, but `rate_song()` was missing this step entirely — it's not a broken condition or typo, the call is simply absent from the function.

**Your fix and side-effect check:**
I added a notification call at the end of `rate_song()`, right before `return rating`, mirroring the guard pattern from `add_to_playlist()`:

```python
# Notify the person who originally shared the song (if it wasn't them who rated it)
if song.shared_by != user_id:
    create_notification(
        user_id=song.shared_by,
        notification_type="song_rated",
        body=f"{rater.username} rated your song '{song.title}' {score} stars.",
    )
```

This reuses the `song` and `rater` objects already fetched earlier in the function, so no extra queries were needed. The `if song.shared_by != user_id` guard matches the self-notification protection already used in `add_to_playlist()`, so a user rating their own song won't generate a notification to themselves.

To verify, I re-ran the same rate request (changed the score from 5 to 3, to confirm it was picking up a fresh call rather than showing stale data) and called `get_notifications()` for nova again. The result now included a new entry: `{'type': 'song_rated', 'body': "darius rated your song 'Midnight Drive' 3 stars.", 'created_at': '2026-07-02T20:17:59...'}`, alongside the original playlist notification — confirming the fix works without disturbing the existing `song_added_to_playlist` notification path. I did not modify `add_to_playlist()`, `create_notification()`, or any model, so the change is isolated to the one missing call site.

One unrelated observation from testing: the upsert branch in `rate_song()` updates `existing.score` but not `existing.rated_at` when a user changes their rating — the timestamp stays frozen at the original rating time. This isn't one of the five listed issues, so I didn't fix it, but noting it here in case it's relevant.

---

### Issue #1: My listening streak keeps resetting

**How you reproduced it:**
Reading `update_listening_streak()` in `services/streak_service.py`, I suspected the day-of-week check in the increment branch. Rather than wait for an actual Sunday, I reproduced it deterministically in `flask shell` using a real seeded user (aaliya, id `9727234c-5f44-42ca-8a77-951e452c1200`). I confirmed `datetime(2026, 6, 27).weekday()` and `datetime(2026, 6, 28).weekday()` printed `5` and `6` respectively (Saturday and Sunday). I then set `user.last_listened_at` to the Saturday datetime and `user.listening_streak` to `4`, and called `update_listening_streak(user, sunday)` directly — simulating a user who listened on consecutive days, Saturday then Sunday. The result: `user.listening_streak` came out to `1`, not `5`, even though the two days were fully consecutive. This confirmed the bug.

**How you found the root cause:**
I read `update_listening_streak()` top to bottom. The docstring states the rule plainly: "If the user listened yesterday: streak increments by 1" — no day-of-week exception mentioned. But the actual code was:
```python
elif days_since_last == 1 and today.weekday() != 6:
    user.listening_streak += 1
else:
    user.listening_streak = 1
```
The `and today.weekday() != 6` clause doesn't appear anywhere in the docstring's stated rules, and Python's `datetime.weekday()` returns `6` for Sunday. That made it clear the increment branch was silently excluding Sundays from ever incrementing, falling through to the reset branch instead — confirmed by the reproduction above.

**The root cause:**
In `update_listening_streak()`, the condition for incrementing the streak was `days_since_last == 1 and today.weekday() != 6`. Because `weekday()` returns `6` specifically for Sunday, this meant that any time a user's current listen fell on a Sunday — even if they'd listened on the immediately preceding day (Saturday) — the increment condition evaluated to `False`, and execution fell into the `else` branch, resetting `listening_streak` to `1` instead of incrementing it. The bug only manifests when the *current* listening event happens on a Sunday and the user listened the day before; any other day of the week increments correctly.

**Your fix and side-effect check:**
I removed the erroneous `and today.weekday() != 6` clause, leaving the increment condition as just `days_since_last == 1`, matching the plain-English rule in the docstring:
```python
elif days_since_last == 1:
    user.listening_streak += 1
else:
    user.listening_streak = 1
```
To verify, I restarted `flask shell` (needed since the module was already loaded with the old code in memory) and re-ran the identical reproduction steps: aaliya with `last_listened_at` set to Saturday and `listening_streak` set to `4`, then called `update_listening_streak(user, sunday)`. This time `user.listening_streak` printed `5`, confirming consecutive-day increments now work correctly across the Saturday→Sunday boundary. I also reasoned through the other branches to check for side effects: the `days_since_last == 0` (same-day, no change) and `else` (streak broken, reset to 1) branches were untouched by this edit, so same-day repeat listens and genuine multi-day gaps still behave as before — only the specific Sunday-exclusion case changed.

---

### Issue #2: Friends Listening Now shows people from yesterday

**How you reproduced it:**
Reading `feed_service.py`, I noticed `RECENT_THRESHOLD = timedelta(hours=24)` defined at module level and used as the cutoff in `get_friends_listening_now()`. To reproduce, I used nova (`5d34b505-2682-4633-94ac-b8e1fcce336b`) as the current user and her actual friend kenji (`11af3468-2070-463b-a51d-3cde50357a79`) as the test case. In `flask shell`, I manually created a `ListeningEvent` for kenji with `listened_at` set to 20 hours before "now" (`datetime.now(timezone.utc) - timedelta(hours=20)`) and committed it. I then called `get_friends_listening_now("5d34b505-...")` and got back a result that included kenji, with the actual 20-hour-old timestamp (`2026-07-02T08:07:28`) attached — confirming that a listen from nearly a full day ago still appears in what's supposed to be a "listening now" feed.

**How you found the root cause:**
I read `get_friends_listening_now()` and its query logic: `ListeningEvent.listened_at >= cutoff`, where `cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD`. The comparison itself is correct — it does filter to events within the threshold window. The problem is the threshold's value: `RECENT_THRESHOLD = timedelta(hours=24)` is defined once at the top of the file and reused by this function. A 24-hour window is far too wide for a feature named "Friends Listening Now," which implies near-real-time presence, not "sometime in the last day." Unlike Issues #1 and #4, this wasn't a broken condition or a missing call — it was a constant whose value didn't match the feature's intent.

**The root cause:**
`RECENT_THRESHOLD` was set to `timedelta(hours=24)`, meaning any friend who listened to a song up to 24 hours ago is included in the "listening now" results. Since a day-old listen can easily have happened "yesterday" from the current user's perspective, friends who are clearly not currently listening still show up, which matches the reported bug exactly.

**Your fix and side-effect check:**
I changed `RECENT_THRESHOLD` from `timedelta(hours=24)` to `timedelta(minutes=30)`. I chose 30 minutes as a reasonable window for "currently listening" — long enough to tolerate a short pause mid-session, short enough that anything from hours ago (let alone yesterday) is correctly excluded. This value isn't specified anywhere else in the codebase or docs, so it's a judgment call rather than a value implied by existing code.

To verify, I restarted `flask shell` and re-ran the reproduction: kenji's original 20-hour-old event still correctly returned an empty list (`[]`) from `get_friends_listening_now()`, confirming the fix filters out stale events. I then added a second `ListeningEvent` for kenji timestamped 5 minutes ago and called the function again — kenji correctly reappeared in the results, confirming the fix doesn't just break the feature outright; it only excludes genuinely old events while still surfacing real-time ones.

I checked `get_activity_feed()` in the same file for side effects, since it's in the same module — it does not use `RECENT_THRESHOLD` at all (it just takes the most recent N events regardless of age, per its own docstring), so this change has no effect on the general activity feed, only on the "listening now" feature.

---

## Git Log Screenshot
<img width="761" height="430" alt="Screenshot 2026-07-03 171424" src="https://github.com/user-attachments/assets/7cf97967-de8e-40ee-b7ce-e4c056f486f3" />


