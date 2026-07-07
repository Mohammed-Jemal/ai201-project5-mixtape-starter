
# Project 5 Submission: Mixtape Bug Hunt

## AI Usage Section
I utilized AI tools as a collaborative debugging partner to help in codebase navigation and isolate tricky framework behaviors. Specifically, the AI assisted in tracing out the SQLAlchemy database entity mappings in `models.py` and clarifying Python's 0-indexed `datetime.weekday()` behavior for Sunday constraints. While the AI was highly effective at clarifying how execution flows from the route layer down to the services layer, I manually verified each root cause by running `pytest` locally to catch the exact assertion failures before applying the targeted logic fixes.

## Codebase Map
* **app.py**: Configures the Flask application factory, registers the blueprints, and initializes the SQLAlchemy database instance.
* **models.py**: Defines the application core data models (`User`, `Song`, `Playlist`, `Notification`, `Rating`) and sets up relational associations, including the `playlist_entries` join table.
* **routes/**: Contains the blueprint controllers (`songs.py`, `playlists.py`, `users.py`, `feed.py`) that handle HTTP input sanitization, parsing, and JSON response formatting.
* **services/**: Houses the core business and domain logic layer where data filtering, tracking updates, and transactions take place.

### Data Flow Example 
1. A client triggers a `POST` request to `/songs/<song_id>/rate`.
2. The controller route in `routes/songs.py` parses the incoming `score` and `user_id`.
3. The route delegates the business action directly to `rate_song()` inside `services/notification_service.py`.
4. The service layer queries the database via SQLAlchemy, updates or creates a `Rating` record, dispatches a relevant `Notification` to the song's original sharing user, and commits the transaction to the database.


## The first issue: My listening streak keeps resetting

### Firest step reproducing:
 I ran the command pytest test/test_streaks.py in the terminal. the test suite failed on 'test_streak_increments_on_sunday' with an 'Assertion error assert 1==2' This showed that when transitioning a consecutive listening event from saturday to sunday, the streak reset to 1 instead of incrementing.

### How i found the root cause:
I navigated to service/strak_service.py and inspected the update_listening_streak function. I tracked the condition handling consecutive days (days_since_last==1) and noticed a hardcoded condition checking if the day was a sunday (today.weekday() !=6)

### The root cause:
In python datetime module '.weekday()' returns '6' for sunday. line 75 of'services/streak_service.py' contained an extra safety guard: 'elif days_since_last==1 and today.weekday() !=6:' This means that if a user listened to music on consecutive days and the current day was sunday, the condition evaluated to 'False', then the streak increment and falling into the 'else' block which reset streak back to 1.

### What i fixed:
I removed the restrictive 'and today.weekday() !=6' check from line 75 leaving it as clean 'elif days_since_last ==1:' This will increament the streaks continuously across any day in the week. Then i ran again to verify and all the tests passed.

## The second issue: Friend listening now shows people from yesterday

### How I found the root cause:
I inspect services/feed_service.py where 'Recent_threshold' is defined at the begining of the file. says 'timedelta(hours=24)' which is applied to the filtering query inside 'get_freinds_listening_now'.

### The root cause:
24 hour window is very far for a live feature intended to show who is actively listening to a song right now. this time spam cause users to see tracks played yesterday mixed into active live feeds.

### How i fix it and side-effect check
I modified line 13 of 'services/feed_service.py' to use a real-time tracking threshold: 'RECENT_THRESHOLD= timedelta(minutes=15). I ran the blanket test suite using 'pytest' to verify that updating this global constant did not broken.

## The fifth issue: The last song never shows up/returned

### How i reproduced the bug
I ran the command 'pytest tests/test_playlists.py' in the terminal. the test suite failed on  'test_playlist_returns_all_songs' with a an error 4==5' and on 'test_playlist_returns_songs_in_order' showing that the fifth song was missing.

### How i found the root cause:
I inspected 'services/playlist_service.py' and traced down the get_playlist_songs' function to check how the query list is processed and returned.

### The root cause:
on line 66 of 'services/playlist_service.py' the return statement used an explicit list slice: 'return[song.to_dict() for song in songs[:-1]]' the [:-1] slice off the very last item from the collection, causing the function to omit the final song in the playlist.

### How i fix and check
I removed the [:-1] slice and change the returned statement to 'return [song.to_dict() for song in songs], then i reran the code and verified that all 3 playlist tests pass successfully.

# ====================For Extra credit============================
## The third issue: The same song keeps showing up twice in search

### How I reproduce it:
By code inspection of 'services/search_service.py', The search_songs query performs a direct '.outerjoin()' with the 'song_tags' association table without deduplicating the core entity instances.

### How I found the root cause:
I inspected the SQLAlchemy chain inside 'search_songs'. joining a many to many relationship table creates multiple result rows if a single song matches multiple tag records.

### The root cause:
a single song can have multiple tags, joining 'song' with song_tags' return multiple database rows for the same song. without an explicit uniqueness modifier SQLAlchemy maps every row to an entity instance. resulting in duplicate entries for songs in the final list.

### How I fix and check
I added '.distinct()' modifier to the query chain right before .all(). this instructs the SQL layer to give unique records for the root 'song' selection. I verified the change by raning pytest tests/test_search.py and successfully passed.