# Integration Gateway

## Purpose

The `backend/integration/` layer serves two roles: hosting the main FastAPI application entry point (`main.py`) and acting as the planned Backend-for-Frontend (BFF) gateway for cross-module aggregation.

## Folder Contents

```text
backend/integration/
├── __init__.py
├── main.py             # Active FastAPI app entry point and router registration
├── dependencies.py     # Gateway dependencies (empty placeholder)
├── exceptions.py       # Gateway exceptions (empty placeholder)
├── clients/            # Internal HTTP clients for domain modules (empty placeholders)
├── controllers/        # Frontend-facing composite controllers (empty placeholders)
├── schemas/            # Composite request/response DTOs (empty placeholders)
└── services/           # Cross-module orchestration services (empty placeholders)
```

## Responsibilities

### Main Application & Router Registration (`main.py`)

- Instantiates the `FastAPI(title="Employee Management Portal API")` app.
- Registers module exception handlers (`register_policies_exception_handlers(app)`).
- Mounts module routers (`app.include_router(policies_router)`).
- Exposes the service health endpoint `GET /health`.

### Level 1 — Frontend Integration (Planned)

- Expose UI-tailored endpoints in `controllers/` (`admin_controller.py`, `dashboard_controller.py`, `employee_controller.py`, `hr_controller.py`).
- Validate composite request/response payloads in `schemas/`.
- Enforce caller authentication, role checks, and tenancy context in `dependencies.py`.

### Level 2 — Cross-Module Integration (Planned)

- Orchestrate concurrent calls across domain modules (`attendance`, `employees`, `holidays`, `leave`, `wfh`) in `services/` using `clients/`.
- Aggregate partial responses into composite DTOs and translate downstream errors/timeouts in `exceptions.py`.
- Never access module databases or import module repositories/ORM models directly.

## Current Status

- **Implemented**: `main.py` mounts `modules.Policies.main.router`, registers Policies exception handlers, and serves `GET /health`.
- **Pending**: `dependencies.py`, `exceptions.py`, `clients/`, `controllers/`, `schemas/`, and `services/` contain empty placeholder files only.
