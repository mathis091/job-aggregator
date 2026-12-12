# EuroTech: Job Aggregator Europe

**One search for tech jobs across 18 European countries. Offers are filtered to Europe, normalised, converted to EUR and given a short AI summary.**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js_16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?logo=tailwindcss&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_15-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

![EuroTech landing page](docs/assets/landing.png)

---

## Overview

Tech job offers in Europe are spread across many boards, countries and currencies, which makes them hard to compare. **EuroTech** fixes this. It pulls offers from the WeLoveDevs API, keeps only the ones located in Europe, normalises them into one schema (salaries converted to EUR), adds a short summary from a small language model, and stores them in PostgreSQL. A Next.js frontend then lets users search, filter and browse the offers.

The platform has three services, orchestrated with Docker Compose:

```
                ┌──────────────────────┐
  Browser ───►  │  frontend (Next.js)  │  :3000
                └──────────┬───────────┘
                           │ REST + JWT cookie
                ┌──────────▼───────────┐        ┌───────────────────┐
                │  backend (FastAPI)   │ ─────► │  WeLoveDevs API   │
                │  auth · offers ·     │        └───────────────────┘
                │  admin · ingestion   │  :8000
                │  flan-t5 summarizer  │
                └──────────┬───────────┘
                           │ SQLAlchemy
                ┌──────────▼───────────┐
                │  db (PostgreSQL 15)  │  :5432
                └──────────────────────┘
```

### Services

| Service    | Tech                                   | Role |
|------------|----------------------------------------|------|
| `frontend` | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/Radix, MUI X Charts | Landing page, job search, offer details, user dashboard, admin panel, login and register |
| `backend`  | Python, FastAPI, SQLAlchemy, Pydantic, Hugging Face Transformers | REST API, JWT auth, RBAC, ingestion pipeline, AI summaries, Prometheus metrics |
| `db`       | PostgreSQL 15 (alpine)                 | Users and offers. The schema in `backend/schemas.sql` is applied on first boot |

All three services have Docker healthchecks. The backend waits for a healthy database, and the frontend waits for a healthy backend.

### Ingestion pipeline

An admin triggers ingestion (`POST /admin/ingest`). It runs as a background task in `backend/app/services/ingestion/`:

1. **Fetch**: pages through the WeLoveDevs API (`welovedevs.py`)
2. **Geo-filter**: keeps only European countries (`geo_filter.py`)
3. **Normalise**: cleans fields, strips markdown, parses locations, converts salaries to EUR (`normaliser.py`)
4. **Summarise**: creates a short summary of each description with `google/flan-t5-small` (`services/summarizer.py`)
5. **Save**: upserts into PostgreSQL by external ID (`save.py`)

`GET /admin/ingestion/status` shows the progress and logs of each step.

---

## Features

- **Job search** with pagination and filters you can combine: keyword, countries, contract type, remote, salary range and tech stack
- **Offer details page** with the AI-generated summary
- **Authentication**: register, login and logout. The JWT is stored in an HttpOnly cookie, passwords are hashed with bcrypt, and password complexity is enforced
- **Role-based access** (`user` / `admin`). Next.js middleware protects `/jobs`, `/dashboard` and `/admin`
- **Admin panel**: start ingestion, follow its logs, moderate offers (show or hide them) and list users with pagination
- **User dashboard** with metrics and charts
- **Security hardening**: rate limit on login (slowapi), secure headers middleware, CSRF protection, a global error handler that does not leak stack traces, and an HTTPS redirect in production
- **Observability**: Prometheus metrics at `/metrics` and a health check at `/health`
- **Accessibility**: Lighthouse/WCAG audit in [`docs/WCAG/`](docs/WCAG/ACCESSIBILITY.md)

---

## Tech stack

| Layer     | Tools |
|-----------|-------|
| Frontend  | Next.js 16, React 19, TypeScript 5, Tailwind CSS 4, shadcn / Radix UI, MUI X Charts, Recharts, lucide-react, flag-icons |
| Backend   | FastAPI, Uvicorn, SQLAlchemy 2, Pydantic 2, python-jose (JWT), passlib/bcrypt, slowapi, fastapi-csrf-protect, prometheus-fastapi-instrumentator, httpx |
| AI        | Hugging Face Transformers + PyTorch (`google/flan-t5-small`, downloaded when the image is built) |
| Database  | PostgreSQL 15 |
| DevOps    | Docker, Docker Compose, GitHub Actions on self-hosted runners |
| Quality   | pytest, flake8, black, isort, ESLint, `tsc --noEmit` |

---

## Project structure

```
.
├── backend/
│   ├── app/
│   │   ├── core/            # config, database engine, security (JWT, bcrypt, rate limit, headers)
│   │   ├── middleware/      # global error handler
│   │   ├── models/          # SQLAlchemy models (User, Offer)
│   │   ├── routes/          # auth, offers, users, admin
│   │   ├── schemas/         # Pydantic schemas
│   │   ├── services/
│   │   │   ├── ingestion/   # WeLoveDevs client, geo-filter, normaliser, save, pipeline state
│   │   │   └── summarizer.py
│   │   └── main.py          # FastAPI app, middlewares, /health, /metrics
│   ├── tests/               # pytest (API + normaliser / geo-filter)
│   ├── schemas.sql          # database schema, applied on first boot
│   └── Dockerfile
├── frontend/src/
│   ├── app/                 # pages: /, /jobs, /jobs/[id], /dashboard, /admin, /login, /register
│   ├── components/          # JobCard, Navbar, SalaryBadge, dashboard widgets, ...
│   ├── lib/                 # API client (api.ts) and TypeScript types
│   ├── middleware.ts        # route protection
│   └── Dockerfile
├── docs/                    # ADRs, ERD, product discovery, legal/privacy, WCAG audit
├── .github/workflows/ci.yml
└── docker-compose.yml
```

---

## Getting started

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) with Docker Compose v2
- Git
- A WeLoveDevs API key (needed only to ingest offers)

You do not need Python, Node or PostgreSQL on your machine: everything runs in containers.

### 1. Clone

```bash
git clone https://github.com/mathis091/job-aggregator.git
cd job-aggregator
```

### 2. Configure the environment

Docker Compose loads the backend configuration from `backend/.env`. Create it from the template:

```bash
cp .env.example backend/.env
```

Then fill in the empty values:

```env
POSTGRES_USER=jobapp            # must match docker-compose.yml
POSTGRES_PASSWORD=your_password # must match docker-compose.yml
POSTGRES_DB=jobdb

JWT_SECRET=your_long_random_secret_at_least_32_chars
JWT_ALGORITHM=HS512
JWT_ACCESS_TOKEN_EXPIRE_MINUTES=60
JWT_REFRESH_TOKEN_EXPIRE_DAYS=7

WELOVEDEVS_API_KEY=your_api_key
```

> The `db` service sets its credentials directly in `docker-compose.yml`. Make sure the `POSTGRES_*` values in `backend/.env` match them.
> After you edit `backend/.env`, run `docker compose up -d --force-recreate backend` so the new values are loaded.

### 3. Run

```bash
docker compose up --build
```

The first build takes a few minutes because it installs PyTorch and downloads the summarisation model.

| Service             | URL                          |
|---------------------|------------------------------|
| Frontend            | http://localhost:3000        |
| Backend API         | http://localhost:8000        |
| Swagger / OpenAPI   | http://localhost:8000/docs   |
| Health check        | http://localhost:8000/health |
| Prometheus metrics  | http://localhost:8000/metrics |

---

## Usage

### Load job offers

The database starts empty. To fill it, you need an admin account.

1. Register at http://localhost:3000/register.
2. Promote your account to admin:

   ```bash
   docker compose exec db psql -U jobapp -d jobdb -c \
     "UPDATE users SET role = 'admin' WHERE email = 'you@example.com';"
   ```

3. Start ingestion from the admin panel (http://localhost:3000/admin) or with the API:

   ```bash
   # Log in and store the auth cookie
   curl -sc cookies.txt -X POST http://localhost:8000/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email":"you@example.com","password":"your_password"}'

   # Start ingestion in the background (202 Accepted)
   curl -sb cookies.txt -X POST http://localhost:8000/admin/ingest

   # Check its progress
   curl -sb cookies.txt http://localhost:8000/admin/ingestion/status
   ```

### Query offers

```bash
# Remote Python offers in France or Germany paying at least 50k EUR
curl "http://localhost:8000/offers?countries=FR,DE&stack=Python&remote=full&min_salary=50000&page=0&size=20"

# A single offer
curl http://localhost:8000/offers/<offer_id>
```

### API overview

| Method | Endpoint                       | Access | Description |
|--------|--------------------------------|--------|-------------|
| POST   | `/auth/register`               | public | Create an account |
| POST   | `/auth/login`                  | public, rate-limited | Log in (sets an HttpOnly JWT cookie) |
| POST   | `/auth/logout`                 | user   | Clear the session |
| GET    | `/auth/me`                     | user   | Current user |
| PATCH  | `/users/me`                    | user   | Update your profile |
| GET    | `/offers`                      | public | Paginated, filterable list of active offers |
| GET    | `/offers/{id}`                 | public | Offer details |
| POST   | `/admin/ingest`                | admin  | Start the ingestion pipeline |
| GET    | `/admin/ingestion/status`      | admin  | Pipeline state and logs |
| GET    | `/admin/offers`                | admin  | List offers |
| PATCH  | `/admin/offers/{id}`           | admin  | Show or hide an offer |
| GET    | `/admin/users`                 | admin  | Paginated user list |

### Useful commands

```bash
docker compose down                     # stop the stack
docker compose down -v                  # stop and wipe the database
docker compose logs -f backend          # follow the backend logs
docker compose exec backend /app/.venv/bin/pytest tests/ -v   # run the backend tests
docker compose exec db psql -U jobapp -d jobdb                 # open a Postgres shell
```

Passwords must be at least 12 characters long and include an uppercase letter, a lowercase letter, a digit and one of `@$!%*?&`.

---

## Continuous integration

`.github/workflows/ci.yml` runs on pushes and pull requests to `main` and `dev`, on self-hosted runners:

- **Backend**: flake8, black and isort checks, then pytest against a PostgreSQL 15 service container
- **Frontend**: ESLint, TypeScript type check and `next build`
- **Docker smoke test** (on `main`): builds and starts the whole stack, then checks `GET /health`

---

## Screenshots

| Landing page | Registration |
|---|---|
| ![Landing page](docs/assets/landing.png) | ![Registration](docs/assets/register.png) |

Lighthouse accessibility reports for the jobs list, job details and registration pages are in [`docs/WCAG/screenshots/`](docs/WCAG/screenshots/).

---

## Documentation

- [Architecture Decision Records](docs/ADR/): architecture, Europe scope, data model, CI, product
- [ERD](docs/ERD.md): database entity-relationship diagram
- [Product discovery](docs/PRODUCT.md): market scan and product goals
- [Anti-scraping](docs/ANTI-SCRAPING.md), [Legal](docs/LEGAL.md), [Privacy](docs/PRIVACY.md), [Terms](docs/TERMS.md)
- [Accessibility](docs/WCAG/ACCESSIBILITY.md)

---

## Team

| Name | GitHub | Main areas |
|------|--------|------------|
| Pornraksa Suksawaeng | [@PornraksaSuksawaeng](https://github.com/PornraksaSuksawaeng) | Data engineering, ingestion, backend, Docker, CI |
| Ilias Dehri | [@IliasTAKEYOU](https://github.com/IliasTAKEYOU) | Security, backend |
| Leo Bellard | Leo Bellard | AI summarisation, frontend dashboard |
| Mathis Monnin | [@mathis091](https://github.com/mathis091) | Frontend, authentication |

---

## Context

This is a second-year team project at **Epitech Montpellier** (Bachelor, promo 2028), built from April to May 2026. It is a school project for learning, not a production service.

## License

Released under the European Union Public Licence (EUPL). See [LICENSE](LICENSE).
