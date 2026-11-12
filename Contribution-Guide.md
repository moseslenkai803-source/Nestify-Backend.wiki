# Contribution Guide

## 1. Purpose

This guide defines the contribution standards for Nestify Backend.

It is intended for developers working on:

- Backend features.
- API endpoints.
- Database models and migrations.
- Authentication and authorization.
- Address-plate lifecycle operations.
- Property and location management.
- Testing and infrastructure.
- Bug fixes and technical documentation.

All contributions should preserve the reliability, security, and maintainability of the platform.

## 2. Repository

The official repository is:

https://github.com/moseslenkai803-source/Nestify-Backend

The primary integration branch is:

```text
main
```

The `main` branch should contain reviewed and verified changes.

Do not develop experimental features directly on `main`.

## 3. Development environment

Follow the instructions in [[Getting Started](https://github.com/moseslenkai803-source/Nestify-Backend/wiki/Getting-Started)](Getting-Started) before making changes.

The development environment uses:

- Python 3.12.
- FastAPI.
- SQLAlchemy.
- Alembic.
- PostgreSQL with PostGIS.
- Redis.
- pytest.

Use the isolated test runner for the full backend test suite:

```bash
python scripts/run_isolated_tests.py tests
```

Do not run destructive tests against production or ordinary development databases.

## 4. Branching strategy

Create a dedicated branch for each feature, fix, or maintenance task.

Examples:

```text
feature/property-search
feature/plate-lifecycle-improvements
fix/authorization-check
fix/migration-rollback
docs/api-reference
chore/dependency-updates
```

Recommended workflow:

1. Start from an updated `main`.
2. Create a descriptive branch.
3. Implement one coherent change.
4. Add or update tests.
5. Review the complete diff.
6. Run relevant checks.
7. Open a pull request.
8. Address review feedback.
9. Merge only after approval and successful verification.

## 5. Code quality standards

Contributions should follow these principles:

- Keep functions and modules focused.
- Separate API, service, repository, and domain responsibilities.
- Use explicit types and Pydantic validation.
- Follow existing SQLAlchemy 2.0 patterns.
- Use dependency injection consistently.
- Preserve transaction boundaries.
- Avoid duplicating business logic.
- Handle expected errors explicitly.
- Keep authorization checks close to the operations they protect.
- Avoid introducing unnecessary dependencies.

Prefer consistency with established project conventions over introducing a new pattern without a clear technical reason.

## 6. Database changes

Database changes must use Alembic migrations.

Do not modify the database schema manually as a substitute for a migration.

Every migration should:

1. Have a clear purpose.
2. Define the correct parent revision.
3. Handle upgrade behavior.
4. Provide a safe downgrade strategy where possible.
5. Account for existing data.
6. Be tested against an isolated database.
7. Avoid destructive operations without an explicit migration plan.

Spatial changes must preserve the intended PostGIS geometry types and SRID requirements.

Refer to [[Database & Migrations](https://github.com/moseslenkai803-source/Nestify-Backend/wiki/Database-&-Migrations)](Database-&-Migrations).

## 7. Authentication and authorization changes

Authentication and authorization changes require particular scrutiny.

Contributors must:

- Enforce authorization on protected endpoints.
- Preserve employee clearance requirements.
- Preserve property-specific access checks.
- Test unauthorized requests.
- Avoid exposing sensitive user information.
- Avoid trusting frontend-only permission checks.
- Preserve explicit administrative exceptions.

Do not introduce a new authorization framework or change existing permission semantics without reviewing the architectural implications.

Refer to [[Authentication & Authorization](https://github.com/moseslenkai803-source/Nestify-Backend/wiki/Authentication-&-Authorization)](Authentication-&-Authorization).

## 8. Testing requirements

Every behavioral change should include appropriate tests.

Depending on the change, this may include:

- Unit tests.
- API tests.
- Database integration tests.
- Migration tests.
- Redis integration tests.
- Authorization regression tests.
- Transaction rollback tests.

Before submitting a contribution, run the relevant tests.

For broader changes, run:

```bash
python scripts/run_isolated_tests.py tests
```

Also run:

```bash
pip check
```

And:

```bash
git diff --check
```

Do not remove or weaken an existing test simply to make a new implementation pass.

If a test is skipped, document why and determine whether it requires a separate integration environment.

Refer to [[Testing & Quality Assurance](https://github.com/moseslenkai803-source/Nestify-Backend/wiki/Testing-&-Quality-Assurance)](Testing-&-Quality-Assurance).

## 9. Security requirements

Contributors must never commit:

- API secrets.
- Database credentials.
- JWT signing keys.
- SMTP passwords.
- Encryption keys.
- Real user credentials.
- Private production data.

New dependencies must be justified and reviewed for maintenance and security implications.

Changes affecting sensitive workflows must include appropriate authorization and regression tests.

Refer to [[Security & Maintenance](https://github.com/moseslenkai803-source/Nestify-Backend/wiki/Security-&-Maintenance)](Security-&-Maintenance).

## 10. API development

New API functionality should:

- Follow the existing `/api/v1` structure.
- Use Pydantic request and response schemas.
- Apply authentication and authorization where required.
- Delegate business logic to appropriate services.
- Return consistent HTTP status codes.
- Handle validation and domain errors appropriately.
- Be represented accurately in OpenAPI documentation.
- Include tests for success and failure scenarios.

Avoid putting complex business logic directly into route handlers.

Refer to [[API Reference](https://github.com/moseslenkai803-source/Nestify-Backend/wiki/API-Reference)](API-Reference).

## 11. Documentation

Update documentation when a contribution changes:

- API behavior.
- Database structure.
- Environment variables.
- Authentication or authorization.
- Deployment configuration.
- Operational procedures.
- Testing requirements.

Documentation should describe implemented behavior, not planned functionality as though it already exists.

## 12. Pull request expectations

A pull request should include:

- A descriptive title.
- The problem being addressed.
- A summary of the implementation.
- Relevant tests performed.
- Database migration information, if applicable.
- Security or authorization implications.
- Known limitations or follow-up work.

Keep pull requests focused and reviewable.

Do not combine unrelated features and maintenance changes unless there is a clear reason.

## 13. Definition of done

A contribution is ready for review when:

- [ ] The implementation addresses the stated requirement.
- [ ] Existing architecture and conventions are respected.
- [ ] Appropriate tests have been added or updated.
- [ ] Relevant tests pass.
- [ ] `pip check` passes when dependencies change.
- [ ] `git diff --check` passes.
- [ ] No unintended files or secrets are included.
- [ ] Database migrations have been reviewed and tested where applicable.
- [ ] Documentation has been updated where necessary.
- [ ] Known limitations are disclosed.

A contribution is not considered integrated until it has passed the repository's review and merge process.

## 14. Engineering principle

Nestify Backend is infrastructure for property identity, addressing, and urban living.

Contributions should prioritize:

1. Data integrity.
2. Security and authorization.
3. Traceability and evidence.
4. Transactional correctness.
5. Reliability.
6. Maintainability.
7. Clear API contracts.

The goal is not merely to make features work. The goal is to build a backend that can reliably support real properties, real users, physical address plates, and operational workflows.

---

*Thank you for contributing to Nestify Backend. Every contribution should strengthen the platform's reliability and long-term technical foundation.*