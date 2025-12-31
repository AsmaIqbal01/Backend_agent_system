# Prompt: Generate Migration

**Purpose:** Generate database migration steps from schema changes
**Context:** Use when database schema needs to be updated
**Version:** 1.0.0

---

## Input Requirements

- **Schema Changes:** What's changing (new tables, modified columns, etc.)
- **Current Schema:** Existing database structure
- **Target Schema:** Desired database structure

---

## Instructions

1. Compare current vs target schema
2. Identify differences (additions, modifications, deletions)
3. Generate migration steps (up and down)
4. Define proper order (respect foreign keys)
5. Include indexes, constraints, and relationships

---

## Output Format

```markdown
# Migration: [NUMBER]_[description]

**Version:** X.Y.Z
**Type:** schema_change | data_migration | index_addition
**Status:** pending | applied | rolled_back

## Up Migration

### Step 1: [Description]
```sql
CREATE TABLE ...
```

### Step 2: [Description]
```sql
ALTER TABLE ...
```

## Down Migration

### Step 1: [Description]
```sql
DROP TABLE ...
```

## Safety Checks
- [ ] Backup database before applying
- [ ] Test on development environment
- [ ] Review foreign key dependencies
```

---

**End of Prompt**
