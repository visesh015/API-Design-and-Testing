# Backend

## Purpose

The `backend/` directory houses the FastAPI server, Integration Gateway, domain modules, shared infrastructure, database migration setup, scripts, and automated tests.

## Architecture

The backend uses a service-based modular monolith layout:

- **Integration Gateway (`integration/`)**: Main FastAPI entry point (`integration/main.py`) and planned BFF aggregation layer.
- **Domain Modules (`modules/`)**: Seven isolated domain modules (`attendance`, `employees`, `engagement`, `holidays`, `leave`, `Policies`, `wfh`).
- **Shared (`shared/`)**: Planned cross-cutting infrastructure (auth, config, database, exceptions, middleware, schemas, audit, helpers).
- **Database (`database/`)**: Planned Alembic configuration and migrations for PostgreSQL.
- **Tests (`tests/`)**: Automated test suites (currently Vitest HTTP API tests for `Policies`).

## Requirements

- **Python**: 3.14+
- **Python packages**: `fastapi==0.165.1`, `uvicorn`, `opentelemetry-api==1.45.0`
  - Note: `pyproject.toml` is currently an empty placeholder, so dependencies are installed directly into a virtual environment.
  - Pinning `opentelemetry-api==1.45.0` avoids a `TypeError` in `fastapi==0.165.1` telemetry (`_logs.get_logger`) with `opentelemetry-api==1.46.0`.

## Virtual Environment Setup

From the repository root:

```powershell
uv venv .venv
uv pip install --python .venv\Scripts\python.exe fastapi==0.165.1 uvicorn opentelemetry-api==1.45.0
```

(Or with standard `venv`/`pip`: `python -m venv .venv` and `.venv\Scripts\pip install fastapi==0.165.1 uvicorn opentelemetry-api==1.45.0`.)

## Environment Variables

`.env.example` is currently an empty placeholder. Local mock authentication in `modules/Policies/dependencies.py` requires:

- `APP_ENV=local`
- `EMP_ENABLE_MOCK_AUTH=true`

Without these variables, authenticated endpoints return `503 SERVICE_UNAVAILABLE`.

## Starting the Server

Run from `backend/`:

```powershell
Set-Location backend
$env:APP_ENV = "local"
$env:EMP_ENABLE_MOCK_AUTH = "true"
..\.venv\Scripts\python.exe -m uvicorn integration.main:app --host 127.0.0.1 --port 8000
```

Interactive OpenAPI docs are available at `http://127.0.0.1:8000/docs`.

## Health Check

```powershell
Invoke-RestMethod -Uri "http://127.0.0.1:8000/health"
```

Expected response (`200 OK`):

```json
{"status": "ok"}
```

## Basic API Development Flow

1. Define Pydantic request/response schemas in `<module>/schemas/`.
2. Define domain models in `<module>/models/` and persistence in `<module>/repositories/`.
3. Implement business logic and validation in `<module>/services/`.
4. Expose FastAPI routes in `<module>/controllers/` and wire dependencies/exceptions.
5. Export an `APIRouter` in `<module>/main.py` and register it in `integration/main.py`.
6. Add API tests under `tests/api/` and verify against the running server.

## Backend Folders

- [Database](database/README.md)
- [Documentation](docs/README.md)
- [Integration Gateway](integration/README.md)
- [Domain Modules](modules/README.md)
- [Scripts](scripts/README.md)
- [Shared Infrastructure](shared/README.md)
- [Tests](tests/README.md)
