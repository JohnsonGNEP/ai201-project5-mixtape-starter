# Mixtape Submission

## AI Usage

I used Codex to help orient around the repository, read the project brief, trace routes into the service layer, run the regression tests, and identify the specific boundary cases involved in the known bugs. I verified the suggested diagnoses by reading the affected service files and running the tests before making changes.

## Codebase Map

`app.py` builds the Flask app, configures SQLAlchemy, registers the route blueprints, and creates the database tables.

`models.py` defines the SQLAlchemy data model: `User`, `Song`, `ListeningEvent`, `Rating`, `Playlist`, `Notification`, `Tag`, plus association tables for friendships, song tags, and playlist entries.

`routes/` contains thin Flask controllers. The routes parse request data, call service functions, and format JSON responses.

`services/` contains the application behavior. Streak updates live in `streak_service.py`, feed queries in `feed_service.py`, search in `search_service.py`, playlist creation and retrieval in `playlist_service.py`, and notification/rating behavior in `notification_service.py`.

`seed_data.py` populates the local database with sample users, friendships, songs, playlists, ratings, listening events, and notifications.

`tests/` contains regression tests for streak, search, and playlist behavior.

Data flow example: when a user listens to a song, `POST /songs/<song_id>/listen` in `routes/songs.py` reads the `user_id` from the JSON body and calls `record_listening_event()` in `services/streak_service.py`. That service loads the user, creates a `ListeningEvent`, calls `update_listening_streak()` with the current UTC time, commits the transaction, and returns the event so the route can serialize it.

Pattern noticed: routes avoid business logic and delegate to services. Services perform database reads and writes, and models expose `to_dict()` helpers for route responses.

## Milestone 2 Reproduction Plan

Before fixing any issue, reproduce it and write the reproduction notes in the relevant root cause analysis entry.

Issue #1, listening streak resets on Sunday: call `update_listening_streak()` for a user on Saturday, then call it again on Sunday. Before the fix, the streak remains or resets to `1` instead of incrementing to `2`.

Issue #3, duplicate search results: create or use a song that can be reached by more than one search path, especially a song with multiple tags or multiple matching joins, then search by title or artist and count unique song IDs in the response.

Issue #5, last playlist song missing: create a playlist with several ordered entries, call `get_playlist_songs()`, and compare the returned count and titles against the inserted playlist entries.

## Root Cause Analysis Entries

Fill these out as each bug is fixed and committed:

### Issue #

How I reproduced it:

How I found the root cause:

The root cause:

My fix and side-effect check:

### Issue #1: My listening streak keeps resetting

How I reproduced it:
I reproduced the bug by using the streak test case for a user who listens on Saturday and then listens again on Sunday. I called `update_listening_streak()` with a Saturday datetime first, then with the following Sunday datetime. Before the fix, the streak stayed at `1` instead of increasing to `2`.

How I found the root cause:
I traced the feature from `POST /songs/<song_id>/listen` in `routes/songs.py` to `record_listening_event()` and then `update_listening_streak()` in `services/streak_service.py`. The suspicious logic was the condition that checked whether exactly one day had passed, but also excluded Sundays.

The root cause:
The code only incremented the streak when `days_since_last == 1 and today.weekday() != 6`. In Python, `weekday()` returns `6` for Sunday, so listening on Sunday after listening on Saturday was treated like a broken streak even though it was a consecutive calendar day.

My fix and side-effect check:
I removed the Sunday exclusion and changed the condition to increment whenever `days_since_last == 1`. I checked that same-day listening still does not double count, skipped days still reset the streak, and the test suite passes.

### Issue #3: The same song keeps showing up twice in search

How I reproduced it:
I reproduced the bug by searching for a song that has multiple tags, such as "Crown Heights Anthem". The seed data and tests create songs with multiple entries in the `song_tags` association table. Before the fix, the search query could return the same song more than once because the query joined against the tags table.

How I found the root cause:
I traced the search endpoint from `GET /songs/search?q=...` in `routes/songs.py` to `search_songs()` in `services/search_service.py`. The search function queried `Song` but also performed an `outerjoin()` against `song_tags`, even though the search filter only checked song title and artist. That made the join unnecessary and suspicious.

The root cause:
The search query joined `Song` to `song_tags`, which can create multiple database rows for the same song when a song has multiple tags. Since the search was not actually filtering by tag, the join only increased the chance of duplicate song results without adding useful behavior.

My fix and side-effect check:
I removed the unnecessary `song_tags` join and added `.distinct()` to make the search result unique by song. I checked that songs with no tags, one tag, and multiple tags still appear correctly, and that searches with no match still return an empty list. The full test suite passes.

### Issue #5: The last song in a playlist never shows up

How I reproduced it:
I reproduced the bug by creating a playlist with five ordered songs and calling `get_playlist_songs()`. Before the fix, the function returned only four songs. The missing song was always the final song in the playlist order.

How I found the root cause:
I traced the playlist endpoint from `GET /playlists/<playlist_id>/songs` in `routes/playlists.py` to `get_playlist_songs()` in `services/playlist_service.py`. The database query correctly loaded the songs ordered by `playlist_entries.position`, so I looked at the return value. The function returned `songs[:-1]`, which intentionally slices off the last item.

The root cause:
The query was correct, but the return statement used Python slicing that excluded the final list element. `songs[:-1]` means "all songs except the last one", so every playlist response dropped the last song even though it existed in the database.

My fix and side-effect check:
I changed the return statement to serialize all songs with `songs` instead of `songs[:-1]`. I checked that a five-song playlist now returns all five songs in order, and that an empty playlist still returns an empty list. The full test suite passes.