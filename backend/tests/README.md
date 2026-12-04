# Backend Tests

## Purpose

The `backend/tests/` directory contains automated tests for the backend, organized by test boundary.

## Folder Structure

```text
backend/tests/
├── api/                # HTTP endpoint tests (health.test.js + policies/ active; others are placeholders)
│   ├── health.test.js  # Overall Integration Gateway health check (GET /health)
│   ├── attendance/
│   ├── employees/
│   ├── holidays/
│   ├── integration/
│   ├── leave/
│   ├── policies/       # Active Vitest suite: config.js, test-data.js, policy_category.test.js
│   └── wfh/
├── contract/           # Inter-module client-provider contract tests (placeholder)
├── end_to_end/         # Full workflows through the Integration Gateway (placeholder)
├── integration/        # Multi-component + real database tests (placeholder)
└── unit/               # Isolated service/helper unit tests (placeholders for attendance, employees, holidays, leave, wfh)
```

## Test Layers

- **Unit testing (`unit/`)**: Planned isolated tests for module services and helpers using mocked repositories and clients (no DB or network). Currently `.gitkeep` placeholders.
- **API testing (`api/`)**: Black-box HTTP tests verifying status codes, headers, auth, validation, conflicts, and idempotency using **Vitest** and native `fetch()`:
  - `api/health.test.js`: Overall Integration Gateway `GET /health` check (`1` test)
  - `api/policies/policy_category.test.js`: `POL-API-014` `POST /api/v1/policy-categories` (`39` tests)
- **Integration testing (`integration/`, `contract/`, `end_to_end/`)**: Planned tests for database transactions, inter-module contracts, and end-to-end flows. Currently `.gitkeep` placeholders.

## Naming Conventions

- **Active Vitest API tests**: `<feature>.test.js` (e.g., `policy_category.test.js`, `health.test.js`).
- **Planned Pytest suites**: `test_<feature>.py` files and `test_<behavior>_<expected>` functions.

## Test Execution Commands

Start the FastAPI backend first on `http://127.0.0.1:8000` with `APP_ENV=local` and `EMP_ENABLE_MOCK_AUTH=true` (see [backend/README.md](../README.md#starting-the-server)), then run from the repository root (`npm install` required once):

```powershell
# Run all configured Vitest tests (40 tests across 2 files)
npm test

# Run overall health check test (1 test)
npm run test:health
npx vitest run backend/tests/api/health.test.js --reporter=verbose

# Run Policies API tests (39 tests)
npm run test:policies
npm run test:policies -- --reporter=verbose
npx vitest run backend/tests/api/policies/policy_category.test.js --reporter=verbose
```

Note: Only the Vitest suite above is currently implemented; `pytest` is not yet configured.

## Mock Data Isolation

- **Localhost & environment guard (`api/policies/config.js`)**: Refuses to run unless `TEST_ENV=local` and `API_BASE_URL` targets `127.0.0.1`, `localhost`, or `::1` (default `http://127.0.0.1:8000`, timeout `5000` ms).
- **Mock bearer tokens**: `config.js` maps `POLICY_TEST_*` env vars with local fallbacks matching `backend/modules/Policies/dependencies.py` (`mock-hr-authorized-token`, `mock-hr-other-org-token`, `mock-hr-no-permission-token`, `mock-employee-token`, `mock-admin-token`, `mock-super-admin-token`, `unknown-invalid-token`).
- **Collision-free test data (`api/policies/test-data.js`)**: Uses unique name/key generators (`createUniqueCategoryName`, `createExactLengthCategoryName`, `createOneCharCategoryCandidates`, `createUniqueIdempotencyKey`) for creation tests and fixed fixtures only for deterministic conflict/validation cases.
- **State reset**: No delete endpoint exists. Restart the Uvicorn server to clear test-created records and idempotency keys from `InMemoryPolicyCategoryRepository`, resetting to the two seeded categories (`"Code of Conduct"` in Org A and `"Leave"` in Org B).

## Future Database Testing Requirements

Once PostgreSQL and `shared/database/` are implemented, `integration/` tests should run against a dedicated test database or container using per-test rolled-back transactions so tests remain isolated and never mutate `DEV` or `PROD` data.
