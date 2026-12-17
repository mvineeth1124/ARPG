# AI Project Review Board

> **"Build Better Projects. Think Like Experts. Deliver With Confidence."**

An AI-powered engineering project mentoring, multi-agent technical review, team coordination, and academic quality management platform built for college project teams and faculty guides.

## Architecture & Current Status

- **Current Phase:** **Phase 2 — Document & Version Management** (Auth, RBAC, Project Workspaces, Team & Faculty Management, Version Snapshots, Protected PDF/DOCX/PPTX/TXT/ZIP/Image Uploads & Extraction, v2.0 Dark/3D UI).
- **Roadmap & Architecture:** See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/IMPLEMENTATION_CHECKLIST.md](docs/IMPLEMENTATION_CHECKLIST.md).

## Tech Stack

- **Frontend:** React 18, Vite 6, TypeScript, Tailwind CSS, React Router, React Hook Form, Zod, TanStack Query, Framer Motion, React Three Fiber / Three.js, Recharts.
- **Backend:** Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2.x, Alembic.
- **Database:** PostgreSQL in production (`DATABASE_URL=postgresql+psycopg://...`); SQLite (`sqlite:///./data/review_board.db`) supported zero-config for local development.

## Local Setup (Windows)

### 1. Environment Configuration
Copy `.env.example` to `backend/.env` and customize `JWT_SECRET_KEY` (and `DATABASE_URL` if using PostgreSQL).

### 2. Backend Setup & Run
```powershell
cd backend
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m alembic upgrade head
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

### 3. Frontend Setup & Run
```powershell
cd frontend
npm.cmd install
npm.cmd run dev -- --port 5173
```
Open `http://localhost:5173`. FastAPI interactive API docs are available at `http://127.0.0.1:8000/docs`.

## Sharing Remotely via Cloudflare Quick Tunnel
Because Vite proxies `/api/*` directly to `http://127.0.0.1:8000` (`frontend/vite.config.ts`) and allows `.trycloudflare.com` hosts, you only need to tunnel port `5173`:
```powershell
cloudflared tunnel --url http://localhost:5173
```
Backend CORS (`backend/app/core/config.py`) also permits `http://localhost:5173`, `https://*.trycloudflare.com`, and `https://*.vercel.app` origins.

## Vercel Production Deployment
- Root [vercel.json](vercel.json) builds `frontend/` and outputs `frontend/dist` with SPA rewrites (`/(.*) -> /index.html`). [frontend/vercel.json](frontend/vercel.json) provides identical configuration if Vercel Root Directory is set to `frontend`.
- In Vercel Project Environment Variables, set `VITE_API_BASE_URL` to your deployed FastAPI backend URL (for example, `https://your-api.onrender.com/api/v1`).

## Running Tests
Backend:
```powershell
cd backend
.\.venv\Scripts\python.exe -m pytest -v
```
Frontend:
```powershell
cd frontend
npm.cmd test
npm.cmd run build
```
