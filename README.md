# Interview Coach

AI-assisted interview preparation for students and early-career candidates. Practise mock interviews, review structured evaluation reports, analyse your resume, complete technical quizzes, and follow a personalised preparation roadmap.

**Live application:** https://interview-coach-frontend-jz9i.onrender.com/

## Features

- Guided onboarding and a personalised dashboard
- Mock interviews with structured evaluation reports
- Interview history and progress tracking
- Resume analysis
- Technical practice quizzes
- Personalised preparation roadmap
- Optional Google Gemini integration with structured fallback responses when no API key is configured

## Technology

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS |
| Backend | FastAPI, Pydantic, Motor |
| Database | MongoDB; in-memory mock mode for local evaluation |
| Authentication | Email/password accounts, PBKDF2 password hashing, signed JWT sessions |
| AI | Google Gemini (optional) |
| Deployment | Render + MongoDB Atlas |

## Project layout

```text
frontend/src/pages/       Dashboard, onboarding, interview room/report/history, resume, practice, roadmap
frontend/src/lib/api.ts   Typed API client
backend/routers/          Users, dashboard, interviews, resumes, quizzes, roadmap, topics
backend/models/           Pydantic models
backend/lib/              LLM wrapper, database, insights, rate limiting
docs/API.md               API contracts
docs/TEAM.md              Team workflow
```

## Local development

### Backend (Windows PowerShell)

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
uvicorn server:app --host 0.0.0.0 --port 8001 --reload
```

For macOS/Linux, activate the virtual environment with `source .venv/bin/activate` and copy `.env.example` to `.env`.

The example configuration uses in-memory MongoDB for local evaluation. Data in this mode is lost when the backend process stops. For persistent storage, set `MONGO_URL` to a reachable MongoDB connection string and configure `DB_NAME`.

### Frontend

```bash
cd frontend
npm ci
npm run dev
```

Open http://localhost:3000. Vite proxies relative `/api` requests to the backend on port 8001.

## Configuration and security

- Set `JWT_SECRET_KEY` to a long, random secret before deployment. The development fallback is not suitable for production.
- The backend refuses to start in production mode (`APP_ENV=production`) without an explicit JWT secret.
- For persistent storage, configure `MONGO_URL` and `DB_NAME`.
- Set `CORS_ORIGINS` to the exact frontend origin(s).
- Optional Gemini support uses `GEMINI_API_KEY` and `GEMINI_MODEL`.
- Never commit `.env` files, API keys, database credentials, or other secrets. Rotate any credential that may have been exposed.

## Validation

Run the backend tests with the API available at http://localhost:8001:

```bash
# From backend/
pytest -n 0

# From frontend/
npm run typecheck
npm run build
```

## Deployment

The repository includes a Render Blueprint at [render.yaml](render.yaml). See [DEPLOY_RENDER_ATLAS.md](DEPLOY_RENDER_ATLAS.md) for the Render and MongoDB Atlas deployment procedure. Configure the Atlas URI, API CORS origin, and frontend API URL in Render before making changes to production.

## Documentation

- [API contracts](docs/API.md)
- [Team workflow](docs/TEAM.md)
- [Backend environment example](backend/.env.example)
- [Render + MongoDB Atlas deployment](DEPLOY_RENDER_ATLAS.md)

## Author

Omkar Powar · [LinkedIn](https://www.linkedin.com/in/omkarpowar1/)
