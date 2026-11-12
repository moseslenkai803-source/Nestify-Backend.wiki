# Getting Started

This guide explains how to prepare a local development environment for the Nestify Backend.

## 1. Overview

Nestify Backend is built with:

- **Python 3.12**
- **FastAPI** — API framework
- **PostgreSQL 16+** — relational database
- **PostGIS 3.4+** — geospatial database capabilities
- **SQLAlchemy 2.x** — ORM and database interaction
- **Alembic** — database schema migrations
- **Redis 7** — caching and rate-limiting infrastructure

Use the versions specified by the project's dependency and deployment configuration when preparing an environment.

## 2. Prerequisites

Install the following before starting:

- Git
- Python 3.12
- PostgreSQL with PostGIS enabled
- Redis 7 or a compatible Redis service
- A code editor, such as Visual Studio Code

You should also have access to the Nestify-Backend GitHub repository.

## 3. Clone the repository

```bash
git clone https://github.com/moseslenkai803-source/Nestify-Backend.git
cd Nestify-Backend
```

## 4. Create a virtual environment

Create and activate a Python virtual environment:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

## 5. Install dependencies

Install the project's Python dependencies:

```bash
pip install -r requirements.txt
```

Check that installed dependencies are consistent:

```bash
pip check
```

A successful check should report:

```text
No broken requirements found.
```

## 6. Configure environment variables

The application requires environment-specific configuration, including database and Redis connection details.

Before creating a local environment file:

1. Inspect the repository README and configuration files.
2. Identify the environment variables required by the current application settings.
3. Use the repository's example environment file if one exists.
4. Configure local database and Redis connection details.
5. Never commit `.env` files, credentials, API keys, or other secrets.

Do not copy production credentials into a local development environment.

## 7. Database preparation

Nestify uses PostgreSQL and PostGIS for relational and geospatial data.

Ensure that:

- PostgreSQL is running.
- The development database exists.
- PostGIS is installed and enabled on that database.
- The application database user has the required permissions.
- The configured database connection points to the intended development database.

Verify PostGIS using:

```sql
SELECT PostGIS_Full_Version();
```

**Important:** Never use the production database for local development or automated tests.

## 8. Redis preparation

Redis supports application functionality such as rate limiting.

Ensure that a Redis service is running and that the application's Redis configuration points to it.

Do not assume that process-local fallback behavior provides shared rate-limiting state across multiple application instances.

## 9. Database migrations

Nestify uses Alembic to manage database schema changes.

Before running the application against a development database, inspect the current migration state:

```bash
alembic current
alembic heads
```

Apply migrations using the project's documented migration procedure.

Do not manually modify the database schema to bypass migration history.

## 10. Running tests

The backend has an isolated test runner:

```bash
python scripts/run_isolated_tests.py tests
```

Use the isolated test runner rather than pointing tests at a normal development or production database.

Migration and Redis integration tests may have additional prerequisites. Consult the Testing & Quality Assurance page before running those suites.

## 11. Running the API

Use the application startup command documented in the repository README and current deployment configuration.

Do not assume that a development startup command is equivalent to the production server configuration.

## 12. Development standards

Before submitting changes:

- Understand the existing implementation before editing.
- Keep changes focused and reviewable.
- Add or update tests for changed behavior.
- Run relevant tests and the full test suite when appropriate.
- Run `git diff --check`.
- Review the complete diff before committing.
- Never commit secrets or local environment files.
- Update the Wiki when changes affect architecture, APIs, database schemas, security, or operational procedures.

## 13. Further reading

Continue with:

- System Architecture
- Database & Migrations
- Authentication & Authorization
- Testing & Quality Assurance
- Contribution Guide

---

**Repository:** https://github.com/moseslenkai803-source/Nestify-Backend

**Primary branch:** `main`