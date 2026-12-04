# Employee Management Portal (EMP)

## Purpose

The Employee Management Portal is a service-based modular monorepo providing backend domain APIs, an integration gateway, and a workspace for the frontend client application.

## EMP Modules

The backend (`backend/modules/`) is organized into seven domain modules:

- `attendance` — Time tracking, clock-in/out, regularization, and reporting
- `employees` — Employee profiles, roles, and organizational hierarchy
- `engagement` — Employee feedback, surveys, and recognition
- `holidays` — Public, regional, and optional company holiday calendars
- `leave` — Leave requests, quotas, balances, and approvals
- `Policies` — Company policy categories and compliance management (currently active for `POL-API-014`)
- `wfh` — Work-from-home requests, allocations, and approvals

## Technology Stack

- **Backend**: Python 3.14+, FastAPI, Uvicorn, Pydantic
- **API Testing**: Node.js, Vitest (`npm test` / `npm run test:policies`)
- **Database (Planned)**: PostgreSQL, SQLAlchemy, Alembic (currently using in-memory storage in `Policies`)
- **Frontend**: Pending implementation

## Repository Structure

```text
EMP-Policies-API/
├── backend/            # FastAPI backend (integration gateway, modules, shared, database, scripts, tests)
├── frontend/           # Frontend client workspace (placeholder)
├── package.json        # Root Vitest API test runner configuration
├── .gitignore          # Git ignore rules
└── README.md           # Repository overview
```

## Getting Started

1. **Install API test dependencies** (from the repository root):
   ```powershell
   npm install
   ```
2. **Set up and start the backend server** following [backend/README.md](backend/README.md).
3. **Run the Policies API test suite** (with the backend running on `http://127.0.0.1:8000`):
   ```powershell
   npm run test:policies -- --reporter=verbose
   ```

## Documentation

- [Backend Documentation](backend/README.md)
- [Frontend Documentation](frontend/README.md)
