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
