# DIR'A Platform Implementation

Source code of the DIR'A website and its AI service.

## Structure

| Path | Contents |
|---|---|
| `*.html` | Website pages (home, games, game details, reports, admin and employee pages, …) |
| `style.css`, `rtl.css`, `style.rtl.css`, `guardian*.css` | Styles (LTR and Arabic RTL) |
| `js/` | Front-end scripts, including `i18n.js` / `i18n-ar.js` for the English–Arabic switch |
| `api/` | PHP back-end endpoints (auth, games, reports, admin, notifications, email, AI client) |
| `api/setup_users_if_needed.sql` | Database setup for user tables |
| `py/` | Python AI service: `comment_api.py` (Flask API), `process_all_games.py`, `youtube_comments.py` |
| `model/final_multilabel_model/` | Model config and tokenizer (weights are stored with Git LFS / on Hugging Face) |
| `images/` | Logos, team photos and page graphics |
| `Dockerfile` | Website image (PHP 8.3 + Apache) |
| `Dockerfile.ai` | AI service image (Python 3.11 + Gunicorn) |
| `requirements.txt` | Python dependencies for the AI service |

## Environment variables

Secrets are never stored in the code; they are read from environment variables.

- Database: `MYSQLHOST`, `MYSQLPORT`, `MYSQLUSER`, `MYSQLPASSWORD`, `MYSQLDATABASE`
- Email (Brevo): `BREVO_API_KEY`
- AI service: `AI_API_KEY`, `ADMIN_TASK_TOKEN`, `MODEL_PATH`
- YouTube: `YOUTUBE_API_KEY`

## Running

**Website**
```
docker build -t dira-web -f Dockerfile .
docker run -p 8080:80 dira-web
```

**AI service**
```
docker build -t dira-ai -f Dockerfile.ai .
docker run -p 8000:8000 dira-ai
```
