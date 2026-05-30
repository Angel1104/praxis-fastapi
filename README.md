# praxis-fastapi

FastAPI base for hackathons — clone, install, run.

Includes [Praxis](https://github.com/Angel1104/praxis-core) skills pre-installed.
Connects to [praxis-next](https://github.com/Angel1104/next-base) on port 3000.

## Quickstart

```bash
git clone https://github.com/Angel1104/fastapi-base.git
cd fastapi-base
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

```
/plan  describe what you want to build
/build <cr-id>
```

Or pass an architect brief:

```
/plan briefs/my-feature.md
```
