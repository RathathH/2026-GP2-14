# YouTube Updates

Scripts that collect new YouTube comments for each game and re-analyze them with the toxicity model, so game risk scores stay up to date.

- `process_all_games.py` — fetches comments for all games, runs the model and updates the risk scores in the database
- `youtube_comments.py` — YouTube Data API v3 helper used by the script above
- `key_api.example` — example of how to provide the API key (`YOUTUBE_API_KEY`)

These are the GP2 versions of the scripts. The same files are used by the AI service in `Dir'a Platform Implementation/py/`.
