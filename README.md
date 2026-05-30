# praxis-fastapi

FastAPI base for hackathons — clone, install, run.

Includes [Praxis](https://github.com/Angel1104/praxis-core) skills pre-installed.
Connects to [praxis-next](https://github.com/Angel1104/next-base) on port 3000.

## Quickstart

```bash
git clone https://github.com/Angel1104/praxis-fastapi.git
cd praxis-fastapi
pip install -r requirements.txt
uvicorn app.main:app --reload
```

API: http://localhost:8000
Docs: http://localhost:8000/docs

## Endpoints

```
GET  /health        → { "status": "ok" }
GET  /items         → list all items
POST /items         → create an item { "name": "...", "description": "..." }
```

## Build your feature

**Plain description:**
```
/plan  I want to add an endpoint that returns user stats
/build <cr-id>
```

**From an architect brief:**
```
/plan  briefs/user-stats.md
/build <cr-id>
```

## Project structure

```
app/
  main.py          ← FastAPI app, CORS, router registration
  routers/         ← one file per resource
  models/          ← SQLAlchemy models
  schemas/         ← Pydantic schemas
  db/
    database.py    ← engine, session, Base, get_db
briefs/            ← architect plan briefs go here
specs/cr/          ← Praxis CR files (auto-managed)
.claude/skills/    ← Praxis skills (plan, build, help)
```
