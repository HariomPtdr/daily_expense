# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Spendly is a Flask-based personal expense tracker with SQLite, vanilla JS, and custom CSS. The database layer (`database/db.py`) contains stub functions that need to be implemented.

## Commands

```bash
# Install dependencies
pip install -r requirements.txt

# Initialize database (run after implementing db.py stubs)
python -c "from database.db import init_db, seed_db; init_db(); seed_db()"

# Run development server (port 5001)
python app.py

# Run tests
pytest
```

## Architecture

- **app.py** — Flask app with all routes defined here (some are stubs returning placeholder strings)
- **database/db.py** — Stub file for `get_db()`, `init_db()`, and `seed_db()` — these are implemented in the course workflow
- **templates/** — Jinja2 templates extending `base.html`
- **static/** — CSS and vanilla JS (no frontend framework)

## Notes

- The virtual environment uses `venv/` (already present but not committed)
- Database functions are stubs — calling `init_db()`/`seed_db()` will fail until implemented
- Tests use pytest-flask and live alongside the app
