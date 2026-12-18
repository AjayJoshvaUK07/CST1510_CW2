# CST1510 CW2 project package – status and next steps

This folder is based on the Week 12 `DEMO/project` supplied in the uploaded CST1510 teaching materials. It brings the Week 8–12 example application files together in one project folder so they can be inspected and run locally.

## Included components

- Week 8: `fetch_data.py` retrieves USGS earthquake data and writes `DATA/raw.csv`.
- Week 9: `app_model/users.py` uses bcrypt password hashing and verification.
- Week 10: `app_model/db.py`, `schema.py`, `records.py`, and `load_data.py` provide SQLite storage and CRUD operations.
- Week 11: `main.py`, `app_model/session.py`, and `pages/` provide the Streamlit login, data, dashboard, and management pages.
- Week 12: `app_model/ai.py` and `pages/4_Ask_AI.py` provide optional AI Q&A; `tests/` contains automated tests.

## Important before treating this as your final submission

1. This is the university's teaching DEMO project packaged as a starting reference; it is not yet a personalized final submission authored and verified for your own assessment.
2. The included sample dataset is earthquake data from the USGS API. Your earlier Week 8 notebook screenshots used a COVID-19 countries API. Decide which dataset you will use consistently and update `fetch_data.py`, column-dependent pages, and your report accordingly. Do not claim the app uses COVID data while it still uses earthquake data.
3. Install dependencies, run the tests, and resolve any failures on your Mac before pushing. The current environment used to prepare this archive did not have `bcrypt` or `streamlit` installed, so the full test suite and Streamlit app were not executed here.
4. The Ask AI page is optional and needs a private provider API key. Never commit `.streamlit/secrets.toml` or `.env`.
5. Read and understand every function before using it. The CW2 brief says you must be able to explain your code. Acknowledge assistive GenAI use as required by the brief.
6. The technical report must be written by you; the brief does not permit GenAI to write whole report sections.

## Run locally (from this folder)

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python fetch_data.py
python load_data.py
python -m pytest -v
streamlit run main.py
```

If running on Windows, activate the environment with `.venv\\Scripts\\activate` instead.

## Before pushing to your existing GitHub repository

Check `git status` and `git remote -v` in your existing `CST1510_CW2` clone. Copy or merge the reviewed project files into that clone rather than creating a new repository, so your existing commit history is preserved. Review `.gitignore` and confirm no secrets or personal database files are staged.
