# Mixtape — Codebase Map

**Submission doc for the whole project.** This is my map of how the Mixtape backend is
put together: what each file is responsible for, how a real feature flows through the
layers, and the organizational patterns that repeat across the code.

Mixtape is a **social music-sharing REST API** (JSON in, JSON out — no UI). Users share
songs, listen to them, rate them, collect them into playlists, and see what their friends
are listening to. It's a Flask app backed by SQLite via SQLAlchemy.

---

## AI Usage

I built this project in collaboration with an AI assistant (Claude Code). This is an honest
account of that collaboration — what I delegated, what genuinely helped, and the specific
places the AI was incomplete, wrong, or had to be checked. The goal is transparency, not to
claim I did it all alone.

### What I asked it to explain, trace, and summarize
- **Explain code I had already opened.** I pointed it at `services/streak_service.py` and
  had it walk through each function (`record_listening_event`, `update_listening_streak`,
  `get_streak`) and how they connect; I did the same for `get_playlist_songs`. This was the
  reliable use — explaining code I'd already located, not asking it to hunt for bugs blind.
- **Trace data flows.** I asked "how does a song get into a user's feed?" and "how does
  sharing a song trigger a notification?" It traced the route → service → model chain, which
  is how I learned the feed is *derived* from listening events rather than written to.
- **Summarize the architecture.** It produced the codebase map (sections 1–3 below) after
  reading every source file.
- **Compare two sibling functions.** Asking it to diff `add_to_playlist` vs `rate_song`
  structurally is what made the missing notification in Issue #4 obvious.

### What it helped me understand
- The **routes → services → models** layering, which let me jump straight to the right
  service file for each issue instead of reading the whole repo.
- That **listening events are an append-only log** and feeds/streaks are computed from it.
- Python's **`datetime.weekday()`** semantics (`6` = Sunday) — the crux of Issue #1.

### Where I had to verify, and where the AI was incomplete or wrong
This is the important part — the AI was not right by default. At one point I explicitly
**asked the AI to list its own assumptions** before I trusted its analysis, and it surfaced
several load-bearing ones: that the code's **docstrings equalled the intended spec**, that it
**had not actually read the test suite yet** (only the service files), that its "every route
delegates to a service" pattern was an over-generalization, that the already-cloned repo was
the intended submission target, and that using `python3`/`.venv` was an acceptable substitute
for the exact setup commands. Forcing it to name these — then having it read the tests to
resolve the load-bearing ones — is what turned assumed bugs into confirmed ones (and cleared
#3). The specific corrections that followed:

1. **Its static reading of the search bug (#3) was wrong.** From reading the
   `outerjoin(song_tags)`, the AI confidently predicted search would return duplicate rows
   for multi-tag songs. When I actually ran `pytest`, that test **passed** — the legacy
   `db.session.query()` API auto-deduplicates entity rows by primary key, so the join
   fan-out never surfaces. *Running the code disproved a confident static diagnosis*, and
   that's precisely why I dropped #3 and chose #4 instead.
2. **Its first reproduction script for #4 crashed.** The AI's initial repro tried to add a
   *fresh* song via `add_to_playlist`, which threw `NOT NULL constraint failed:
   playlist_entries.position`. It hadn't anticipated that path. Debugging that crash
   uncovered a *separate latent bug* (documented at the end) — but the point stands: the
   first AI-written reproduction didn't work and had to be fixed.
3. **It overstated an architectural pattern.** The AI's first draft of the codebase map
   claimed "every route delegates to a service." Reading the code myself, I found `get_user`
   in `routes/users.py` queries the DB inline. I had the claim corrected (see section 3).
4. **It treated docstrings as the spec.** Early on it labeled things "bugs" purely from
   docstring-vs-code mismatches. I made it reconcile against the actual test suite before
   trusting those calls — the tests, not the prose, are ground truth.
5. **I imposed the debugging discipline, not the AI.** Left to its own pace it batched all
   three reproductions together; the "reproduce one bug fully before starting the next"
   workflow was a constraint I applied, and it produced more accurate, fresher docs.

### Division of labor
The AI generated the reproduction scripts, `tests/test_notifications.py`, this document, and
the small per-bug fix edits. I directed which bugs to pursue, defined what "root cause" had
to mean for each, and verified every diagnosis by reading the code and re-running the
reproduction before accepting it. The pattern that consistently worked: **AI explains code
I've found → I verify by reading and running → then fix.** Asking it to diagnose *before*
I'd read the relevant code reliably produced plausible-but-unverified answers.

---

## 1. The main files and what each one does

### `app.py` — application factory + DB handle
Defines the shared `db = SQLAlchemy()` object and a `create_app(config=None)` factory.
The factory configures the SQLite URI (`DATABASE_URL` env or `sqlite:///mixtape.db`),
calls `db.init_app(app)`, registers the four route blueprints under URL prefixes
(`/songs`, `/playlists`, `/users`, `/feed`), and runs `db.create_all()`.
Because `db` is created here and imported everywhere else, the app **must** be started
with `FLASK_APP=app:create_app flask run` — running `python app.py` double-imports the
module and triggers a SQLAlchemy "table already defined" error.

### `models.py` — the data layer (6 models + 3 association tables)
All SQLAlchemy models plus a `generate_uuid()` helper. Every primary key is a
**UUID string** (`db.String(36)`), so record IDs look like
`6ff52d94-0b03-4226-…`, not `1`. Each model exposes a `to_dict()` that is the *only*
serialization boundary to the API.

**Models:**
- **`User`** — `username`, `email`, plus two denormalized streak fields:
  `listening_streak` and `last_listened_at`. Has a self-referential `friends`
  relationship through the `friendships` join table. (`to_dict()` deliberately omits
  `email` and `created_at`.)
- **`Song`** — `title`, `artist`, `album`, `genre`, and importantly `shared_by` (the user
  who contributed the song) and `share_note`. This `shared_by` field is what makes
  notifications possible.
- **`Tag`** — a simple named label, linked to songs many-to-many.
- **`ListeningEvent`** — an append-only log row: *"user X listened to song Y at time T."*
  This event log is the backbone of both the feed and the streak.
- **`Rating`** — *"user X scored song Y from 1–5."* Has a `UniqueConstraint(user_id,
  song_id)` so a user has at most one rating per song. **Note:** ratings are their own
  model, *not* a column on `Song`.
- **`Playlist`** — `name`, `created_by`, `is_collaborative`. Songs are attached via the
  `playlist_entries` association.
- **`Notification`** — an inbox row for a user: `notification_type`, `body`, and a
  `read` boolean flag.

**Association tables (this is where the interesting structure lives):**
- `friendships` — User ↔ User (directional: `user_id` → `friend_id`).
- `song_tags` — Song ↔ Tag.
- `playlist_entries` — Playlist ↔ Song, **with extra columns**: `position` (explicit
  ordering — songs in a playlist have a real position, not just insertion order),
  `added_by`, and `added_at`. Provenance and ordering live on the *join row*, not on the
  Song.

### `routes/` — HTTP layer (thin blueprints)
Four blueprints, one per feature area. Each route does the same three things and nothing
more: parse `request` JSON / query args, validate required fields are present, call **one**
service function, and translate a service-raised `ValueError` into a `404`/`400` JSON
response. No business logic and no direct DB writes live here.
- `routes/songs.py` — `/search`, `GET /<id>`, `POST /<id>/rate`, `POST /<id>/listen`.
- `routes/playlists.py` — `POST /`, `GET /<id>`, `GET /<id>/songs`, `POST /<id>/songs`.
- `routes/users.py` — `GET /<id>`, `GET /<id>/streak`, `GET /<id>/notifications`,
  `POST /notifications/<id>/read`.
- `routes/feed.py` — `GET /<user>/listening-now`, `GET /<user>/activity`.

### `services/` — business logic layer (the brains)
All rules, all queries, all `db.session.commit()` calls. Services raise `ValueError` on
bad input and return either model instances or already-serialized dicts.
- `services/streak_service.py` — records listening events and maintains the consecutive-day
  streak (`record_listening_event`, `update_listening_streak`, `get_streak`).
- `services/feed_service.py` — builds the "friends listening now" (last 24h, one entry per
  friend) and "activity" (latest N, unfiltered) feeds by querying friends' `ListeningEvent`s.
- `services/notification_service.py` — creates notifications, adds songs to playlists
  (`add_to_playlist`), rates songs (`rate_song`), and reads/marks notifications.
- `services/playlist_service.py` — creates and reads playlists and their ordered songs.
- `services/search_service.py` — case-insensitive title/artist search, and single-song
  fetch.

### `seed_data.py` — test-data loader
Populates the DB with 5 users, 13 songs, 3 playlists, 10 tags (and friendships / events)
so the endpoints return meaningful data. Run once with `python seed_data.py`.

### `tests/` — pytest suite pinning expected behavior.

---

## 2. Data flow — sharing a song into a playlist triggers a notification

This is the clearest example of the notification side effect. **Sharing** is the act of a
user contributing a song (recorded as `Song.shared_by`); the notification fires when
*someone else* later interacts with that shared song — here, by adding it to a playlist.

**Request:** `POST /playlists/<playlist_id>/songs` with body
`{"song_id": ..., "added_by": ...}`.

1. **Route** — `add_song()` in `routes/playlists.py`. Parses `song_id` and `added_by`,
   returns `400` if either is missing, then calls
   `notification_service.add_to_playlist(playlist_id, song_id, added_by)`.
   (Note the route imports this from `notification_service`, not `playlist_service` —
   because adding a song is the operation that can *notify*.)

2. **Service** — `add_to_playlist()` in `services/notification_service.py`:
   - Loads the `Song`, the adding `User`, and the `Playlist`; raises `ValueError`
     (→ route `400`) if any is missing.
   - Appends the song to `playlist.songs` (writing a `playlist_entries` row) and commits —
     but only `if song not in playlist.songs`, so re-adding is idempotent.
   - **The notification trigger:** `if song.shared_by != added_by_user_id`, it calls
     `create_notification(user_id=song.shared_by, type="song_added_to_playlist", body=...)`.
     The notification is addressed to the song's **original sharer**, and is skipped if the
     sharer added their own song (you don't get notified about your own action).

3. **Notification write** — `create_notification()` inserts a `Notification` row for the
   sharer and commits.

4. **Read side (later, separate request):** the sharer calls
   `GET /users/<id>/notifications` → `users.py` → `get_notifications()` →
   returns their notifications newest-first. `POST /notifications/<id>/read` flips the
   `read` flag.

The **rating** feature follows the exact same shape:
`POST /songs/<id>/rate` → `rate_song()` validates score 1–5, upserts a `Rating`
(updates in place if one already exists, thanks to the unique constraint)…
> *Design note I noticed:* `rate_song()` persists the `Rating` but, unlike
> `add_to_playlist()`, it does **not** currently create a notification for the sharer,
> even though `notification_service` is clearly built to. So "rate a song" writes data but
> is silent — an asymmetry worth confirming against the intended spec.

**Feed flow (for contrast):** there is no "post to feed" write at all. A song enters user
A's feed purely because a **friend** of A hit `POST /songs/<id>/listen`
(→ `record_listening_event` writes a `ListeningEvent`), and `feed_service` later *derives*
the feed by querying friends' events within a 24h window. The feed is a **projection of the
event log**, not stored state.

---

## 3. Patterns I noticed in how the app is organized

1. **Three-layer separation: routes → services → models.** Almost every route delegates
   immediately to a single service function: routes own `request`/`jsonify`, services own
   all queries and every `commit()` and never touch Flask's request/response objects, and
   models are pure data + `to_dict()`. (The one exception is `get_user` in
   `routes/users.py`, which does a trivial `db.session.get(User, ...)` inline rather than
   through a service — so the convention is dominant but not absolute.) Corollary for
   debugging: business bugs live in `services/`, not in the thin routes — which is exactly
   where all three bugs I fixed turned out to be.

2. **Errors flow via `ValueError`, translated at the boundary.** Services `raise
   ValueError("… not found")`; routes catch it and map to `404` (reads) or `400` (writes).
   There is no custom exception hierarchy and no HTTP status logic inside services.

3. **The event log is the source of truth; feeds and streaks are computed from it.** A
   single `ListeningEvent` write feeds two very different *read-time* derivations — the
   streak (consecutive calendar days) and the friend feed. Neither keeps its own copy of
   "what happened"; the streak is merely cached onto the `User` for convenience.

4. **Notifications are a side effect of *others'* interactions, addressed to the sharer.**
   The recurring idiom is: load the actors, do the mutation, then
   `if actor != song.shared_by: create_notification(...)`. `shared_by` is the pivot the
   whole social loop turns on.

5. **Join tables carry data, not just links.** `playlist_entries` adds `position`,
   `added_by`, `added_at` — ordering and provenance are first-class columns on the
   relationship, which is why playlist order is explicit rather than insertion-based.

6. **UUID string PKs + `to_dict()` as the exposure boundary.** IDs are UUID strings
   (so `/users/1` correctly 404s), and the API only ever exposes the fields each model's
   `to_dict()` chooses (e.g. `User.to_dict()` hides `email`).

7. **App-factory pattern with a shared `db`.** `create_app()` enables clean config
   overrides for tests, at the cost of the import discipline that forces the
   `FLASK_APP=app:create_app flask run` startup command.

---

## Root Cause Analysis

I fixed three of the five open issues: **#1 (streak resets), #5 (last playlist song
missing), and #4 (rating doesn't notify)**. Each was reproduced before any fix code was
written, fixed with the smallest targeted change, regression-checked, and committed
separately.

> Note on issue selection: I chose #4 over #3 (search duplicates) because #3's test
> (`test_search_no_duplicates_multi_tag_song`) **already passes** — the legacy
> `db.session.query()` API auto-deduplicates full-entity rows by primary key, so the
> join fan-out never surfaces as duplicate results. #3 could not be reproduced as a
> failing test, so I picked a bug I could demonstrate red→green (or via a clear
> before/after). My three also span three distinct root-cause families:
> time-boundary logic (#1), query result-set cardinality (#5), and a missing
> side-effect (#4).

### Issue #1 — "My listening streak keeps resetting"

**How I reproduced it.** In an isolated in-memory DB I called
`update_listening_streak(user, saturday)` then `update_listening_streak(user, sunday)`
using fixed dates (`2024-06-15` Saturday → `2024-06-16` Sunday) so I controlled which
weekday "now" was. The streak went `1 → 1` instead of the expected `1 → 2`. As a control,
a Monday→Tuesday pair on a fresh user correctly produced `2`, which isolated the failure to
Sunday specifically. The existing test `test_streak_increments_on_sunday` also failed
(`assert 1 == 2`), confirming the same behavior.

**How I found the root cause.** The README issue table pointed at
`services/streak_service.py`. I read `update_listening_streak()` top-down. The function has
exactly three outcomes — start at 1, increment, or reset — so I focused on the single branch
that *increments* on a consecutive day, at line 73:
`elif days_since_last == 1 and today.weekday() != 6:`. The `and today.weekday() != 6` clause
was the only thing referencing a weekday, and none of the documented streak rules mention
weekdays at all. I confirmed with `datetime(2024,6,16).weekday() == 6` that `6` is Sunday —
so on Sundays this condition is `False` and control falls through to the `else` that resets
the streak. That was the moment it went from "suspicious area" to "specific cause."

**The root cause.** Python's `datetime.weekday()` returns `6` for Sunday. The consecutive-day
increment branch had an extra guard, `and today.weekday() != 6`, that excluded Sundays. So
when a user listened yesterday and today happened to be Sunday, the `days_since_last == 1`
increment was skipped and execution fell into the `else` branch, which sets
`user.listening_streak = 1`. Any streak that crossed into a Sunday was silently reset to 1,
regardless of how many consecutive days preceded it. The weekday check had no basis in the
streak rules — it was simply erroneous logic.

**My fix and side-effect check.** I removed the spurious clause, changing line 73 to
`elif days_since_last == 1:` — the smallest change that restores "listened yesterday →
increment" for every day of the week. I did not touch the same-day (`== 0`) or gap
(`else`) branches. Regression check: the full `test_streaks.py` suite passes 5/5 (was 4/5),
covering **both sides of the boundary** — consecutive-day increment (now including Sunday),
same-day no-double-count, and skipped-day-still-resets. The full suite went from 3 failed to
2 failed, with the remaining 2 failures belonging to the untouched Issue #5.

### Issue #5 — "The last song in a playlist never shows up"

**How I reproduced it.** Against the real seeded database I queried the `playlist_entries`
join table directly to get each playlist's true song count, then compared it to
`get_playlist_songs(playlist_id)`. All three seeded playlists had 7 entries but the function
returned 6 — consistently one short. The two existing tests
(`test_playlist_returns_all_songs`, expecting 5 but getting 4, and
`test_playlist_returns_songs_in_order`) failed with the same off-by-one, confirming it
wasn't specific to the seed data.

**How I found the root cause.** Starting from the route in `routes/playlists.py`
(`GET /<id>/songs` → `get_songs()`), I followed the single call it makes into
`services/playlist_service.py::get_playlist_songs()`. I read the function line by line. The
SQL query is correct — it joins `playlist_entries`, filters by `playlist_id`, and orders by
`position` ascending, so `songs` is the complete, correctly ordered list. The bug had to be
after the query. The return statement was
`return [song.to_dict() for song in songs[:-1]]`. The `[:-1]` slice was the moment of
certainty: it means "every element except the last," so the query fetching all N songs was
immediately truncated to N-1. The function's own docstring says it "returns all songs in the
playlist," so the code directly contradicted its stated contract.

**The root cause.** The list comprehension sliced the result with `songs[:-1]`, which drops
the final element of the list. Because the songs were ordered by ascending `position`, the
dropped element was always the song with the highest position — i.e. the last song in the
playlist. For a playlist of N songs the endpoint returned N-1; for a 1-song playlist it
returned an empty list. Nothing raised an error, so the response looked internally
consistent (its `count` matched the truncated list) while silently omitting a song.

**My fix and side-effect check.** I removed the slice, changing the return to
`return [song.to_dict() for song in songs]`. This is the minimal change — the query was
already correct, so only the erroneous truncation needed removing. Side-effect check across
**both sides of the boundary**: the empty-playlist case (`test_empty_playlist_returns_empty_list`)
still returns `[]` without error (previously `[][:-1]` also produced `[]`, so that path was
unaffected); a **1-song** playlist now correctly returns that one song (it returned `[]`
before the fix); and the full 5-song playlist returns all 5 in `position` order. The entire
test suite passes 13/13.

### Issue #4 — "I got notified when a friend added my song to a playlist but not when they rated it"

**How I reproduced it.** In an isolated in-memory DB I created a `sharer` and a `friend`, and
a `song` with `shared_by = sharer`. I called `rate_song(friend.id, song.id, 5)` and then
`get_notifications(sharer.id)` — the sharer had **0** notifications. As a control on the same
data I exercised the playlist path (`add_to_playlist` with the song already in the playlist,
to isolate just the notify step), and the sharer's notification count went `0 → 1`. That
side-by-side confirmed the playlist path notifies and the rating path does not.

> Repro aside: my first attempt to run `add_to_playlist` on a *fresh* song crashed with
> `NOT NULL constraint failed: playlist_entries.position`, because that function uses
> `playlist.songs.append(song)` which doesn't populate the join table's `position`/`added_by`
> columns. That is a **separate latent bug** (noted below), not issue #4; I worked around it
> in the repro by pre-inserting the join row with a position.

**How I found the root cause.** The issue names `notification_service.py`. Rather than start
from the rating route, I read the two sibling functions in that file that represent "friend
interacts with your song": `add_to_playlist()` and `rate_song()`. `add_to_playlist()` ends
with a `create_notification(...)` call guarded by `if song.shared_by != added_by_user_id`.
I then read `rate_song()` end to end: it validates the score, loads the song and rater,
upserts the `Rating`, commits, and returns — with **no call to `create_notification`
anywhere**. The certainty came from that direct comparison: the notify step wasn't
mis-conditioned or mis-targeted, it was entirely absent from `rate_song`, while its sibling
had it.

**The root cause.** `rate_song()` only persisted the `Rating` row; it never created a
`Notification` for the song's sharer. Unlike `add_to_playlist()` — which notifies
`song.shared_by` after mutating state — `rate_song()` had no notification logic at all, so
rating a song was silent. The two features were meant to be parallel ("a friend interacted
with your shared song → you get notified"), but only one half was implemented.

**My fix and side-effect check.** After the `db.session.commit()` that saves the rating, I
added a `create_notification(user_id=song.shared_by, notification_type="song_rated", body=…)`
call, guarded by `if song.shared_by != user_id` so a user rating their own shared song is not
notified — exactly mirroring the guard `add_to_playlist()` uses. The function still returns
the `Rating` object, so the existing `POST /songs/<id>/rate` response is unchanged. I added
`tests/test_notifications.py` with two cases: rating a friend's song creates exactly one
`song_rated` notification for the sharer (red before the fix, green after), and rating your
*own* song creates none (verifies the guard). Regression check: the full suite passes 15/15
(13 prior + 2 new); the score-validation and upsert branches of `rate_song` were left
untouched.

---

## Additional bug noticed (not one of my three fixes)

While reproducing issue #4 I found a genuine defect in `add_to_playlist()`
(`services/notification_service.py`): it adds songs via the relationship
`playlist.songs.append(song)`, which inserts a `playlist_entries` row **without** the
`position` or `added_by` values. Because both columns are `NOT NULL`, adding a song that
isn't already in the playlist raises `IntegrityError: NOT NULL constraint failed:
playlist_entries.position` — so `POST /playlists/<id>/songs` would 500 for any genuinely new
song. This is outside the five tracked issues and outside my three chosen fixes, so I left it
unchanged, but it is worth a follow-up: the insert should go through an explicit
`playlist_entries.insert()` with a computed `position` (e.g. current max + 1) and `added_by`,
the way `seed_data.py` and the tests populate the table.
