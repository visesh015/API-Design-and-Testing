# Domain Modules

## Purpose

The `backend/modules/` directory houses autonomous business domain modules. Each module encapsulates its own routes, schemas, business rules, models, and persistence without importing repositories or models from other modules.

## The Seven EMP Modules

| Module | Purpose | Status |
|---|---|---|
| `attendance` | Time tracking, clock-in/out, regularization, and reporting | Placeholder scaffolding |
| `employees` | Employee profiles, roles, and organizational hierarchy | Placeholder scaffolding |
| `engagement` | Employee feedback, engagement surveys, and recognition | Placeholder scaffolding |
| `holidays` | Public, regional, and optional holiday calendars | Placeholder scaffolding |
| `leave` | Leave requests, quotas, balances, and approvals | Placeholder scaffolding |
| `Policies` | Company policy categories and compliance management | Active (`POL-API-014` implemented) |
| `wfh` | Work-from-home requests, quotas, and approvals | Placeholder scaffolding |

## Common Module Structure

Each module follows the same layered layout:

```text
<module>/
├── __init__.py
├── main.py             # Module APIRouter combining controller routers
├── dependencies.py     # FastAPI dependencies (auth, services, sessions)
├── exceptions.py       # Domain exceptions and error handlers
├── controllers/        # FastAPI route handlers
├── schemas/            # Pydantic request/response/error schemas
├── services/           # Business rules, validation, idempotency, auditing
├── repositories/       # Data persistence (DB or in-memory)
├── models/             # Domain/ORM data models
├── clients/            # Internal HTTP clients for calling other modules
└── helpers/            # Stateless domain calculation utilities
```

## Layer Responsibilities

- **Controllers (`controllers/`)**: Parse HTTP requests, enforce headers/query rules, invoke dependencies, validate schemas, and return serialized responses.
- **Dependencies (`dependencies.py`)**: Inject authenticated caller context, role/permission guards, and service instances.
- **Schemas (`schemas/`)**: Define strict Pydantic input validation and response/error envelopes.
- **Services (`services/`)**: Enforce domain business rules, uniqueness/conflict checks, idempotency, transactions, and auditing.
- **Repositories (`repositories/`)**: Perform data lookups and atomic persistence without leaking storage details upward.
- **Models (`models/`)**: Define domain entities and enums (or SQLAlchemy ORM tables once database integration is added).
- **Exceptions (`exceptions.py`)**: Map domain and validation failures to safe HTTP status codes and `ErrorResponseEnvelope` payloads.

## Naming Conventions

- **Module folders**: Lowercase domain names (`attendance`, `employees`, `engagement`, `holidays`, `leave`, `wfh`); `Policies` retains its existing capitalized directory name.
- **Files**: `snake_case.py` (e.g., `create_policy_category_controller.py`).
- **Classes**: `PascalCase` (e.g., `CreatePolicyCategoryService`, `PolicyCategoryModel`).
- **Functions & methods**: `snake_case` (e.g., `create_policy_category`).

## Request-Response Flow (Reference: Create Policy Category)

Implemented endpoint `POL-API-014` (`POST /api/v1/policy-categories`):

1. Request hits `Policies/controllers/create_policy_category_controller.py`.
2. `Policies/dependencies.py` (`require_hr_category_creator`) verifies `APP_ENV=local`, `EMP_ENABLE_MOCK_AUTH=true`, the bearer token, active `HR` role, and `policies:category:create` permission.
3. Controller rejects query params (`422`), non-JSON `Content-Type` (`415`), empty/malformed JSON (`400`), and validates `CreatePolicyCategoryRequest` (`422`) from `Policies/schemas/create_policy_category_schema.py`.
4. Controller calls `CreatePolicyCategoryService.create_policy_category()` in `Policies/services/create_policy_category_service.py`, which checks idempotency keys, normalizes `categoryName`, checks duplicates (`409`), persists a `PolicyCategoryModel` via `InMemoryPolicyCategoryRepository` (`Policies/repositories/create_policy_category_repository.py`), and computes `categoryETag`.
5. Controller returns `201 Created` with `CreatePolicyCategoryResponse`, `X-Request-Id`, and `Cache-Control: no-store`. Errors raised via `Policies/exceptions.py` are formatted as `ErrorResponseEnvelope`.

## Registering a New Endpoint

1. Add request/response schemas in `<module>/schemas/`, service logic in `<module>/services/`, and repository/model updates if needed.
2. Create an `APIRouter` route handler in `<module>/controllers/`.
3. Include the controller router in `<module>/main.py` (`router.include_router(...)`).
4. Ensure the module router and exception handlers are registered in `backend/integration/main.py`.
