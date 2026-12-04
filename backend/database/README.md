# Database

## Purpose

The `backend/database/` folder is the central workspace for Alembic configuration and PostgreSQL schema migrations.

## Folder Contents

```text
backend/database/
├── alembic.ini                 # Alembic configuration (empty placeholder)
├── README.md                   # Database documentation
└── migrations/
    ├── env.py                  # Alembic migration runner (empty placeholder)
    ├── script.py.mako          # Revision template (empty placeholder)
    └── versions/
        └── .gitkeep            # Versioned migration scripts directory
```

## Responsibilities

- **Primary PostgreSQL database**: Planned V1 relational store shared across modules, with each module logically owning its own tables.
- **Alembic configuration and migrations**: `alembic.ini` and `migrations/env.py` will load `DATABASE_URL` and shared `BaseModel` metadata to generate and apply versioned DDL scripts in `migrations/versions/`.
- **Where developers define database changes**: Define SQLAlchemy models inside each module's `models/` folder (e.g., `backend/modules/<module>/models/`), then generate a versioned Alembic revision in `migrations/versions/`. Never edit already-applied revisions or hardcode credentials in `alembic.ini`.

## Migration Commands

Migration execution commands are **not currently supported**. `alembic.ini`, `migrations/env.py`, `migrations/script.py.mako`, `backend/shared/database/*`, and `backend/scripts/run_migrations.py` are all empty placeholders.

## Current Status

- **PostgreSQL is not yet configured.**
- The only implemented feature (`POL-API-014` in `backend/modules/Policies/`) uses `InMemoryPolicyCategoryRepository` (`backend/modules/Policies/repositories/create_policy_category_repository.py`), which stores records in memory per process.

## Future DEV and TEST Requirements

When database integration is implemented:

- Provide `DATABASE_URL` via environment variables for `DEV` and `TEST` environments (never commit credentials).
- Configure `migrations/env.py` to import all module SQLAlchemy models via `shared/database/base_model.py`.
- Use an isolated test database (or container) with per-test transaction rollbacks for `backend/tests/integration/` so tests do not mutate `DEV` data or leak state.
