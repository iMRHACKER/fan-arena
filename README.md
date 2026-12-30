# Fan Arena

Fan Arena is a competitive entertainment web platform: discover short skill-based challenges, compete with friends, and build a persistent player profile.

## Product modules
- Discover challenges with category filtering and daily content
- Account registration and login
- Timed, skill-based challenge gameplay
- Server-validated scores and one-use attempt sessions
- XP, levels, achievements and category skill ratings
- Overall and category leaderboards
- Player profile and attempt history
- Friend battles with invite codes, opponent attempts and result history
- Admin challenge creation and publish/unpublish controls
- Gaming-first dark UI with interaction animations and synthesized sound effects

## Architecture
- Frontend: Next.js, React, TypeScript
- Backend: FastAPI, SQLAlchemy
- Local database: SQLite
- Production database: PostgreSQL
- Deployment target: Render

## Local development
See [START_HERE.md](START_HERE.md) and [README_DEPLOYMENT.md](README_DEPLOYMENT.md).

### Backend
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### Frontend (second terminal)
```powershell
cd frontend
npm install
npm run dev
```

Frontend: http://localhost:3000  
Backend API docs: http://localhost:8000/docs

## Environment and secrets
- Copy `backend/.env.example` to `backend/.env` and set local values.
- Copy `frontend/.env.example` to `frontend/.env.local`.
- Never commit real credentials, JWT secrets, production database URLs, or user databases.
- Production must have a unique `SECRET_KEY`, a production database URL, and explicit CORS origins.

## Release status
This repository is the source-control destination for the Fan Arena release candidate. A successful backend test run does not prove the frontend production build or full browser/device QA. Those must be verified before production deployment.
