Mixtape Bug Hunt — Submission

AI Usage

I used Claude to help navigate the codebase during orientation. Specifically:


I asked Claude to walk through models.py and summarize what each model represents and how the entities relate to each other (e.g. the playlist_entries association table carrying extra columns like position, added_by, added_at rather than being a plain join table).
I asked Claude to trace the "user rates a song" call chain using the README's example (POST /songs/<song_id>/rate → routes/songs.py → services/notification_service.py) after I pasted the contents of both files.
While tracing that chain, Claude pointed out that rate_song() and add_to_playlist() — two sibling functions in notification_service.py — follow different patterns: add_to_playlist() explicitly calls create_notification() after adding the song, while rate_song() commits the rating and returns without ever calling create_notification(). This gave me a strong lead on Issue #4 before I'd opened the issue description in detail.



I verified the notification-service observation myself by reading both functions side by side rather than taking the AI's summary at face value, then confirmed it empirically: I reproduced the bug using real seed data (rating a song as one user and checking the sharer's notifications came back empty), wrote the fix, and re-ran the same steps to confirm a new song_rated notification appeared. Claude helped me debug several PowerShell/Flask environment issues along the way (Windows env var syntax, flask shell REPL block syntax, and reconnecting after the dev server had stopped) but did not run any commands on my behalf — I ran every command and captured the actual output.


Codebase Map

Main files and their roles:


app.py — Flask app factory and DB setup.

models.py — SQLAlchemy models for all entities: User, Song, Tag, ListeningEvent, Rating, Playlist, Notification, plus three association tables (friendships, song_tags, playlist_entries).

routes/songs.py — Song search, detail lookup, rating, and listening-event endpoints. Each route parses the request, delegates to a service function, and formats the response — no business logic lives in the route itself.

routes/playlists.py — Playlist creation and song management endpoints. [FILL IN once read.]

routes/users.py — User profiles, streaks, notifications. [FILL IN once read.]

routes/feed.py — Friends listening now, activity feed. [FILL IN once read.]

services/streak_service.py — Listening streak logic. [FILL IN once read — this is where Issue #1 lives.]

services/feed_service.py — Friends listening now feed logic. [FILL IN once read — Issue #2.]

services/search_service.py — Song search logic. [FILL IN once read — Issue #3.]

services/notification_service.py — Creates and retrieves notifications. Contains create_notification(), add_to_playlist(), rate_song(), get_notifications(), and mark_as_read(). This is where Issue #4 lives.

services/playlist_service.py — Playlist retrieval logic. [FILL IN once read — Issue #5.]


Data model notes:

User.listening_streak and User.last_listened_at are stored directly on the user record rather than computed on the fly — something updates these fields, likely in streak_service.py, probably driven by rows in ListeningEvent. The playlist_entries table is not a plain many-to-many join — it carries a position column (plus added_by and added_at), which is almost certainly relevant to Issue #5 ("the last song in a playlist never shows up" — suggests an off-by-one or incorrect boundary condition on position in whatever query builds the ordered song list). Rating has a unique constraint on (user_id, song_id), so rating logic is an upsert, not a plain insert.

Data flow — user rates a song:

POST /songs/<song_id>/rate in routes/songs.py reads user_id and score from the JSON body, then calls notification_service.rate_song(user_id, song_id, score). That function validates the score is between 1 and 5, looks up the Song and User records, checks for an existing Rating for that (user, song) pair, and either updates it or creates a new one, then commits and returns the Rating.

Notably, this function does not call create_notification() — unlike its sibling add_to_playlist(), which performs a similar "someone interacted with your shared song" action and explicitly notifies the original sharer (if song.shared_by != added_by_user_id: create_notification(...)). This asymmetry is the root cause I'm tracking down for Issue #4.

Pattern I noticed: every route in routes/songs.py delegates immediately to a service function and wraps it in a try/except for ValueError, translating that into a 400 or 404 JSON response. Business logic and validation all live in the services/ layer, not in the routes.

[FILL IN: any additional patterns you notice once you've read the remaining route/service files — e.g. the lazy="subquery" vs lazy=True relationship pattern we noticed in models.py is worth a mention here too.]


Root Cause Analysis Entries

Issue #4: Notified when a friend adds my song to a playlist, but not when they rate it

How I reproduced it:
Using flask shell, I pulled the seeded users and songs (User.query.all(), Song.query.all()). I picked the song "Midnight Drive" (id 9d33d855-0731-495e-b21d-941b0a7f2260), shared by user kenji (5d34b505-2682-4633-94ac-b8e1fcce336b). I then submitted a rating as a different user, darius (3cf8d9c4-b865-4b72-98c2-7a248ae5da24), via POST /songs/9d33d855-0731-495e-b21d-941b0a7f2260/rate with body {"user_id": "3cf8d9c4-...", "score": 5}. The request succeeded (201, returned the new Rating row). I then called get_notifications("5d34b505-...") (kenji's id) directly in flask shell and got back only one notification — an older song_added_to_playlist entry from the seed data timestamped 2026-07-01. There was no new notification for the rating darius had just submitted, confirming the bug: rating a song does not notify its sharer, even though adding it to a playlist does.

How you found the root cause:
I traced the call chain starting from routes/songs.py: the POST /<song_id>/rate route calls notification_service.rate_song(user_id, song_id, score). Opening notification_service.py, I compared rate_song() against add_to_playlist(), since both functions represent a friend interacting with a user's shared song. add_to_playlist() ends with an explicit guard and call: if song.shared_by != added_by_user_id: create_notification(...). rate_song() has no equivalent — it validates the score, upserts the Rating row, commits, and returns, with no call to create_notification() anywhere in the function. That absence, confirmed by reading both functions side by side, was the moment I was confident I'd found the actual cause rather than just a suspicious area.

The root cause:
rate_song() in services/notification_service.py never calls create_notification(). Every other "friend interacts with your shared song" action in this file (i.e. add_to_playlist()) notifies the original sharer via create_notification() after the interaction is saved, but rate_song() was missing this step entirely — it's not a broken condition or typo, the call is simply absent from the function.

Your fix and side-effect check:
I added a notification call at the end of rate_song(), right before return rating, mirroring the guard pattern from add_to_playlist():

python# Notify the person who originally shared the song (if it wasn't them who rated it)
if song.shared_by != user_id:
    create_notification(
        user_id=song.shared_by,
        notification_type="song_rated",
        body=f"{rater.username} rated your song '{song.title}' {score} stars.",
    )

This reuses the song and rater objects already fetched earlier in the function, so no extra queries were needed. The if song.shared_by != user_id guard matches the self-notification protection already used in add_to_playlist(), so a user rating their own song won't generate a notification to themselves.

To verify, I re-ran the same rate request (changed the score from 5 to 3, to confirm it was picking up a fresh call rather than showing stale data) and called get_notifications() for kenji again. The result now included a new entry: {'type': 'song_rated', 'body': "darius rated your song 'Midnight Drive' 3 stars.", 'created_at': '2026-07-02T20:17:59...'}, alongside the original playlist notification — confirming the fix works without disturbing the existing song_added_to_playlist notification path. I did not modify add_to_playlist(), create_notification(), or any model, so the change is isolated to the one missing call site.

One unrelated observation from testing: the upsert branch in rate_song() updates existing.score but not existing.rated_at when a user changes their rating — the timestamp stays frozen at the original rating time. This isn't one of the five listed issues, so I didn't fix it, but noting it here in case it's relevant.


Issue #[N]: [Title]

How you reproduced it:
[FILL IN]

How you found the root cause:
[FILL IN]

The root cause:
[FILL IN]

Your fix and side-effect check:
[FILL IN]


Issue #[N]: [Title]

How you reproduced it:
[FILL IN]

How you found the root cause:
[FILL IN]

The root cause:
[FILL IN]

Your fix and side-effect check:
[FILL IN]


Git Log Screenshot

[Paste screenshot of git log --oneline on bugfix/mixtape here, showing one commit per bug fix with fix: prefix.]