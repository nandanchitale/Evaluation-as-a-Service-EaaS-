# Sprint 0 Repo Skeleton

This repository is the foundation of our project: frontend, worker, and infrastructure.

## Structure
- `web/` → Next.js frontend (TypeScript, ESLint, Tailwind optional)
- `worker/` → Python worker (FastAPI, Postgres integration)
- `infra/` → docker-compose setup (Postgres + worker)

## Getting Started

### Frontend
```bash
cd web
npm install
npm run dev

### Worker(local)
`
cd worker
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
`

### Infra (Docker)
`
cd infra
docker-compose up --build
`

## 4. Root `Makefile` (quality of life)

`
makefile
up:
	docker-compose -f infra/docker-compose.yml up --build

down:
	docker-compose -f infra/docker-compose.yml down

ps:
	docker-compose -f infra/docker-compose.yml ps

web-dev:
	cd web && npm run dev

worker-dev:
	cd worker && uvicorn main:app --reload --port 8000
`
