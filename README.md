# Task Scheduler API

A REST API for task/schedule management with JWT authentication and role-based access control (RBAC), built with FastAPI and SQLite.

## Stack
- **FastAPI** - REST API, auto-generated OpenAPI/Swagger docs
- **SQLite** - storage (WAL mode for concurrent reads)
- **JWT (python-jose)** - stateless auth, role embedded in the token
- **bcrypt (passlib)** - password hashing
- **Vanilla HTML/CSS/JS frontend** - no build step, talks directly to the API

## Setup
```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

cp .env.example .env
#edit .env: set SECRET_KEY and ADMIN_SECRET to your own random strings
uvicorn main:app --reload
```
API is now live at `http://127.0.0.1:8000`.
Interactive docs (Swagger): `http://127.0.0.1:8000/docs`

Open `frontend/index.html` directly in a browser (or serve it with any static server), it talks to the API at `http://127.0.0.1:8000/api/v1`

## Auth & Roles
Every account is `role="user"` by default. To create an `admin` account, include the `admin_secret` field in the register request, matching the `ADMIN_SECRET` env var. This keeps admin creation out of reach of anyone who doesn't have that secret, there's no public "make me admin" toggle

The role is embedded directly in the JWT at login/register time, so authorization checks don't need an extra DB round-trip per request

| Endpoint | Auth required | Role |
|---|---|---|
| `POST /api/v1/auth/register` | no | — |
| `POST /api/v1/auth/login` | no | — |
| `POST /api/v1/tasks/` | yes | any |
| `GET /api/v1/tasks/` | yes | any (own tasks only) |
| `GET /api/v1/tasks/{id}` | yes | any (own tasks only) |
| `PUT /api/v1/tasks/{id}` | yes | any (own tasks only) |
| `PATCH /api/v1/tasks/{id}/complete` | yes | any (own tasks only) |
| `PATCH /api/v1/tasks/{id}/incomplete` | yes | any (own tasks only) |
| `PATCH /api/v1/tasks/{id}/undelete` | yes | any (own tasks only) |
| `DELETE /api/v1/tasks/{id}` | yes | any (own tasks only, soft delete) |
| `GET /api/v1/admin/tasks` | yes | **admin only** — every user's tasks |
| `GET /api/v1/admin/users` | yes | **admin only** — full user list |

Regular users can only ever see/modify their own tasks (enforced by `user_id` checks on every task route, independent of the role system).
Admins additionally get read access across all users via the two `/admin/*` routes

## API Versioning
All routes are namespaced under `/api/v1/`. Future breaking changes get a new `/api/v2/` router mounted alongside it, so existing clients don't break mid-migration

## Error Handling
- Expected errors (bad input, not found, wrong owner, bad credentials) return proper 4xx codes with a `detail` message via `HTTPException`
- Any unhandled exception is caught by a global handler and returns a generic 500 with no stack trace leaked to the client, the real error is logged server-side
- Pydantic validates all request bodies before a route ever runs (like username length, password length, required fields)

## Database
SQLite was used as I have more experience in using it. WAL mode is enabled for better concurrent-read performance. Check `SCALABILITY.md` for how this would change under production load

## Testing
Manually verified end-to-end: register (user + admin), login, full task CRUD, ownership checks (403 on other users' tasks), role checks (403 for non-admin on `/admin/*`), unauthenticated access (401), and Swagger docs reachability
