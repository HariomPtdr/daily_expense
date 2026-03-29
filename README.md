# Spendly — Personal Expense Tracker

A lightweight Flask application for tracking daily expenses. Log transactions, understand spending patterns, and take control of your finances.

## Tech Stack

- **Backend**: Flask 3.1.3 (Python)
- **Database**: SQLite
- **Frontend**: HTML templates + custom CSS, vanilla JS
- **Testing**: pytest + pytest-flask

## Project Structure

```
expense-tracker/
├── app.py              # Flask application & routes
├── database/
│   └── db.py           # Database setup (get_db, init_db, seed_db)
├── requirements.txt    # Python dependencies
├── static/
│   ├── css/style.css   # Design system (variables, reset, layout, responsive)
│   └── js/main.js     # Client-side JavaScript
└── templates/
    ├── base.html       # Shared layout (navbar, footer, fonts)
    ├── landing.html    # Marketing landing page
    ├── login.html      # Sign in page
    └── register.html   # Registration page
```

## Setup

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # on Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Initialize database
python -c "from database.db import init_db, seed_db; init_db(); seed_db()"

# Run the app
python app.py
```

The app runs at `http://localhost:5001`

## Routes

| Route | Description |
|---|---|
| `/` | Landing page |
| `/register` | Create a new account |
| `/login` | Sign in to your account |
| `/logout` | End session |
| `/profile` | User profile page |
| `/expenses/add` | Add a new expense |
| `/expenses/<id>/edit` | Edit an existing expense |
| `/expenses/<id>/delete` | Delete an expense |

## Design

Spendly uses a refined editorial aesthetic:

- **Fonts**: DM Serif Display (headings) + DM Sans (body)
- **Colors**: Deep ink tones with forest green accent (`#1a472a`) and warm amber (`#c17f24`)
- **Layout**: Sticky navbar, responsive two-column hero, card-based features, full-width footer

## Development

Tests live alongside the app using pytest-flask. Database functions (`get_db`, `init_db`, `seed_db`) are defined as stubs in `database/db.py` and implemented as part of the course workflow.
