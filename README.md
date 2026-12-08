# Interview Coach

AI-assisted interview preparation for students and early-career candidates: practise mock interviews, get structured evaluation reports, analyse your resume and follow a personalised roadmap.

> **Status:** full-stack application. Local setup is documented below. Add the live URL here once it is deployed.

## Features

- Onboarding and dashboard
- Mock interviews with evaluation reports
- Interview history
- Resume analyzer
- Technical practice (quizzes)
- Personalised preparation roadmap
- Optional Google Gemini integration with structured local fallback responses when no key is set

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS |
| Backend | FastAPI, Pydantic, Motor (async MongoDB driver) |
| Database | MongoDB (in-memory mock mode for local evaluation) |
| Auth | Email/password accounts, PBKDF2 hashing, signed JWT sessions |
| AI | Google Gemini (optional) |
| Deployment | Render blueprint + MongoDB Atlas |

## Architecture

```
frontend/src/pages/        dashboard, onboarding, interview room/report/history, resume, practice, roadmap
frontend/src/lib/api.ts    typed API client (mirrors backend models in lib/types.ts)
backend/routers/           users, dashboard, interviews, resumes, quizzes, roadmap, topics
backend/models/            Pydantic models
backend/lib/               LLM wrapper, DB, insights, rate limiting
docs/API.md                API contracts
```

## Getting started

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\\Scripts\\Activate.ps1
pip install -r requirements.txt
cp .env.example .env                 # Windows: Copy-Item .env.example .env
uvicorn server:app --host 0.0.0.0 --port 8001 --reload
```

The example configuration uses in-memory MongoDB, so data is lost when the process stops. For persistence set `MONGO_URL` and `DB_NAME`. Set `JWT_SECRET_KEY` to a long random value before deployment; the backend refuses to start with `APP_ENV=production` without one. Gemini is enabled by `GEMINI_API_KEY` / `GEMINI_MODEL`.

### Frontend

```bash
cd frontend
npm ci
npm run dev        # http://localhost:3000, proxies /api to port 8001
```

## Validation

```bash
cd backend && pytest -n 0        # smoke tests expect the API running on :8001
cd frontend && npm run typecheck && npm run build
```

## Deployment

Deploy frontend and backend separately or behind one reverse proxy. Set `CORS_ORIGINS` to the exact frontend origin, use a persistent MongoDB, set a strong `JWT_SECRET_KEY`, and never commit `.env` files. See [`DEPLOY_RENDER_ATLAS.md`](DEPLOY_RENDER_ATLAS.md) and [`render.yaml`](render.yaml).

## Documentation

[API contracts](docs/API.md) · [Backend configuration](backend/.env.example)

## Author

Omkar Powar · [LinkedIn](https://www.linkedin.com/in/omkarpowar1/)
