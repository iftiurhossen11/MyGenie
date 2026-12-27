# MyGenie

MyGenie is a Bangla-first, bilingual assistant for personal productivity and small-business operations. It combines a React web app with a FastAPI API and PostgreSQL database.

## Features

- Personal workspaces for managing tasks, notes, and appointments
- Business workspaces for profiles, products, orders, services, bookings, and FAQs
- Workspace-based access control and isolated business data
- AI chat with configurable providers; business answers use the active workspace's profile, catalog, and published FAQs
- JWT authentication and database migrations with Alembic

## Tech stack

- Frontend: React, TypeScript, Vite, and Tailwind CSS
- Backend: Python, FastAPI, SQLAlchemy, and Alembic
- Database: PostgreSQL
- AI: Mock or Google Gemini; see `backend/.env.example` for provider settings

## Local development

Requirements: Python 3.12 or 3.13, Node.js with npm, and PostgreSQL.

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Set the PostgreSQL connection values and a secure `SECRET_KEY` in `backend/.env`. Keep `.env` files and credentials out of version control. Then run the migrations and start the API:

```bash
alembic upgrade head
uvicorn main:app --reload
```

The API is available at `http://127.0.0.1:8000`; interactive API documentation is at `/docs`.

### Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the Vite URL printed in the terminal (normally `http://localhost:5173`). During development, the frontend uses `http://127.0.0.1:8000` for the API by default. Set `VITE_API_URL` in `frontend/.env` only if your API runs elsewhere.

For Gemini chat, set `AI_PROVIDER=gemini` and provide `GEMINI_API_KEY` in the backend environment. The default `mock` provider is useful for local setup without an AI key.

## Deployment

See [`DEPLOYMENT.md`](DEPLOYMENT.md) for Vercel deployment, production environment variables, and database setup. Never commit production secrets or customer data.
