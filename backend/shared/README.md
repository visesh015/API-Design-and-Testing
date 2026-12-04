# Shared Infrastructure

## Purpose

The `backend/shared/` package provides domain-agnostic cross-cutting technical components intended for reuse by domain modules and the Integration Gateway.

## Folder Contents

| Subfolder | Intended Responsibility | Status |
|---|---|---|
| `audit/` | `audit_service.py`, `audit_repository.py` — immutable business audit trail logging | Placeholder (`0` bytes) |
| `config/` | `settings.py` — typed environment configuration via Pydantic settings | Placeholder (`0` bytes) |
| `database/` | `base_model.py`, `connection.py`, `session.py` — SQLAlchemy engine, `AsyncSession` `get_db()`, and `BaseModel` | Placeholder (`0` bytes) |
| `exceptions/` | `base_exception.py`, `exception_handlers.py` — shared exception hierarchy and global FastAPI handlers | Placeholder (`0` bytes) |
| `helpers/` | `datetime_helper.py`, `validation_helper.py` — pure UTC/ISO datetime and string validation helpers | Placeholder (`0` bytes) |
| `middleware/` | `request_context.py`, `access_logging.py`, `error_middleware.py` — request IDs, access logs, and fail-safe 500 handling | Placeholder (`0` bytes) |
| `schemas/` | `success_response.py`, `error_response.py`, `pagination.py` — standard API response and pagination envelopes | Placeholder (`0` bytes) |
| `security/` | `jwt_handler.py`, `authentication.py`, `authorization.py` — Firebase/JWT verification and role/scope guards | Placeholder (`0` bytes) |

## Key Responsibilities (Planned vs. Current)

- **Authentication & authorization (`security/`)**: Planned Firebase/JWT verification (`get_current_user`, `require_role`, `require_scope`). Currently, `Policies` implements isolated local mock bearer authentication in `backend/modules/Policies/dependencies.py`.
- **Configuration (`config/`)**: Planned centralized `Settings` model. Currently, `Policies` reads `APP_ENV` and `EMP_ENABLE_MOCK_AUTH` via `os.getenv`.
- **Database connections (`database/`)**: Planned SQLAlchemy async engine, pool, `get_db()` dependency, and shared `BaseModel`. Currently unimplemented; `Policies` uses an in-memory repository.
- **Common exceptions & utilities (`exceptions/`, `schemas/`, `middleware/`, `audit/`, `helpers/`)**: Planned global error envelopes, request context middleware, audit logging, and stateless helpers. Currently, `Policies` defines module-local exceptions (`backend/modules/Policies/exceptions.py`), error envelopes, and in-memory audit/transaction stubs.

## Rules for Reusable Code

- Keep all `shared/` code strictly domain-agnostic (no Attendance, Employees, Leave, Holidays, WFH, Policies, or Engagement business rules).
- Never import from `backend/modules/` or `backend/integration/` inside `backend/shared/`.
- Never hardcode credentials, tokens, or secrets; mask sensitive headers and payloads in logs and error responses.

## Current Status

- **Implemented**: None (only package `__init__.py` and placeholder source files exist, all `0` bytes).
- **Pending**: All `shared/` submodules are awaiting implementation.
