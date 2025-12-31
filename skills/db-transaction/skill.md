# Skill: db-transaction

**Purpose:** Define transaction boundaries for atomic database operations
**Category:** Database
**Version:** 1.0.0
**Status:** Active
**Used By:** Database Sub-Agent, API Sub-Agent
**Created:** 2025-12-31

---

## When to Use

- Multi-step database operations that must be atomic
- Creating user with related data (user + profile + permissions)
- Financial transactions (debit + credit must both succeed)
- Any operation where partial completion would cause inconsistency
- Operations that check-then-act (e.g., check balance, then withdraw)

---

## How to Apply

1. Identify all database operations in the workflow
2. Determine which operations must succeed or fail together
3. Define transaction boundary (BEGIN ... COMMIT/ROLLBACK)
4. Specify isolation level based on consistency requirements
5. Define rollback scenarios and error handling
6. Set transaction timeout

---

## Inputs

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| operations | array | List of database operations to execute | [{ "type": "INSERT", "table": "users", ... }] |
| isolation_level | string | Transaction isolation level | "READ COMMITTED" |
| timeout_seconds | number | Maximum transaction duration | 5 |

---

## Outputs

### Success
```json
{
  "success": true,
  "transaction": {
    "operations": [
      "BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED",
      "INSERT INTO users (...)",
      "INSERT INTO user_profiles (...)",
      "COMMIT"
    ],
    "isolation_level": "READ COMMITTED",
    "timeout": 5,
    "rollback_scenarios": [
      "Duplicate user email → ROLLBACK",
      "Foreign key violation → ROLLBACK",
      "Timeout exceeded → ROLLBACK"
    ]
  }
}
```

### Error
```json
{
  "success": false,
  "error": {
    "code": "INVALID_TRANSACTION",
    "message": "Transaction operations are invalid"
  }
}
```

---

## Isolation Levels

| Level | Description | Pros | Cons | Use When |
|-------|-------------|------|------|----------|
| **READ UNCOMMITTED** | Can read uncommitted changes from other transactions | Highest performance | Dirty reads possible | Rarely used, analytics only |
| **READ COMMITTED** | Only see committed data | Good balance | Non-repeatable reads | Most common, default for many DBs |
| **REPEATABLE READ** | Same read twice returns same data | Consistent reads | Phantom reads possible | Financial transactions |
| **SERIALIZABLE** | Full isolation, transactions run serially | No anomalies | Lowest performance | Critical financial operations |

**Recommendation:** Use READ COMMITTED for most operations, REPEATABLE READ for financial transactions.

---

## Transaction Patterns

### Pattern 1: Check-Then-Act
```sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- Check
SELECT balance FROM accounts WHERE id = $1 FOR UPDATE;

-- Validate
IF balance >= withdrawal_amount THEN
  -- Act
  UPDATE accounts SET balance = balance - $2 WHERE id = $1;
  COMMIT;
ELSE
  ROLLBACK;
END IF;
```

### Pattern 2: Create with Related Data
```sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- Create main record
INSERT INTO users (id, username, email) VALUES ($1, $2, $3);

-- Create related records
INSERT INTO user_profiles (user_id, ...) VALUES ($1, ...);
INSERT INTO user_permissions (user_id, ...) VALUES ($1, ...);

COMMIT;
```

### Pattern 3: Atomic Update
```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- Update multiple related records atomically
UPDATE orders SET status = 'shipped' WHERE id = $1;
UPDATE inventory SET quantity = quantity - $2 WHERE product_id = $3;
INSERT INTO shipments (order_id, ...) VALUES ($1, ...);

COMMIT;
```

---

## Examples

### Example 1: User Registration Transaction

**Input:**
```json
{
  "operations": [
    {
      "type": "SELECT",
      "description": "Check email uniqueness",
      "query": "SELECT id FROM users WHERE email = $1"
    },
    {
      "type": "INSERT",
      "description": "Create user",
      "query": "INSERT INTO users (id, username, email, password_hash) VALUES ($1, $2, $3, $4)"
    },
    {
      "type": "INSERT",
      "description": "Create user profile",
      "query": "INSERT INTO user_profiles (user_id, created_at) VALUES ($1, NOW())"
    }
  ],
  "isolation_level": "READ COMMITTED",
  "timeout_seconds": 5
}
```

**Output:**
```json
{
  "success": true,
  "transaction": {
    "script": "BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;\n\nSET statement_timeout = '5s';\n\n-- Check email uniqueness\nSELECT id FROM users WHERE email = $1 AND deleted_at IS NULL;\n\n-- If email exists, ROLLBACK\n-- Otherwise, proceed:\n\n-- Create user\nINSERT INTO users (id, username, email, password_hash, created_at)\nVALUES ($1, $2, $3, $4, NOW())\nRETURNING id;\n\n-- Create user profile\nINSERT INTO user_profiles (user_id, created_at)\nVALUES ($1, NOW());\n\nCOMMIT;",
    "rollback_scenarios": [
      "Email already exists → ROLLBACK",
      "Username constraint violation → ROLLBACK",
      "Foreign key violation → ROLLBACK",
      "Timeout exceeded → ROLLBACK and retry"
    ],
    "retry_policy": {
      "max_retries": 3,
      "backoff": "exponential (1s, 2s, 4s)",
      "retry_on": ["timeout", "deadlock"]
    }
  }
}
```

### Example 2: Financial Transfer Transaction

**Input:**
```json
{
  "operations": [
    {
      "type": "SELECT FOR UPDATE",
      "description": "Lock source account",
      "query": "SELECT balance FROM accounts WHERE id = $1 FOR UPDATE"
    },
    {
      "type": "SELECT FOR UPDATE",
      "description": "Lock destination account",
      "query": "SELECT balance FROM accounts WHERE id = $2 FOR UPDATE"
    },
    {
      "type": "UPDATE",
      "description": "Debit source",
      "query": "UPDATE accounts SET balance = balance - $3 WHERE id = $1"
    },
    {
      "type": "UPDATE",
      "description": "Credit destination",
      "query": "UPDATE accounts SET balance = balance + $3 WHERE id = $2"
    }
  ],
  "isolation_level": "REPEATABLE READ",
  "timeout_seconds": 10
}
```

**Output:**
```json
{
  "success": true,
  "transaction": {
    "script": "BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;\n\nSET statement_timeout = '10s';\n\n-- Lock accounts to prevent concurrent modifications\nSELECT balance FROM accounts WHERE id = $1 FOR UPDATE;\nSELECT balance FROM accounts WHERE id = $2 FOR UPDATE;\n\n-- Validate source has sufficient balance\nIF source_balance >= transfer_amount THEN\n  -- Perform transfer\n  UPDATE accounts SET balance = balance - $3, updated_at = NOW() WHERE id = $1;\n  UPDATE accounts SET balance = balance + $3, updated_at = NOW() WHERE id = $2;\n  \n  -- Log transaction\n  INSERT INTO transactions (from_account, to_account, amount, timestamp) VALUES ($1, $2, $3, NOW());\n  \n  COMMIT;\nELSE\n  ROLLBACK;\n  RAISE EXCEPTION 'Insufficient balance';\nEND IF;",
    "isolation_level": "REPEATABLE READ",
    "locking": "FOR UPDATE on both accounts",
    "rollback_scenarios": [
      "Insufficient balance → ROLLBACK",
      "Account locked by another transaction → Wait then retry",
      "Timeout exceeded → ROLLBACK",
      "Deadlock detected → ROLLBACK and retry"
    ]
  }
}
```

### Example 3: Agent Integration

**Agent:** Database Sub-Agent
**Context:** Creating user with related data

**Usage:**
1. Receive request to create user with profile
2. Identify operations:
   - Check email uniqueness
   - Insert into users table
   - Insert into user_profiles table
3. Apply `db-transaction` skill
4. Generate transaction script with:
   - BEGIN TRANSACTION
   - Uniqueness check
   - User insert
   - Profile insert
   - COMMIT on success, ROLLBACK on any failure
5. Include transaction script in service implementation spec

---

## Configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| default_isolation | READ COMMITTED | Default isolation level |
| default_timeout | 5 seconds | Default transaction timeout |
| retry_on_deadlock | true | Auto-retry on deadlock |
| max_retries | 3 | Maximum retry attempts |

---

## Rollback Scenarios

### Always Rollback On:
- Constraint violations (UNIQUE, FOREIGN KEY, CHECK)
- Application-level validation failures
- Timeout exceeded
- Deadlock detected (then retry)
- Connection lost
- Explicit business rule violations

### Transaction Timeout:
```sql
SET statement_timeout = '5s'; -- Per statement
-- or
SET transaction_timeout = '10s'; -- Entire transaction
```

If timeout exceeded:
1. Database automatically rolls back
2. Application receives timeout error
3. Application retries (if configured)

---

## Best Practices

### DO:
✓ Keep transactions short (minimize duration)
✓ Lock rows in consistent order (prevent deadlocks)
✓ Use appropriate isolation level
✓ Set reasonable timeouts
✓ Handle rollback scenarios explicitly
✓ Retry on transient failures (deadlock, timeout)
✓ Use FOR UPDATE when locking rows

### DON'T:
✗ Perform network calls inside transactions
✗ Run long-running operations in transactions
✗ Leave transactions open while waiting for user input
✗ Use SERIALIZABLE unless absolutely necessary
✗ Nest transactions (use savepoints instead)
✗ Ignore deadlock possibilities

---

## Testing

### Unit Tests Required
- [ ] Transaction script syntax is valid SQL
- [ ] All operations included in correct order
- [ ] Rollback scenarios documented
- [ ] Isolation level set correctly
- [ ] Timeout configured

### Integration Tests
- [ ] Successful transaction commits all changes
- [ ] Failed transaction rolls back all changes
- [ ] Concurrent transactions handled correctly
- [ ] Timeout triggers rollback
- [ ] Deadlock detection and retry works

### Test Scenarios

**Test 1: Successful Transaction**
```
Given: Valid operations
When: Execute transaction
Then: All operations commit successfully
```

**Test 2: Rollback on Error**
```
Given: Operations where second one fails
When: Execute transaction
Then:
  - First operation is rolled back
  - No data is committed
  - Database state unchanged
```

**Test 3: Timeout**
```
Given: Transaction with long operation
When: Timeout exceeded
Then: Transaction automatically rolled back
```

---

## Implementation Notes

**Database Support:**
- PostgreSQL: Full support, excellent transaction handling
- MySQL/MariaDB: Good support (InnoDB engine required)
- SQLite: Limited (no true concurrent transactions)
- MongoDB: Multi-document transactions (v4.0+)

**Performance Considerations:**
- Transactions add overhead (~2-5ms)
- Longer transactions = higher lock contention
- Higher isolation = lower concurrency
- Use connection pooling for better performance

**Retry Logic:**
```
max_retries = 3
for attempt in 1 to max_retries:
  try:
    BEGIN TRANSACTION
    [operations]
    COMMIT
    break  // Success
  except DeadlockError:
    wait exponential_backoff(attempt)
    continue  // Retry
  except TimeoutError:
    if attempt < max_retries:
      continue  // Retry
    else:
      raise  // Give up
  except ConstraintError:
    ROLLBACK
    raise  // Don't retry constraint violations
```

---

## Changelog

### Version 1.0.0 (2025-12-31)
- Initial skill definition
- Isolation level guidelines
- Transaction patterns
- Rollback scenarios
- Retry logic

---

**End of Skill Definition**
