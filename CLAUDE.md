# praxis-fastapi

FastAPI base project for hackathons. Pre-configured with Praxis skills.

## Stack

- Python 3.11+
- FastAPI + Uvicorn
- SQLAlchemy 2 + SQLite
- Pydantic v2

## Run

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

API runs at http://localhost:8000
Docs at http://localhost:8000/docs

## Structure

```
app/
  main.py          ← FastAPI app, CORS, router registration
  routers/         ← one file per resource (items.py, users.py, ...)
  models/          ← SQLAlchemy models
  schemas/         ← Pydantic request/response schemas
  db/
    database.py    ← engine, session, Base, get_db
briefs/            ← architect plan briefs (input to /plan)
specs/cr/          ← Praxis CR files (output of /plan, updated by /build)
.claude/skills/    ← Praxis skills (plan, build, help)
```

## Praxis skills

```
/plan  describe what you want to build
/build <cr-id>
/help
```

## Conventions

- One router file per resource
- Models in models/, schemas in schemas/ — never mix
- Database session via get_db() dependency injection
- CORS allows localhost:3000 (Next.js frontend)
