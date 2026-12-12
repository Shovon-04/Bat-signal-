# BatSignal

In-house multi-channel incident escalation platform. BatSignal manages on-call schedules, dispatches callouts across messaging channels, tracks incident SLAs, and provides a web dashboard for operations teams.

## Features

- **Incident management** — Create, track, and resolve incidents with severity levels (P1–P4), templates, and shareable public links
- **Callout engine** — Automated on-call escalation with per-person timeouts and tier fallbacks (L2 → L3 → L4)
- **Multi-channel notifications** — Telegram, Discord, Slack, ntfy, and SMS (via Android gateway)
- **On-call scheduling** — Manage who is on call and when
- **SLA monitoring** — Background checks for SLA breaches with real-time WebSocket updates
- **Admin & analytics** — User management, severity configuration, incident templates, and stats dashboard
- **Authentication** — JWT-based auth with optional Google OAuth

## Tech Stack

| Layer | Technologies |
|-------|--------------|
| Backend | Python 3.12, FastAPI, SQLAlchemy (async), Alembic |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, Zustand |
| Data | PostgreSQL 16, Redis 7 |
| Workers | Celery, Celery Beat (RedBeat scheduler) |
| Notifications | ntfy (self-hosted), python-telegram-bot, discord.py, slack-sdk |
| Deployment | Docker Compose |

## Project Structure

```
BatSignal/
├── backend/           # FastAPI application
│   ├── app/
│   │   ├── api/       # REST and WebSocket routes
│   │   ├── core/      # Config, security, WebSocket manager
│   │   ├── db/        # SQLAlchemy models and sessions
│   │   ├── services/  # Notification dispatchers
│   │   └── tasks/     # Celery tasks (callouts, SLA monitor)
│   └── alembic/       # Database migrations
├── frontend/          # React SPA
│   └── src/
│       ├── pages/     # Dashboard, incidents, admin, schedule, stats
│       ├── components/
│       └── services/
├── docker-compose.yml
├── docker-compose.override.yml   # Dev hot-reload (applied automatically)
└── .env.example
```

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose
- Git

## Quick Start

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd BatSignal
   ```

2. **Configure environment**

   ```bash
   cp .env.example .env
   ```

   Edit `.env` and set at minimum:
   - `POSTGRES_PASSWORD` — database password
   - `SECRET_KEY` — long random string for JWT signing
   - `ADMIN_EMAIL` / `ADMIN_PASSWORD` — seed admin account
   - `FRONTEND_URL` — must match where you access the UI (see ports below)

3. **Start all services**

   ```bash
   docker compose up --build
   ```

   Docker Compose automatically merges `docker-compose.override.yml` for local development (hot-reload on backend and Vite dev server for frontend).

4. **Open the app**

   | Service | Development URL | Production build URL |
   |---------|-----------------|----------------------|
   | Frontend | http://localhost:8096 | http://localhost:8080 |
   | API | http://localhost:8000 | http://localhost:8000 |
   | API docs | http://localhost:8000/docs | http://localhost:8000/docs |
   | Health check | http://localhost:8000/api/health | http://localhost:8000/api/health |

5. **Log in** with the admin credentials from your `.env` file.

## Docker Services

| Service | Description |
|---------|-------------|
| `db` | PostgreSQL database |
| `redis` | Celery broker and result backend |
| `ntfy` | Self-hosted push notification server |
| `backend` | FastAPI API server |
| `worker` | Celery worker (callouts, notifications) |
| `beat` | Celery Beat scheduler (SLA checks, periodic tasks) |
| `frontend` | React UI (Vite in dev, nginx in production) |

## Configuration

Copy `.env.example` to `.env` and configure as needed. Key sections:

- **Database / Redis** — Connection URLs (defaults work with Docker Compose service names)
- **JWT** — `SECRET_KEY`, token expiry settings
- **Admin seed** — Created automatically on first startup if it does not exist
- **Google OAuth** — Set `GOOGLE_OAUTH_ENABLED=true` and provide client credentials
- **Notification channels** — Telegram, Discord, Slack, ntfy, and SMS gateway tokens/URLs
- **Roster API** — Optional external on-call roster integration (`ROSTER_API_ENABLED`)

> **Never commit `.env`** — it contains secrets. Only `.env.example` belongs in version control.

## Database Migrations

In development, tables are created automatically on startup. For production or explicit schema control:

```bash
docker compose exec backend alembic upgrade head
```

Create a new migration after model changes:

```bash
docker compose exec backend alembic revision --autogenerate -m "describe change"
```

## Local Development (without full Docker rebuild)

With `docker-compose.override.yml` in place, source changes are mounted into containers:

- **Backend** — Uvicorn reloads on file changes
- **Frontend** — Vite HMR on port 8096

To run only infrastructure and develop backend/frontend natively, start `db`, `redis`, and `ntfy` via Compose and point `DATABASE_URL` / `REDIS_URL` at `localhost` with published ports.

### Backend (native)

```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### Frontend (native)

```bash
cd frontend
npm install
npm run dev
```

Set `VITE_API_URL` and `VITE_WS_URL` in the frontend environment to point at your local API.

## API Overview

All authenticated routes live under `/api`. Notable endpoints:

- `POST /api/auth/login` — Obtain access and refresh tokens
- `/api/incidents` — Incident CRUD and callout triggers
- `/api/schedule` — On-call schedule management
- `/api/admin` — Admin configuration (users, severity, templates)
- `/api/stats` — Incident and response metrics
- `/public/share/:token` — Public read-only incident view
- `/ws/incidents` — Real-time incident updates

Interactive OpenAPI documentation is available at `/docs` when the backend is running.

## License

Private / internal use — add a license file if you plan to open-source this project.
