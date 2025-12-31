# Skill: db-schema-normalization

**Purpose:** Analyze and normalize database schemas to Third Normal Form (3NF)
**Category:** Database
**Version:** 1.0.0
**Status:** Active
**Used By:** Database Sub-Agent
**Created:** 2025-12-31

---

## When to Use

- Designing new database tables
- Refactoring existing schemas
- Auditing schema quality
- Preventing data redundancy and anomalies
- Ensuring referential integrity

---

## How to Apply

1. Receive table definitions with columns and relationships
2. Analyze for normalization violations
3. Identify functional dependencies
4. Eliminate partial and transitive dependencies
5. Propose normalized schema (typically 3NF)
6. Document relationships and foreign keys

---

## Inputs

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| tables | array | Table definitions to normalize | [{ "name": "users", "columns": [...] }] |
| target_form | string | Target normal form | "3NF" (default), "2NF", "BCNF" |
| preserve_denormalization | boolean | Allow intentional denormalization for performance | false |

---

## Outputs

```json
{
  "success": true,
  "normalized_schema": {
    "tables": [
      {
        "name": "users",
        "columns": [
          { "name": "id", "type": "UUID", "constraints": ["PRIMARY KEY"] },
          { "name": "username", "type": "VARCHAR(50)", "constraints": ["UNIQUE", "NOT NULL"] },
          { "name": "email", "type": "VARCHAR(255)", "constraints": ["UNIQUE", "NOT NULL"] }
        ]
      },
      {
        "name": "user_addresses",
        "columns": [
          { "name": "id", "type": "UUID", "constraints": ["PRIMARY KEY"] },
          { "name": "user_id", "type": "UUID", "constraints": ["FOREIGN KEY REFERENCES users(id)"] },
          { "name": "address_line1", "type": "VARCHAR(255)" }
        ]
      }
    ],
    "relationships": [
      {
        "from_table": "user_addresses",
        "from_column": "user_id",
        "to_table": "users",
        "to_column": "id",
        "type": "many-to-one"
      }
    ]
  },
  "normal_form_achieved": "3NF",
  "changes_made": [
    "Separated address information into user_addresses table",
    "Created foreign key relationship user_addresses.user_id -> users.id"
  ],
  "recommendations": [
    "Add index on user_addresses.user_id for faster joins",
    "Consider partial index on users.deleted_at for active users"
  ]
}
```

---

## Normal Forms Explained

### First Normal Form (1NF)
**Requirements:**
- Atomic values (no multi-valued attributes)
- Each column contains only one value
- Each row is unique (has primary key)

**Violation Example:**
```sql
-- BAD: phone_numbers is multi-valued
CREATE TABLE users (
  id UUID PRIMARY KEY,
  name VARCHAR(100),
  phone_numbers TEXT  -- "555-1234, 555-5678" ❌
);
```

**Fixed:**
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,
  name VARCHAR(100)
);

CREATE TABLE user_phones (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  phone_number VARCHAR(20)
);
```

### Second Normal Form (2NF)
**Requirements:**
- Must be in 1NF
- No partial dependencies (all non-key columns depend on the whole primary key)

**Violation Example:**
```sql
-- BAD: course_name depends only on course_id (partial dependency)
CREATE TABLE enrollments (
  student_id UUID,
  course_id UUID,
  course_name VARCHAR(100),  -- Depends only on course_id ❌
  grade VARCHAR(2),
  PRIMARY KEY (student_id, course_id)
);
```

**Fixed:**
```sql
CREATE TABLE courses (
  course_id UUID PRIMARY KEY,
  course_name VARCHAR(100)
);

CREATE TABLE enrollments (
  student_id UUID,
  course_id UUID REFERENCES courses(course_id),
  grade VARCHAR(2),
  PRIMARY KEY (student_id, course_id)
);
```

### Third Normal Form (3NF)
**Requirements:**
- Must be in 2NF
- No transitive dependencies (non-key columns don't depend on other non-key columns)

**Violation Example:**
```sql
-- BAD: city and state depend on zip_code (transitive dependency)
CREATE TABLE users (
  id UUID PRIMARY KEY,
  name VARCHAR(100),
  zip_code VARCHAR(10),
  city VARCHAR(100),     -- Depends on zip_code ❌
  state VARCHAR(50)      -- Depends on zip_code ❌
);
```

**Fixed:**
```sql
CREATE TABLE zip_codes (
  zip_code VARCHAR(10) PRIMARY KEY,
  city VARCHAR(100),
  state VARCHAR(50)
);

CREATE TABLE users (
  id UUID PRIMARY KEY,
  name VARCHAR(100),
  zip_code VARCHAR(10) REFERENCES zip_codes(zip_code)
);
```

---

## Examples

### Example 1: Normalize User Table

**Input:**
```json
{
  "tables": [
    {
      "name": "users",
      "columns": [
        { "name": "id", "type": "UUID" },
        { "name": "username", "type": "VARCHAR(50)" },
        { "name": "email", "type": "VARCHAR(255)" },
        { "name": "address_line1", "type": "VARCHAR(255)" },
        { "name": "address_line2", "type": "VARCHAR(255)" },
        { "name": "city", "type": "VARCHAR(100)" },
        { "name": "state", "type": "VARCHAR(50)" },
        { "name": "zip_code", "type": "VARCHAR(10)" },
        { "name": "phone_numbers", "type": "TEXT" }
      ]
    }
  ],
  "target_form": "3NF"
}
```

**Analysis:**
- **1NF Violation:** `phone_numbers` contains multiple values
- **3NF Violation:** `city`, `state` depend on `zip_code` (transitive dependency)
- **Best Practice:** Separate address into own table (one-to-many relationship)

**Output:**
```json
{
  "success": true,
  "normalized_schema": {
    "tables": [
      {
        "name": "users",
        "columns": [
          { "name": "id", "type": "UUID", "constraints": ["PRIMARY KEY"] },
          { "name": "username", "type": "VARCHAR(50)", "constraints": ["UNIQUE", "NOT NULL"] },
          { "name": "email", "type": "VARCHAR(255)", "constraints": ["UNIQUE", "NOT NULL"] }
        ]
      },
      {
        "name": "user_addresses",
        "columns": [
          { "name": "id", "type": "UUID", "constraints": ["PRIMARY KEY"] },
          { "name": "user_id", "type": "UUID", "constraints": ["FOREIGN KEY REFERENCES users(id)"] },
          { "name": "address_line1", "type": "VARCHAR(255)" },
          { "name": "address_line2", "type": "VARCHAR(255)" },
          { "name": "zip_code_id", "type": "VARCHAR(10)", "constraints": ["FOREIGN KEY REFERENCES zip_codes(code)"] },
          { "name": "is_primary", "type": "BOOLEAN", "constraints": ["DEFAULT false"] }
        ]
      },
      {
        "name": "user_phones",
        "columns": [
          { "name": "id", "type": "UUID", "constraints": ["PRIMARY KEY"] },
          { "name": "user_id", "type": "UUID", "constraints": ["FOREIGN KEY REFERENCES users(id)"] },
          { "name": "phone_number", "type": "VARCHAR(20)", "constraints": ["NOT NULL"] },
          { "name": "phone_type", "type": "VARCHAR(20)" }
        ]
      },
      {
        "name": "zip_codes",
        "columns": [
          { "name": "code", "type": "VARCHAR(10)", "constraints": ["PRIMARY KEY"] },
          { "name": "city", "type": "VARCHAR(100)", "constraints": ["NOT NULL"] },
          { "name": "state", "type": "VARCHAR(50)", "constraints": ["NOT NULL"] }
        ]
      }
    ]
  },
  "normal_form_achieved": "3NF",
  "changes_made": [
    "Separated phone_numbers into user_phones table (1NF)",
    "Separated address into user_addresses table (data organization)",
    "Created zip_codes lookup table (3NF - removed transitive dependency)"
  ]
}
```

### Example 2: Already Normalized

**Input:**
```json
{
  "tables": [
    {
      "name": "users",
      "columns": [
        { "name": "id", "type": "UUID" },
        { "name": "username", "type": "VARCHAR(50)" },
        { "name": "email", "type": "VARCHAR(255)" },
        { "name": "created_at", "type": "TIMESTAMP" }
      ]
    }
  ],
  "target_form": "3NF"
}
```

**Output:**
```json
{
  "success": true,
  "normalized_schema": {
    "tables": [
      {
        "name": "users",
        "columns": [
          { "name": "id", "type": "UUID", "constraints": ["PRIMARY KEY"] },
          { "name": "username", "type": "VARCHAR(50)", "constraints": ["UNIQUE", "NOT NULL"] },
          { "name": "email", "type": "VARCHAR(255)", "constraints": ["UNIQUE", "NOT NULL"] },
          { "name": "created_at", "type": "TIMESTAMP", "constraints": ["NOT NULL", "DEFAULT NOW()"] }
        ]
      }
    ]
  },
  "normal_form_achieved": "3NF",
  "changes_made": [
    "Added constraints (PRIMARY KEY, UNIQUE, NOT NULL, DEFAULT)"
  ],
  "recommendations": [
    "Schema is already in 3NF",
    "Consider adding indexes on email for faster lookups",
    "Consider adding deleted_at for soft deletes"
  ]
}
```

---

## When to Denormalize

While normalization is generally good, **intentional denormalization** may be appropriate for:

### Performance Optimization
- Frequently joined tables causing slow queries
- Read-heavy operations (10,000:1 read/write ratio)
- Reporting and analytics tables

### Example: Denormalized for Performance
```sql
-- Denormalized: Includes order_total to avoid JOIN
CREATE TABLE orders (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  order_total DECIMAL(10, 2),  -- Denormalized sum of order_items
  created_at TIMESTAMP
);

-- Maintains data integrity with trigger:
CREATE TRIGGER update_order_total
  AFTER INSERT OR UPDATE OR DELETE ON order_items
  FOR EACH ROW
  EXECUTE FUNCTION recalculate_order_total();
```

**Trade-off:** Faster reads, more complex writes, risk of inconsistency

---

## Best Practices

### DO:
✓ Normalize to 3NF by default
✓ Use foreign keys for referential integrity
✓ Add proper constraints (NOT NULL, UNIQUE, CHECK)
✓ Document intentional denormalization
✓ Use junction tables for many-to-many relationships

### DON'T:
✗ Store derived/calculated values (normalize them out)
✗ Use multi-valued columns (violates 1NF)
✗ Create circular dependencies
✗ Denormalize without measuring performance impact
✗ Skip normalization "to save time" (creates technical debt)

---

## Testing

### Validation Tests
- [ ] Schema achieves target normal form
- [ ] No redundant data (each fact stored once)
- [ ] All relationships properly defined
- [ ] Foreign keys enforce referential integrity
- [ ] No null-able columns in primary keys

---

## Implementation Notes

**Tools for Normalization:**
- ERD diagrams help visualize dependencies
- Database design tools can auto-detect violations
- Code reviews should check for normalization

**Migration Strategy:**
```
1. Design normalized schema
2. Create new tables
3. Migrate data from denormalized to normalized
4. Update application queries
5. Drop old denormalized tables
6. Monitor performance
```

---

## Changelog

### Version 1.0.0 (2025-12-31)
- Initial skill definition
- 1NF, 2NF, 3NF explanations
- Normalization examples
- Denormalization guidelines

---

**End of Skill Definition**
