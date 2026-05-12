# Database Contract

_Canonical schema. Maintained by the `backend` worker — updated in the same change as migrations or model edits._

---

## Conventions

- **Engine:** <e.g. Postgres 16>
- **Naming:** <snake_case tables, plural; snake_case columns>
- **Primary keys:** <uuid v7 / bigserial / etc.>
- **Timestamps:** <`created_at`, `updated_at` on all rows>
- **Soft delete:** <yes/no + column>

## Tables

_None defined yet._

<!--
Per table:

### `<table_name>`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | uuid | pk | … |
| … | … | … | … |

**Indexes:** …
**Foreign keys:** …
**Relations:** belongs_to / has_many …

-->

## Migrations

- Migration tool: <e.g. Drizzle, Prisma, Alembic, Flyway>
- Migration location: <e.g. `db/migrations/`>
