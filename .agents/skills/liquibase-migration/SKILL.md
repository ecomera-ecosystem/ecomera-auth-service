---
name: liquibase-migration
description: Create or review a PostgreSQL schema change managed by this service's Liquibase changelogs.
---

# Liquibase migration workflow

1. Read `src/main/resources/db/changelog/db.changelog-master.xml` and nearby changelogs to learn include order, naming, author, XML style, constraints, and rollback conventions.
2. Add a new uniquely identified changeset for schema evolution. Never edit or repurpose a changeset that may already have been applied.
3. Model primary keys, nullability, uniqueness, foreign keys, and indexes to match the entity and repository behavior. Consider existing data before adding non-null constraints or changing column types.
4. Add an explicit rollback when the operation can be safely reversed using the repository's established style. Call out irreversible or data-losing changes.
5. Update entity/repository code and tests only when required by the requested schema behavior. Test migration startup against the configured PostgreSQL Testcontainer where available.
6. Run relevant tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`). Review changeset ordering and ensure no existing changeset was modified.
