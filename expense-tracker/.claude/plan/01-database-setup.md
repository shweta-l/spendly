# Plan: Step 1 — Database Setup

## Context
Spendly's data layer is still a stub (`expense-tracker/database/db.py` contains only comments). The spec at `expense-tracker/.claude/specs/01-database-setup.md` asks for a working SQLite layer (`get_db`, `init_db`, `seed_db`) wired into app startup, because every later step (auth, profile, expenses) depends on it. When this is done, starting the app creates the DB file, both tables, and a demo user with 8 expenses. Running it again adds no duplicates.

**First execution step:** save a copy of this plan to `expense-tracker/.claude/plan/01-database-setup.md`, next to the existing `.claude/specs/` folder, as the user asked.

## Files to change
- `expense-tracker/database/db.py`: replace the stub with the full implementation
- `expense-tracker/app.py`: add the import and startup calls
- `.gitignore` (repo root): add `*.db`. CLAUDE.md says the DB file is gitignored, but right now only `db.sqlite3` is ignored, so `expense_tracker.db` would get committed.

No new packages. Use only `sqlite3` (standard library) and `werkzeug.security` (already installed).

## `database/db.py`
- `DB_PATH = os.path.join(os.path.dirname(os.path.dirname(os.path.abspath(__file__))), "expense_tracker.db")`. The DB goes in `expense-tracker/`, which is the project root. Building the path from `__file__` means it doesn't depend on which folder the app is started from. The name matches CLAUDE.md.
- `CATEGORIES = ["Food", "Transport", "Bills", "Health", "Entertainment", "Shopping", "Other"]`: a module constant that later steps (add/edit expense forms) can reuse.
- `get_db()`: runs `sqlite3.connect(DB_PATH)`, sets `conn.row_factory = sqlite3.Row`, runs `conn.execute("PRAGMA foreign_keys = ON")`, and returns the connection. Each call opens a new connection, so the pragma is on for every connection.
- `init_db()`: one `executescript` with two `CREATE TABLE IF NOT EXISTS` statements:
  - `users(id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT NOT NULL, email TEXT NOT NULL UNIQUE, password_hash TEXT NOT NULL, created_at TEXT DEFAULT (datetime('now')))`
  - `expenses(id INTEGER PRIMARY KEY AUTOINCREMENT, user_id INTEGER NOT NULL REFERENCES users(id), amount REAL NOT NULL, category TEXT NOT NULL, date TEXT NOT NULL, description TEXT, created_at TEXT DEFAULT (datetime('now')))`
  - Commit, then close.
- `seed_db()`:
  - Run `SELECT COUNT(*) FROM users`. If the count is above 0, close and return early.
  - Insert the demo user with parameters `("Demo User", "demo@spendly.com", generate_password_hash("demo123"))` and keep `cursor.lastrowid`.
  - Build 8 expenses using `date.today().replace(day=d).isoformat()` with days 1, 3, 5, 8, 12, 15, 20, 25. These days exist in every month and are always in YYYY-MM-DD format. The amounts are floats, all 7 categories appear, and Food appears twice.
  - Insert them with `executemany` and `?` placeholders. Commit, then close.
- Every SQL statement uses `?` parameters, with no string formatting. Use Python 3.9-compatible syntax (no `X | None`).

## `app.py`
- Add `from database.db import get_db, init_db, seed_db`. `get_db` is imported now for later steps, as the spec requires.
- Right after `app = Flask(__name__)`, add:
  ```python
  with app.app_context():
      init_db()
      seed_db()
  ```
  This runs at module import, so it works both for `python app.py` and when tests import the app. All existing routes stay unchanged.

## Verification
From `expense-tracker/`, with `source ../venv/bin/activate`:
1. Run `python app.py`. It should start without errors and create `expense_tracker.db`. Then load http://localhost:5001/ to confirm the pages still render.
2. Run a Python snippet that checks:
   - Both tables exist (`sqlite_master`).
   - There is 1 user, and `check_password_hash(row["password_hash"], "demo123")` returns True.
   - There are 8 expenses, the set of categories equals all 7, and every date matches `^\d{4}-\d{2}-\d{2}$`.
   - Calling `init_db()` and `seed_db()` again leaves the counts at 1 and 8.
   - Inserting a second `demo@spendly.com` raises `sqlite3.IntegrityError` (UNIQUE).
   - Inserting an expense with `user_id=999` raises `sqlite3.IntegrityError` (FOREIGN KEY).
3. Run `git status` and confirm `expense_tracker.db` doesn't appear.
