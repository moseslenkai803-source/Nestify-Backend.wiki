<h1><span>Getting Started</span></h1><p><span>This guide explains how to prepare, configure, run, and test the Nestify Backend locally.</span></p><p><span>For the broader product vision and architectural overview, see the repository's </span><a href="https://github.com/moseslenkai803-source/Nestify-Backend/blob/main/README.md"><span>README</span></a><span>.</span></p><h2><span>1. Technology stack</span></h2>
Technology | Purpose
-- | --
Python 3.12 | Primary programming language
FastAPI | REST API framework
PostgreSQL | Relational database
PostGIS | Geospatial database capabilities
SQLAlchemy 2.x | ORM and database access
Alembic | Database migrations
Pydantic | Configuration and data validation
Redis | Shared rate-limiting infrastructure
pytest | Automated testing
Docker | Isolated integration-test infrastructure
Uvicorn | ASGI application server

<p><span>The readiness endpoint checks database connectivity. In staging and production, it also checks Redis availability.</span></p><h2><span>9. Run the email outbox worker</span></h2><p><span>The email outbox worker runs separately from the API.</span></p><p><span>Start it with:</span></p><pre><code><span>python -m app.workers.email_outbox</span></code></pre><p><span>Outside development, employee invitation emails are queued through an encrypted transactional outbox.</span></p><p><span>The API and worker must use compatible database, SMTP, and outbox-encryption configuration.</span></p><p><span>A successful invitation API response confirms that the invitation and email job were committed. It does not guarantee that the email has already been delivered.</span></p><p><span>See the Deployment &amp; Operations page for the worker's delivery and retry behavior.</span></p><h2><span>10. Run automated tests safely</span></h2><p><span>Nestify provides an isolated test runner:</span></p><pre><code><span>python scripts/run_isolated_tests.py tests</span></code></pre><p><span>The runner:</span></p><ol start="1"><li><p><span>Starts a disposable PostgreSQL/PostGIS container.</span></p></li><li><p><span>Creates a unique test database and run identity.</span></p></li><li><p><span>Verifies that the database belongs to the current test run.</span></p></li><li><p><span>Applies Alembic migrations.</span></p></li><li><p><span>Runs the requested pytest suite.</span></p></li><li><p><span>Removes the container after the test process exits.</span></p></li></ol><p><span>To run a specific test group:</span></p><pre><code><span>python scripts/run_isolated_tests.py tests/integration</span></code></pre><pre><code><span>python scripts/run_isolated_tests.py tests/units</span></code></pre><p><span>To run a focused test:</span></p><pre><code><span>python scripts/run_isolated_tests.py tests/units/test_contractor_service.py</span></code></pre><p><span>Pure unit tests that do not require a database can run directly without Docker.</span></p><p><strong><span>Database safety rule:</span></strong><span> Database-backed tests must use the isolated runner. Never point automated tests at the normal development or production database.</span></p><h2><span>11. Database migration workflow</span></h2><p><span>Nestify uses Alembic to manage schema changes.</span></p><p><span>A typical workflow is:</span></p><pre><code><span>Model or schema change
        ↓
Create migration
        ↓
Review migration
        ↓
Test migration
        ↓
Apply migration
        ↓
Verify database state</span></code></pre><p><span>Do not manually modify production database schemas to bypass migration history.</span></p><h2><span>12. Development standards</span></h2><p><span>Before submitting changes:</span></p><ul><li><p><span>Understand the existing implementation before editing.</span></p></li><li><p><span>Keep changes focused and reviewable.</span></p></li><li><p><span>Add or update tests for changed behavior.</span></p></li><li><p><span>Run the relevant test suites.</span></p></li><li><p><span>Run </span><code><span>git diff --check</span></code><span>.</span></p></li><li><p><span>Review the complete Git diff.</span></p></li><li><p><span>Never commit secrets or local environment files.</span></p></li><li><p><span>Update relevant documentation when implementation changes affect system behavior.</span></p></li></ul><h2><span>13. Further reading</span></h2><p><span>Continue with the engineering handbook pages:</span></p><ul><li><p><span>System Architecture</span></p></li><li><p><span>Database &amp; Migrations</span></p></li><li><p><span>Authentication &amp; Authorization</span></p></li><li><p><span>Property &amp; Address Plate Lifecycle</span></p></li><li><p><span>API Reference</span></p></li><li><p><span>Testing &amp; Quality Assurance</span></p></li><li><p><span>Deployment &amp; Operations</span></p></li><li><p><span>Security &amp; Maintenance</span></p></li><li><p><span>Contribution Guide</span></p></li></ul><div><hr></div><p><strong><span>Repository:</span></strong><span> </span><a href="https://github.com/moseslenkai803-source/Nestify-Backend"><span>Nestify-Backend</span></a></p><p><strong><span>Primary branch:</span></strong><span> </span><code><span>main</span></code></p><p><strong><span>Dependency manifest:</span></strong><span> </span><code><span>requirements.txt</span></code></p><p><strong><span>Environment template:</span></strong><span> </span><code><span>.env.example</span></code></p># Getting Started

This guide explains how to prepare, configure, run, and test the Nestify Backend locally.

For the broader product vision and architectural overview, see the repository's [[README](https://github.com/moseslenkai803-source/Nestify-Backend/blob/main/README.md)](https://github.com/moseslenkai803-source/Nestify-Backend/blob/main/README.md).

## 1. Technology stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Primary programming language |
| FastAPI | REST API framework |
| PostgreSQL | Relational database |
| PostGIS | Geospatial database capabilities |
| SQLAlchemy 2.x | ORM and database access |
| Alembic | Database migrations |
| Pydantic | Configuration and data validation |
| Redis | Shared rate-limiting infrastructure |
| pytest | Automated testing |
| Docker | Isolated integration-test infrastructure |
| Uvicorn | ASGI application server |

The exact Python dependencies and versions are pinned in `requirements.txt`.

## 2. Prerequisites

Install the following:

- Git
- Python 3.12
- PostgreSQL with PostGIS enabled
- Docker Engine (required for the isolated test runner)
- Redis (optional for local development; required in staging and production)
- A code editor such as Visual Studio Code

You also need access to the Nestify-Backend GitHub repository.

## 3. Clone the repository

```bash
git clone https://github.com/moseslenkai803-source/Nestify-Backend.git
cd Nestify-Backend
```

The primary development branch is `main`.

## 4. Create a Python virtual environment

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install the pinned dependencies:

```bash
pip install -r requirements.txt
```

Verify the dependency environment:

```bash
pip check
```

A successful check should report:

```text
No broken requirements found.
```

## 5. Configure environment variables

Create a local environment file from the provided template:

```bash
cp .env.example .env
```

Edit `.env` and configure the values for your local environment.

The example file documents the application's configuration, including:

| Variable | Purpose |
|---|---|
| `APP_NAME` | Application name |
| `APP_VERSION` | Application version |
| `ENVIRONMENT` | Runtime environment |
| `DEBUG` | Debug mode |
| `DATABASE_URL` | PostgreSQL connection |
| `JWT_SECRET_KEY` | JWT signing secret |
| `JWT_ALGORITHM` | JWT signing algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Access-token lifetime |
| `CORS_ALLOWED_ORIGINS` | Permitted frontend origins |
| `REDIS_URL` | Redis connection |
| `RATE_LIMIT_REDIS_TIMEOUT_SECONDS` | Redis operation timeout |
| `RATE_LIMIT_RECOVERY_GRACE_SECONDS` | Redis fallback recovery interval |

Additional SMTP and encrypted outbox settings are documented in the example file and the deployment documentation.

**Security requirements:**

- Never commit `.env`.
- Never put production credentials in local configuration.
- Generate a strong, unique local JWT secret.
- Do not reuse production encryption keys in development.
- Keep `.env.example` free of real secrets.

## 6. Prepare the database

Create a local PostgreSQL database and configure `DATABASE_URL` to point to it.

The example connection string uses the PostgreSQL `psycopg` driver:

```text
postgresql+psycopg://nestify_app:your_password_here@localhost:5432/nestify
```

Ensure PostGIS is enabled on the development database:

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
SELECT PostGIS_Full_Version();
```

Apply database migrations:

```bash
alembic upgrade head
```

Inspect the migration state:

```bash
alembic current
alembic heads
```

**Important:** Do not use a production database for local development or automated testing.

## 7. Redis configuration

Redis supports shared rate-limiting infrastructure.

The `.env.example` marks `REDIS_URL` as optional locally, but it is required in staging and production.

For a local Redis instance, the connection URL commonly looks like:

```text
redis://localhost:6379/0
```

Local fallback behavior does not provide shared rate-limit state across multiple application instances. Do not treat it as a production substitute for Redis.

## 8. Run the API

Start the FastAPI application locally:

```bash
uvicorn app.main:app --reload
```

The application should be available at:

```text
http://127.0.0.1:8000
```

Useful endpoints:

| Endpoint | Purpose |
|---|---|
| `/` | Application information |
| `/health` | Basic health check |
| `/ready` | Dependency readiness check |
| `/docs` | Interactive API documentation |

The readiness endpoint checks database connectivity. In staging and production, it also checks Redis availability.

## 9. Run the email outbox worker

The email outbox worker runs separately from the API.

Start it with:

```bash
python -m app.workers.email_outbox
```

Outside development, employee invitation emails are queued through an encrypted transactional outbox.

The API and worker must use compatible database, SMTP, and outbox-encryption configuration.

A successful invitation API response confirms that the invitation and email job were committed. It does not guarantee that the email has already been delivered.

See the Deployment & Operations page for the worker's delivery and retry behavior.

## 10. Run automated tests safely

Nestify provides an isolated test runner:

```bash
python scripts/run_isolated_tests.py tests
```

The runner:

1. Starts a disposable PostgreSQL/PostGIS container.
2. Creates a unique test database and run identity.
3. Verifies that the database belongs to the current test run.
4. Applies Alembic migrations.
5. Runs the requested pytest suite.
6. Removes the container after the test process exits.

To run a specific test group:

```bash
python scripts/run_isolated_tests.py tests/integration
```

```bash
python scripts/run_isolated_tests.py tests/units
```

To run a focused test:

```bash
python scripts/run_isolated_tests.py tests/units/test_contractor_service.py
```

Pure unit tests that do not require a database can run directly without Docker.

**Database safety rule:** Database-backed tests must use the isolated runner. Never point automated tests at the normal development or production database.

## 11. Database migration workflow

Nestify uses Alembic to manage schema changes.

A typical workflow is:

```text
Model or schema change
        ↓
Create migration
        ↓
Review migration
        ↓
Test migration
        ↓
Apply migration
        ↓
Verify database state
```

Do not manually modify production database schemas to bypass migration history.

## 12. Development standards

Before submitting changes:

- Understand the existing implementation before editing.
- Keep changes focused and reviewable.
- Add or update tests for changed behavior.
- Run the relevant test suites.
- Run `git diff --check`.
- Review the complete Git diff.
- Never commit secrets or local environment files.
- Update relevant documentation when implementation changes affect system behavior.

## 13. Further reading

Continue with the engineering handbook pages:

- System Architecture
- Database & Migrations
- Authentication & Authorization
- Property & Address Plate Lifecycle
- API Reference
- Testing & Quality Assurance
- Deployment & Operations
- Security & Maintenance
- Contribution Guide

---

**Repository:** [[Nestify-Backend](https://github.com/moseslenkai803-source/Nestify-Backend)](https://github.com/moseslenkai803-source/Nestify-Backend)

**Primary branch:** `main`

**Dependency manifest:** `requirements.txt`

**Environment template:** `.env.example`# 