# SkillMirror — AI-Powered Career Discovery & Learning Roadmap Platform

SkillMirror guides students from career confusion to an adaptive, step-by-step learning roadmap through dynamic discovery, diagnostic skill verification, live web resource research, progress tracking, and a context-aware AI assistant.

## Architecture

- **Frontend (`frontend/`)**: React 19 + TypeScript + Vite + Tailwind CSS v4 + React Router + Recharts + Lucide Icons + jsPDF
- **Backend (`backend/`)**: Python FastAPI + SQLAlchemy 2 + Pydantic v2 + JWT Auth + SQLite (default) / PostgreSQL (via `DATABASE_URL`)
- **AI & Live Web Research**:
  - Supports Gemini (`GEMINI_API_KEY`) or OpenAI (`OPENAI_API_KEY`) for personalized career analysis, adaptive roadmap generation, and the context-aware AI assistant.
  - Supports Tavily (`TAVILY_API_KEY`), Serper (`SERPER_API_KEY`), or live HTTP verification for up-to-date learning resources.
  - Includes a transparent **Demo Mode** when API keys or outbound network are unavailable, clearly badging demo/curated data vs verified live sources and AI-generated suggestions.

## Quick Start

### 1. Backend
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
uvicorn app.main:app --reload --port 8000
```

### 2. Frontend
```powershell
cd frontend
npm.cmd install
copy .env.example .env
npm.cmd run dev
```

Open `http://localhost:5173`.

## Environment Variables (`backend/.env`)

- `DATABASE_URL`: Defaults to `sqlite:///./skillmirror.db` (set to `postgresql+psycopg://...` for PostgreSQL/Supabase)
- `SECRET_KEY`: JWT signing secret
- `GEMINI_API_KEY` / `OPENAI_API_KEY`: Optional LLM keys (runs in labeled Demo Mode if omitted)
- `TAVILY_API_KEY` / `SERPER_API_KEY`: Optional web search API keys (falls back to live HTTP docs/Wikipedia verification or labeled Demo Mode)
