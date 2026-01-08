# DebtMate

DebtMate is a lightweight Flask app for tracking shared purchases and who owes what. It is built for small groups who want a clean ledger without spreadsheets.

## Features

- Simple signup/login flow
- Track purchases between friends
- Per-friend balances
- Friend requests
- Category-based analytics
- JSON endpoints for quick actions

## Tech stack

- Python 3.10+
- Flask, SQLAlchemy, Flask-WTF
- SQLite by default (swap via `DATABASE_URL`)

## Quick start

### Using pip

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python init_db.py
python main.py
```

### Using Poetry

```bash
poetry install
poetry run python init_db.py
poetry run python main.py
```

Open `http://localhost:8080`.

## Environment variables

- `SECRET_KEY` (required in production)
- `DATABASE_URL` (defaults to `sqlite:///purchase_tracker.db`)
- `APP_ENV` (`development` or `production`)
- `SESSION_COOKIE_SECURE` (`true`/`false`)
- `PORT` (defaults to `8080`)

Create a `.env` from the example:

```bash
copy .env.example .env
```

## Production deployment

Use a WSGI server such as Gunicorn:

```bash
gunicorn -w 4 -b 0.0.0.0:8080 wsgi:app
```

If you run behind a reverse proxy, terminate TLS there and set `SESSION_COOKIE_SECURE=true`.

## Development notes

- The database is created on startup if it does not exist.
- Changing the schema requires recreating the SQLite database (or adding migrations).

## License

MIT. See `LICENSE`.
