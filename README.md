# AI Question Generator — Backend

Django REST backend for an AI-powered exam-prep tool. Students and teachers upload lesson material (PDFs), and the system generates practice questions — multiple choice, true/false, and short answer — in the style of the new Egyptian secondary-school (Thanaweya Amma) exam format.

Built as a graduation project at the Faculty of Engineering, Tanta University (2026) by a six-person team (backend, AI, and frontend), and demoed live at the graduation defense.

**Stack:** Django · Django REST Framework · PostgreSQL · Celery · Redis · Docker Compose · JWT auth · drf-spectacular (OpenAPI) · deployed on Railway

---

## Why it's asynchronous

Question generation is slow: the AI service chunks the lesson, extracts main ideas, and runs model inference, which can take minutes per request. Doing that inside an HTTP request would tie up the web server and time out the client.

So the API never waits for the model. It records the request, hands the work to a background worker, and answers immediately with `202 Accepted`. The client polls for status until the questions are ready.

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Django API
    participant DB as PostgreSQL
    participant Q as Redis (broker)
    participant W as Celery worker
    participant AI as AI service (Savaal)

    C->>API: POST /api/generators/generation-requests/
    API->>DB: save request (PENDING)
    API->>Q: enqueue task
    API-->>C: 202 Accepted + request id
    Q->>W: deliver task
    W->>DB: status = PROCESSING
    W->>AI: generate questions (batched)
    AI-->>W: questions
    W->>DB: save questions, status = COMPLETED
    loop until finished
        C->>API: GET /generation-requests/{id}/
        API-->>C: current status
    end
    C->>API: GET /api/generators/generated-questions/
```

**Reliability details:**
- **Batching.** Large requests are split so no single AI call asks for more than `AI_SERVICE_GENERATE_BATCH_SIZE` questions (default 10).
- **Retries.** A failed task is retried up to 3 times, 30 seconds apart.
- **Honest status.** A request ends as `COMPLETED`, `COMPLETED_WITH_ERRORS` (some question types failed), or `FAILED`, with the reason stored in `error_log`.

---

## Project structure

| App | Responsibility |
|-----|----------------|
| `authentication` | Registration, JWT login/refresh/logout, user profile |
| `curriculum` | Projects, uploaded source files, lessons, and the file→lesson mapping; one-time AI setup of a project's lessons (upload → chunk → index) |
| `generators` | Generation requests, per-lesson question settings, generated questions, question types; the Celery task that talks to the AI service |
| `config` | Settings, URL routing, Celery app |

---

## Run it locally

Requires Docker and Docker Compose.

```bash
git clone https://github.com/AI-Question-Generator/grad-project-backend.git
cd grad-project-backend
cp .env.example .env          # then set SECRET_KEY and AI_SERVICE_URL
docker compose up --build
```

This starts four containers: `web` (Gunicorn on :8000, runs migrations on boot), `celery_worker`, `db` (PostgreSQL 15, exposed on :5431), and `redis`.

Then open:
- **API docs (Swagger):** http://localhost:8000/api/docs/
- **Admin:** http://localhost:8000/admin/ (create a user with `docker compose exec web python manage.py createsuperuser`)

> Question generation needs a reachable AI service at `AI_SERVICE_URL`. Without one, you can still exercise auth, curriculum, and request/status endpoints.

---

## API overview

Every endpoint except register/login requires a JWT (`Authorization: Bearer <token>`), and users can only access their own projects and data. The full, always-current contract is in Swagger at `/api/docs/`.

| Prefix | Main resources |
|--------|----------------|
| `/api/auth/` | `register/`, `login/`, `token/refresh/`, `logout/`, `profile/`, `change-password/` |
| `/api/curriculum/` | `projects/` (plus `setup-status`), `source-files/`, `lessons/`, `lesson-sources/` |
| `/api/generators/` | `generation-requests/` (create, poll), `generated-questions/`, `question-types/` |

**Typical flow:** create a project → upload source files → create lessons and link files → wait for project AI setup → POST a generation request → poll its status → fetch the generated questions.

---

## Deploying on Railway

Run the web app and the Celery worker as **separate Railway services** built from this repo, plus Railway's PostgreSQL and Redis plugins. Point Celery at Railway's Redis URL, not `localhost`.

| Variable | Notes |
|----------|-------|
| `DATABASE_URL` | From the Railway PostgreSQL plugin |
| `REDIS_URL` / `REDIS_PRIVATE_URL` | From the Railway Redis plugin; or set `CELERY_BROKER_URL` + `CELERY_RESULT_BACKEND` explicitly |
| `SECRET_KEY`, `DEBUG=False` | |
| `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS` | Your `*.up.railway.app` domain |
| `AI_SERVICE_URL` | Base URL of the AI service |

Worker start command:

```bash
celery -A config worker -l info --concurrency=1
```

On a small instance, if the worker is killed for memory, fall back to `--pool=solo`.

---

## Status

Graduation project, completed and demoed in 2026. It is no longer actively maintained; the AI service it depends on is not guaranteed to be online.
