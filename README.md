# FlyRank Backend AI Engineering Internship — Assignments

My weekly assignments for the FlyRank Backend AI Engineering internship, built in **Python + FastAPI**.
One folder per assignment. Each builds on the one before it: the same Task API moves from memory, to SQLite, to PostgreSQL in Docker, then gains authentication.

| Week | Assignment | Folder | What it shows | Stack |
|------|-----------|--------|---------------|-------|
| 2 | Build your first CRUD API | [week-02-crud-api/](week-02-crud-api/) | Full CRUD, input validation, consistent 404s, Swagger docs | FastAPI, Pydantic |
| 3 | Persist data with SQLite | [week-03-sqlite-api/](week-03-sqlite-api/) | Same endpoints, storage swapped to a database; data survives restarts | FastAPI, sqlite3, SQL |
| 3 · A3 | Containerize the stack | [week-03-docker-postgres/](week-03-docker-postgres/) | App + Postgres started with one command; a repository interface meant the routes did not change | FastAPI, PostgreSQL, Docker Compose |
| 4 | Auth: login and protect | [week-04-supabase-auth/](week-04-supabase-auth/) | Signup, login, logout; JWT verification guarding protected routes; bearer auth in Swagger | FastAPI, Supabase Auth |

## How I work

- I build each assignment myself, one stage at a time, with a commit per stage.
- In Weeks 2 and 3 I also had an AI assistant build the same API and compared its version with mine ("AI vs me" sections in those READMEs; the prompts are in `ai-version/`).

Each folder has its own README with run instructions and endpoint tables. Secrets live in git-ignored `.env` files; folders that need one commit a `.env.example`.
