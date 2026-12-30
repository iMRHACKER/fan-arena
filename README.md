# Fan Arena

Fan Arena is a competitive entertainment web platform: discover short skill-based challenges, compete with friends, and build a persistent player identity.

## Download the test build

Open the [latest successful GitHub Actions run](https://github.com/iMRHACKER/fan-arena/actions/runs/52707924489), then download the **Fan-Arena-v1.0.4-Test-Build** artifact from the Artifacts section.

Extract the ZIP and open the inner `fan-arena-mvp` folder in VS Code. Follow `START_HERE.md` for Windows setup.

## Included product modules

- Discover challenges, category filters and daily content
- Account registration and login
- Timed skill-based challenge gameplay
- Server-validated scores and one-use attempt sessions
- XP, levels, achievements and category skill ratings
- Leaderboards, player profile and attempt history
- Friend battles with invite codes, opponent attempts and result history
- Admin challenge creation and publishing controls
- Gaming-first UI with CSS animations and synthesized sound effects with a sound toggle

## Architecture

- Frontend: Next.js, React, TypeScript
- Backend: FastAPI, SQLAlchemy
- Local database: SQLite
- Production database: PostgreSQL
- Deployment configuration: Render

## Verification status

- Release ZIP assembly: passed on GitHub Actions; exact byte count verified and ZIP integrity test passed.
- Backend test suite: 18 tests passed in the local project workspace.
- Frontend production build: not yet verified.
- Full browser/mobile end-to-end QA: pending.
- Live PostgreSQL migration test: pending.

This is a test build, not a production-certified release. Do not deploy until the frontend build and end-to-end checks pass.

## Secrets and configuration

Use the provided `.env.example` files as templates. Never commit real passwords, production JWT secrets, database credentials, personal data, or local database files.
