# Secure Coding Review

A small Flask login app reviewed for security problems, as a task in my
**CodeAlpha cyber security internship (September 2024)**.

The code in [`secure-coding-review/app.py`](secure-coding-review/app.py) is the code that was **reviewed**.
It is intentionally left as it was, so the problems below can be seen in it. **Do not use it as an
example of how to write a login.**

## What the app does

Register, log in and log out, with users stored in SQLite.

## Findings

| # | Problem | Where | Risk | How to fix it |
| --- | --- | --- | --- | --- |
| 1 | **SQL injection**: user input is put straight into the SQL text with f-strings | `register()` and `login()` | High: typing `' OR '1'='1' --` as the username logs in without a password, and the database can be read or changed | Use parameters: `conn.execute("SELECT * FROM users WHERE username = ?", (username,))` |
| 2 | **Passwords stored in plain text** | `register()` | High: anyone who gets the database file sees every password | Store a hash: `generate_password_hash()` and `check_password_hash()` from Werkzeug |
| 3 | **Hard-coded secret key** (`'supersecretkey'`) | `app.secret_key` | High: anyone with the code can forge session cookies and log in as any user | Read it from the environment, e.g. `os.environ["SECRET_KEY"]` |
| 4 | **Debug mode on** | `app.run(debug=True)` | High if deployed: the debugger lets visitors run code on the server | Never use `debug=True` outside your own computer |
| 5 | **No CSRF protection** on the forms | `register.html`, `login.html` | Medium | Use Flask-WTF's CSRF tokens |
| 6 | **No limit on login attempts** | `login()` | Medium: passwords can be guessed by brute force | Add rate limiting, e.g. Flask-Limiter |
| 7 | **Username shown without escaping** in the dashboard | `dashboard()` | Medium: cross-site scripting if a username contains HTML | Render it through a Jinja template, which escapes it |
| 8 | **Secrets and data in git**: `.env`, `database.db` and `venv` were committed | repository | Medium | Ignore them with `.gitignore` (done) and keep only `.env.example` |

## Run it locally

```bash
cd secure-coding-review
python -m venv venv && source venv/bin/activate   # on Windows: venv\Scripts\activate
pip install -r requirements.txt
python init_db.py
python -m unittest discover tests
flask --app app run
```
