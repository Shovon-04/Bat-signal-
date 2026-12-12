# BatSignal Plan

## 1. Project Summary

BatSignal is a self-hosted incident escalation and coordination platform for engineering and operations teams. It helps teams quickly create incidents, notify the right responders, track updates, escalate based on SLA rules, and share transparent status pages with customers or stakeholders.

The system combines incident management, on-call scheduling, multi-channel notifications, live updates, and public status sharing in one platform that runs locally with Docker Compose.

**Current state (July 2026):** The core platform is implemented end-to-end — backend API, Celery workers, React UI, and Docker Compose stack. Version `1.0.0` ships with all primary workflows working. Remaining work is mostly integration polish, a few UI/API fixes, production hardening, and optional features (OAuth, external roster API, automated tier escalation).

---

## 2. Status at a Glance

| Area | Status | Notes |
|------|--------|-------|
| Docker Compose stack | Done | db, redis, ntfy, backend, worker, beat, frontend |
| Auth (JWT + cookies) | Done | Login, refresh, logout, role-based access |
| Google OAuth | Stub | Routes exist; returns 501 until credentials configured |
| Incident CRUD & timeline | Done | Create, update, comments, RCA, status workflow |
| Public share links | Done | Token-based, expiring or persistent, live WS updates |
| WebSocket live updates | Done | Global dashboard + per-incident + public share |
| Callout engine | Done | Sequential on-call paging, timeout, blast fallback |
| Multi-channel notifications | Done | Telegram, Discord, Slack, ntfy, SMS + ack webhooks |
| On-call scheduling | Partial | Backend complete; frontend API contract mismatch |
| SLA monitoring | Done | Celery Beat every 60s, WS warnings at 75% and breach |
| Admin panel | Done | Users, templates, severity/SLA config |
| Stats dashboard | Done | MTTR, escalation rate, channel effectiveness, charts |
| External roster API | Not started | Config flags only |
| Automated L2→L3→L4 tier escalation | Not started | Manual tier callouts only |
| Automated tests | Not started | No test suite in repo |
| Production hardening | Partial | Alembic exists; dev uses `create_all` on startup |

---

## 3. Goals

- Provide a fast, reliable incident response workflow.
- Reduce manual coordination during outages and service degradation.
- Support role-based access for admins, operators, and responders.
- Notify the right people over multiple channels in near real time.
- Allow public incident visibility without requiring internal login.
- Run entirely self-hosted for teams that want local control and privacy.

## 4. Non-Goals

- Full customer support ticketing system.
- Complex CRM or project management integration.
- Multi-tenant SaaS hosting.
- Full observability stack such as metrics, logs, or APM ingestion.

---

## 5. Core Users

| Role | Responsibilities |
|------|------------------|
| **Admin** | Configure users, roles, templates, severity/SLA rules, on-call schedule |
| **Ops / L2 / L3 / L4** | Create and manage incidents, trigger callouts, acknowledge, communicate updates |
| **Stakeholders / customers** | View public incident updates via share link (no login) |

---

## 6. Feature Specification

Each feature area lists intended behavior, implementation status, and where it lives in the codebase.

### 6.1 Incident Management

**Intended behavior**
- Create incidents with title, description, severity (P1–P4), client, system, and optional template/runbook.
- Track status: `open` → `acknowledged` → `in_progress` → `resolved` → `closed`.
- Maintain a timeline of updates, comments, callout events, and RCA entries.
- Support RCA submission (root cause, fix, prevention steps).
- Attach templates and runbook links.

**Status: Done**

| Capability | Backend | Frontend |
|------------|---------|----------|
| Create / list / update incidents | `backend/app/api/incidents.py` | `CreateIncident.tsx`, `Dashboard.tsx` |
| Timeline & comments | `incidents.py` (`/log`) | `IncidentDetail.tsx` |
| RCA submission | `incidents.py` (`/rca`) | `IncidentDetail.tsx` |
| Template quick-fill | `admin.py` (`/templates`) | `CreateIncident.tsx` |
| Optional callout on create | `incidents.py` (`/callout`) | `CreateIncident.tsx` (checkbox) |

---

### 6.2 Escalation Engine

**Intended behavior**
- Severity-based SLA deadlines and per-person ack timeouts.
- Trigger callouts to L2/L3/L4 responders based on selected tier.
- Sequential paging through on-call list; advance on timeout or "aware" ack.
- Blast all tier members when individual paging is exhausted.
- Track current escalation level on the incident.

**Status: Mostly done**

| Capability | Status | Notes |
|------------|--------|-------|
| Manual tier callout (L2/L3/L4) | Done | Triggered from create flow or incident detail |
| Per-person timeout from severity config | Done | `SeverityConfig.timeout_minutes` |
| Sequential paging + blast fallback | Done | `backend/app/tasks/callout.py` |
| SLA deadline on incident create | Done | From `SeverityConfig.sla_minutes` |
| Automatic tier escalation (L2 exhausted → L3 → L4) | **Not started** | README mentions tier fallbacks; code requires manual tier selection |
| `escalation` log entry type | **Unused** | Enum exists in models; no code writes it |

---

### 6.3 Notifications

**Intended behavior**
- Send over Telegram, Discord, Slack, ntfy, and SMS (Android gateway).
- Include incident context (title, severity, client, system, runbook).
- Support "Taking it" and "Aware, can't help" acknowledgement flows.
- Per-user channel config with priority ordering and test sends.

**Status: Done** (requires external bot/gateway configuration)

| Channel | Send service | Ack webhook |
|---------|--------------|-------------|
| Telegram | `services/notification/telegram.py` | `POST /api/webhooks/telegram` |
| Discord | `services/notification/discord.py` | `POST /api/webhooks/discord` |
| Slack | `services/notification/slack.py` | `POST /api/webhooks/slack` |
| ntfy | `services/notification/ntfy.py` | Direct ack URL |
| SMS | `services/notification/sms.py` | `POST /api/webhooks/sms` |

User channel management: `backend/app/api/users.py` → `Profile.tsx`

---

### 6.4 On-Call Scheduling

**Intended behavior**
- Admin manages who is on call per date and tier (L2/L3/L4).
- Callout engine reads today's schedule to build the paging list.
- Skip inactive or temporarily unavailable users.
- Optional future: sync from external roster API.

**Status: Partial**

| Capability | Status | Notes |
|------------|--------|-------|
| Schedule CRUD API | Done | `backend/app/api/schedule.py` |
| Schedule UI | **Broken** | `Schedule.tsx` sends `{ date, tier, user_ids }` but API expects `{ date_target, tier_target, entries: [...] }` |
| User unavailability | Done | `users.py` → `Profile.tsx` |
| External roster API | **Not started** | `ROSTER_API_*` env vars defined; no service implementation |

---

### 6.5 Authentication and Authorization

**Intended behavior**
- Username/password auth with JWT in HTTP-only cookies.
- Refresh token rotation.
- Role-based permissions: `admin`, `ops`, `l2`, `l3`, `l4`.
- Optional Google OAuth.

**Status: Mostly done**

| Capability | Status |
|------------|--------|
| Login / refresh / logout / me | Done — `backend/app/api/auth.py` |
| Cookie-based JWT | Done — `backend/app/core/security.py` |
| Role guards | Done — `backend/app/api/deps.py` (`require_roles`) |
| Admin-only routes (users, schedule write, severity config) | Done |
| Google OAuth | Stub — returns 501; needs Authlib flow implementation |
| Route-level UI guards | Partial — Admin nav hidden for non-admins; no server-side page blocking |

---

### 6.6 Public Incident Sharing

**Intended behavior**
- Generate short-lived or persistent public share links.
- Serve a read-only incident page with public timeline entries only.
- Live WebSocket updates on the public page.

**Status: Done**

- Create/revoke share: `incidents.py` → `IncidentDetail.tsx`
- Public read API + WS: `backend/app/api/public.py` → `PublicIncident.tsx`
- Route: `/share/:token`

---

### 6.7 Live Updates

**Intended behavior**
- WebSocket broadcasts for incident list, detail, and public views.
- Events: incident created/updated, log entries, callout acks, SLA warnings/breaches.

**Status: Done**

- Backend: `backend/app/api/ws.py`, `backend/app/core/websocket_manager.py`
- Frontend: `frontend/src/hooks/useWebSocket.ts`
- SLA events: `backend/app/tasks/sla_monitor.py` (Beat, every 60s)

---

### 6.8 Reporting and Metrics

**Intended behavior**
- Incident counts by severity and status.
- MTTR per severity.
- Escalation rate (incidents reaching L3/L4).
- Top clients.
- Average callout response time.
- Channel effectiveness (avg ack time per channel).

**Status: Done**

- API: `backend/app/api/stats.py`
- UI: `frontend/src/pages/Stats.tsx` (recharts, 7/30/90-day filters)

---

## 7. Product Experience

The UI should feel fast, focused, and operational during live incidents.

### Primary UI Areas

| Page | Route | Status |
|------|-------|--------|
| Login | `/login` | Done |
| Dashboard (incident list + filters) | `/` | Done |
| Create incident | `/incidents/new` | Done |
| Incident detail (timeline, callout, share, RCA) | `/incidents/:id` | Done |
| Profile (channels, unavailability) | `/profile` | Done |
| Admin (users, templates, severity config) | `/admin` | Done |
| Statistics | `/stats` | Done |
| On-call schedule | `/schedule` | Partial (API mismatch) |
| Public incident | `/share/:token` | Done |

### PWA / Offline

- Service worker (`frontend/public/sw.js`) caches static assets; network-first for API/WS.
- Web app manifest present (`frontend/public/manifest.json`).

---

## 8. Technology Stack

### Backend
- Python 3.12, FastAPI, SQLAlchemy (async), PostgreSQL, Redis
- Celery + Celery Beat (RedBeat scheduler)
- Alembic, Passlib + bcrypt, python-jose, httpx, aiohttp

### Frontend
- React 18, TypeScript, Vite, Tailwind CSS
- React Router, Axios, Zustand, date-fns, lucide-react, recharts

### Infrastructure
- Docker Compose (7 services)
- Nginx (production frontend), Vite dev server (local override on port 8096)
- PostgreSQL 16, Redis 7, ntfy (self-hosted push)

---

## 9. System Architecture

### Runtime Services

```
┌─────────────┐     REST/WS      ┌─────────────┐
│  Frontend   │ ◄──────────────► │  Backend    │
│  (React)    │                  │  (FastAPI)  │
└─────────────┘                  └──────┬──────┘
                                        │
                    ┌───────────────────┼───────────────────┐
                    ▼                   ▼                   ▼
              ┌──────────┐       ┌──────────┐       ┌──────────┐
              │ Postgres │       │  Redis   │       │   ntfy   │
              └──────────┘       └────┬─────┘       └──────────┘
                                      │
                              ┌───────┴───────┐
                              ▼               ▼
                        ┌──────────┐   ┌──────────┐
                        │  Worker  │   │   Beat   │
                        │ (Celery) │   │ (SLA job)│
                        └──────────┘   └──────────┘
```

### Request Flow

1. User logs in through the frontend; JWT stored in HTTP-only cookies.
2. Frontend calls backend REST APIs.
3. Backend writes incident state and timeline entries to PostgreSQL.
4. Callout triggers enqueue Celery tasks (`dispatch_callout` → `notify_person` → `check_ack`).
5. Workers deliver notifications to external channels.
6. WebSocket manager broadcasts events to connected clients.

---

## 10. Data Model Overview

Key entities (see `backend/app/db/models.py`):

| Entity | Purpose |
|--------|---------|
| `User` | Accounts, roles, unavailability |
| `UserNotificationChannel` | Per-user channel config (Telegram chat ID, ntfy topic, etc.) |
| `OnCallSchedule` | Date + tier + user assignments |
| `SeverityConfig` | Per-severity timeout and SLA minutes |
| `IncidentTemplate` | Reusable incident presets |
| `Incident` | Core incident record with status, severity, SLA deadline |
| `IncidentLogEntry` | Timeline entries (status, comment, callout, RCA, system) |
| `IncidentShare` | Public share tokens |
| `Callout` | Escalation attempt for a tier |
| `CalloutAttempt` | Per-responder paging attempt |
| `Notification` | Per-channel message with ack token |

---

## 11. Security Considerations

- JWT auth in HTTP-only cookies (secure flag in production).
- Password hashing with bcrypt.
- Role-based access control on admin and schedule endpoints.
- Signed ack tokens for notification callbacks.
- Webhook signature verification (Telegram secret, Discord Ed25519, Slack HMAC).
- Self-hosted by default; secrets via `.env` (never committed).
- Public shares: random tokens, optional expiry, revocable.

---

## 12. Deployment Approach

### Local Development
- `docker compose up --build` with automatic `docker-compose.override.yml` merge.
- Vite HMR on port **8096**; backend Uvicorn reload on port **8000**.
- Tables auto-created on startup when `ENVIRONMENT=development`.

### Production-like Local
- Frontend built and served by Nginx on port **8080**.
- Run explicit migrations: `docker compose exec backend alembic upgrade head`.
- Set `ENVIRONMENT=production` for secure cookies.

### Required Environment
See `.env.example` for database, Redis, JWT, admin seed, and per-channel credentials.

---

## 13. Implementation Phases

### Phase 1 — Foundation ✅ Complete

- [x] Project scaffold (backend + frontend)
- [x] Docker Compose (db, redis, ntfy, backend, worker, beat, frontend)
- [x] Authentication and user roles
- [x] Database models and dev auto-migration
- [x] Admin seed user and default severity configs

### Phase 2 — Incident Core ✅ Complete

- [x] Incident creation, update, and timeline management
- [x] Comments, RCA, log visibility toggle
- [x] Public share links (create, revoke, token validation)
- [x] WebSocket updates (global, per-incident, public)

### Phase 3 — Escalation and Notifications ✅ Mostly complete

- [x] Callout engine with sequential paging and blast fallback
- [x] Multi-channel notification delivery (5 channels)
- [x] Ack webhooks for Telegram, Discord, Slack, SMS
- [x] SLA monitoring via Celery Beat
- [x] On-call schedule backend API
- [ ] Fix schedule frontend to match backend API contract
- [ ] Automatic tier escalation when a tier is exhausted
- [ ] External roster API integration

### Phase 4 — Operations Experience ✅ Mostly complete

- [x] Dashboard with filters and SLA countdown
- [x] Incident detail with callout, share, RCA actions
- [x] Create incident with template support
- [x] Stats dashboard with charts
- [x] Admin panel (users, templates, severity config)
- [x] Profile page (channels, unavailability, test sends)
- [x] Public incident status page
- [ ] Schedule UI (blocked on API fix)

### Phase 5 — Hardening ⬜ Not started

- [ ] Automated test suite (API, callout flow, notifications)
- [ ] Production migration strategy (replace dev `create_all`)
- [ ] Google OAuth full implementation
- [ ] Error handling and retry polish across notification channels
- [ ] Security review and deployment documentation
- [ ] Performance tuning under concurrent incidents
- [ ] CI pipeline (lint, test, build)

---

## 14. Known Gaps and Bugs

| Issue | Impact | Location |
|-------|--------|----------|
| Schedule UI sends wrong payload shape | Schedule page cannot save entries | `frontend/src/pages/Schedule.tsx` vs `backend/app/api/schedule.py` |
| No automatic L2→L3→L4 escalation | Ops must manually trigger next tier | `backend/app/tasks/callout.py` |
| Google OAuth stub | SSO unavailable | `backend/app/api/auth.py` |
| Roster API not implemented | External on-call sync unavailable | Config only in `backend/app/core/config.py` |
| `escalation` log type unused | Escalation events not distinguished in timeline | `backend/app/db/models.py` |
| No automated tests | Regressions undetected | Entire repo |
| Dev uses `create_all` instead of Alembic | Schema drift risk in production | `backend/app/main.py` lifespan |
| Single Alembic migration | Initial schema not captured in migrations | `backend/alembic/versions/` |

---

## 15. Future Enhancements

- GitHub / Slack / Teams deep integrations (beyond notification bots)
- Email-based incident intake
- Mobile-friendly responder experience (responsive layout improvements)
- Audit logs and change history
- Advanced analytics and trend reporting
- Team-specific escalation policies
- Automatic tier escalation policies
- PagerDuty / Opsgenie-style on-call overrides and handoffs

---

## 16. Success Criteria

| Criterion | Met? |
|-----------|------|
| Incidents can be created and updated quickly | ✅ |
| Notifications reach responders through configured channels | ✅ (when bots/gateways configured) |
| Public incident status pages work and look clear | ✅ |
| UI is usable during live incident response | ✅ |
| System runs locally with Docker Compose without manual patching | ✅ |
| On-call schedule manageable from UI | ❌ (API mismatch) |
| Automated tier escalation without manual intervention | ❌ |
| Production-ready with tests and CI | ❌ |

---

## 17. Quick Reference

### Key URLs (development)

| Service | URL |
|---------|-----|
| Frontend (dev) | http://localhost:8096 |
| Frontend (prod build) | http://localhost:8080 |
| API | http://localhost:8000 |
| API docs | http://localhost:8000/docs |
| Health | http://localhost:8000/api/health |

### Priority Next Steps

1. **Fix schedule UI** — align `Schedule.tsx` with `PUT /api/schedule` contract (`date_target`, `tier_target`, `entries[]`).
2. **Implement automatic tier escalation** — when a callout is exhausted, optionally trigger the next tier.
3. **Add test coverage** — at minimum: auth, incident CRUD, callout chain, share token validation.
4. **Complete Google OAuth** — Authlib Starlette client flow when `GOOGLE_OAUTH_ENABLED=true`.
5. **Production migration path** — baseline Alembic migration for full schema; disable `create_all` in production.
