<h1><span>Testing &amp; Quality Assurance</span></h1><h2><span>1. Overview</span></h2><p><span>Nestify Backend uses automated testing to validate application behavior, database operations, authorization rules, domain workflows, and integration points.</span></p><p><span>The testing strategy prioritizes:</span></p><ul><li><p><span>Isolated database environments.</span></p></li><li><p><span>Protection of development and production databases.</span></p></li><li><p><span>Repeatable test execution.</span></p></li><li><p><span>Explicit migration testing.</span></p></li><li><p><span>Regression coverage for critical workflows.</span></p></li><li><p><span>Verification of transaction and rollback behavior.</span></p></li></ul><p><span>The backend uses </span><code><span>pytest</span></code><span> as its primary test framework.</span></p><h2><span>2. Testing stack</span></h2>
Technology | Purpose
-- | --
pytest | Automated test framework
PostgreSQL | Relational database testing
PostGIS | Spatial database testing
Docker | Disposable test database containers
SQLAlchemy | ORM and transaction testing
Alembic | Database migration testing
Redis | Rate-limiting integration testing

