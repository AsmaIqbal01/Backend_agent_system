# Service: User Management Service

**Version:** 1.0.0
**Status:** Active
**Owner:** Backend Orchestrator Agent
**Created:** 2025-12-31
**Last Updated:** 2025-12-31
**Spec ID:** SPEC:SVC-001

---

## Metadata

| Property | Value |
|----------|-------|
| **Type** | Service |
| **Priority** | Critical |
| **Complexity** | High |
| **Dependencies** | PostgreSQL, Redis, bcrypt library |
| **Related Specs** | SPEC:FEAT-001, SPEC:EP-001 through SPEC:EP-005 |

---

## 1. Goal / Purpose

### 1.1 Overview
Core business logic service for all user-related operations including creation, retrieval, updates, and deletion. Handles data validation, password hashing, caching, and database transactions.

### 1.2 Business Value
- Centralizes user management logic for reuse across endpoints
- Ensures consistent data validation and security
- Provides optimized database access with caching
- Maintains data integrity through transaction management

### 1.3 Success Criteria
- [ ] All user CRUD operations supported
- [ ] Password security properly implemented
- [ ] Cache hit rate > 80% for reads
- [ ] All operations < 100ms (excluding password hashing)
- [ ] Zero data inconsistencies

---

## 2. Service Operations

### 2.1 Available Operations

| Operation | Method | Description | Returns |
|-----------|--------|-------------|---------|
| `createUser` | Sync | Create new user | User object |
| `getUserById` | Async | Get user by ID | User object or null |
| `getUserByEmail` | Async | Get user by email | User object or null |
| `updateUser` | Async | Update user fields | Updated user object |
| `deleteUser` | Async | Soft delete user | Boolean success |
| `validateCredentials` | Async | Check email/password | User object or null |
| `isEmailTaken` | Async | Check email uniqueness | Boolean |
| `isUsernameTaken` | Async | Check username uniqueness | Boolean |

---

## 3. Inputs and Outputs

### 3.1 Operation: createUser

#### Input
```typescript
{
  username: string,      // 3-50 chars, alphanumeric + underscore
  email: string,         // Valid email format
  password: string,      // Min 8 chars, 1 upper, 1 number
  role?: string          // Optional, defaults to 'user'
}
```

#### Output (Success)
```typescript
{
  user_id: UUID,
  username: string,
  email: string,
  role: string,
  created_at: Date,
  updated_at: Date | null
}
```

#### Output (Error)
```typescript
{
  error: {
    code: 'USER_EXISTS' | 'VALIDATION_ERROR' | 'DATABASE_ERROR',
    message: string,
    details: object
  }
}
```

### 3.2 Operation: getUserById

#### Input
```typescript
{
  user_id: UUID          // User identifier
}
```

#### Output (Success)
```typescript
{
  user_id: UUID,
  username: string,
  email: string,
  role: string,
  created_at: Date,
  updated_at: Date | null
} | null
```

### 3.3 Operation: updateUser

#### Input
```typescript
{
  user_id: UUID,
  updates: {
    username?: string,
    email?: string,
    role?: string
  }
}
```

#### Output (Success)
```typescript
{
  user_id: UUID,
  username: string,
  email: string,
  role: string,
  created_at: Date,
  updated_at: Date
}
```

### 3.4 Operation: validateCredentials

#### Input
```typescript
{
  email: string,
  password: string
}
```

#### Output
```typescript
{
  user_id: UUID,
  username: string,
  email: string,
  role: string
} | null  // null if credentials invalid
```

---

## 4. Database Interactions

### 4.1 Schema

**Table: users**
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL DEFAULT 'user',
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP,
    deleted_at TIMESTAMP
);

-- Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_created_at ON users(created_at);
CREATE INDEX idx_users_deleted_at ON users(deleted_at) WHERE deleted_at IS NOT NULL;
```

### 4.2 Queries

#### Query 1: Insert User
```sql
INSERT INTO users (id, username, email, password_hash, role, created_at)
VALUES ($1, $2, $3, $4, $5, NOW())
RETURNING id, username, email, role, created_at;
```
- **Performance:** ~2-3ms
- **Transaction:** Required (with uniqueness checks)

#### Query 2: Get User by ID
```sql
SELECT id, username, email, role, created_at, updated_at
FROM users
WHERE id = $1 AND deleted_at IS NULL;
```
- **Performance:** ~1ms (primary key lookup)
- **Cache:** 5 minute TTL

#### Query 3: Get User by Email
```sql
SELECT id, username, email, password_hash, role, created_at, updated_at
FROM users
WHERE email = $1 AND deleted_at IS NULL;
```
- **Performance:** ~1ms (indexed)
- **Cache:** 5 minute TTL (without password_hash)

#### Query 4: Check Email Uniqueness
```sql
SELECT EXISTS(
  SELECT 1 FROM users
  WHERE email = $1 AND deleted_at IS NULL
);
```
- **Performance:** ~1ms

#### Query 5: Update User
```sql
UPDATE users
SET username = COALESCE($2, username),
    email = COALESCE($3, email),
    role = COALESCE($4, role),
    updated_at = NOW()
WHERE id = $1 AND deleted_at IS NULL
RETURNING id, username, email, role, created_at, updated_at;
```
- **Performance:** ~2ms
- **Cache Invalidation:** Immediate

#### Query 6: Soft Delete User
```sql
UPDATE users
SET deleted_at = NOW()
WHERE id = $1 AND deleted_at IS NULL;
```
- **Performance:** ~2ms
- **Cache Invalidation:** Immediate

### 4.3 Transaction Management

#### Create User Transaction
```sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- Check email uniqueness
SELECT EXISTS(SELECT 1 FROM users WHERE email = $1 AND deleted_at IS NULL);

-- Check username uniqueness
SELECT EXISTS(SELECT 1 FROM users WHERE LOWER(username) = LOWER($2) AND deleted_at IS NULL);

-- If both unique, insert
INSERT INTO users (id, username, email, password_hash, role, created_at)
VALUES ($3, $4, $5, $6, $7, NOW())
RETURNING id, username, email, role, created_at;

COMMIT;
```

**Rollback Scenarios:**
- Email already exists → ROLLBACK
- Username already exists → ROLLBACK
- Database constraint violation → ROLLBACK
- Connection timeout → ROLLBACK and retry

---

## 5. Caching Strategy

### 5.1 Cache Configuration

**Technology:** Redis
**Default TTL:** 5 minutes (300 seconds)
**Max Memory:** 2GB
**Eviction Policy:** LRU (Least Recently Used)

### 5.2 Cache Keys

**Format:** `user:{field}:{value}`

**Examples:**
- `user:id:550e8400-e29b-41d4-a716-446655440000`
- `user:email:john@example.com`
- `user:username:john_doe`

### 5.3 Cache Operations

#### Read Pattern
```
1. Check cache for key
2. If HIT → return cached data
3. If MISS → query database
4. Store result in cache with TTL
5. Return data
```

#### Write Pattern
```
1. Update database
2. If success → invalidate related cache keys
3. Return updated data
```

#### Invalidation Strategy
On user update/delete, invalidate:
- `user:id:{user_id}`
- `user:email:{email}`
- `user:username:{username}`

### 5.4 Cache Performance Targets
- **Hit Rate:** > 80% for read operations
- **Miss Penalty:** < 5ms additional latency
- **Invalidation Time:** < 1ms

---

## 6. Security & Data Handling

### 6.1 Password Security

**Hashing Algorithm:** bcrypt
**Cost Factor:** 12
**Salt:** Auto-generated per password

**Hashing Process:**
```
1. Validate password strength
2. Generate salt (bcrypt automatic)
3. Hash password with salt (cost factor 12)
4. Store hash in database
5. Never store plaintext password
```

**Verification Process:**
```
1. Retrieve password_hash from database
2. Use bcrypt.compare(plaintext, hash)
3. Return boolean result
```

### 6.2 Data Sanitization

**Input Sanitization:**
- Strip leading/trailing whitespace
- Normalize email to lowercase
- Escape special characters for SQL
- Reject control characters

**Output Sanitization:**
- Never return password_hash in responses
- Remove deleted users from results
- Filter soft-deleted records in all queries

### 6.3 Sensitive Data Handling

**Never Log:**
- Passwords (plaintext or hashed)
- Full email addresses (use masked: j***@example.com)
- User IDs in error messages

**Always Log:**
- Operation type and timestamp
- Request ID for tracing
- Error codes (not details)

---

## 7. Error Handling

### 7.1 Error Types

| Error Code | Scenario | HTTP Status | Recovery |
|------------|----------|-------------|----------|
| `USER_EXISTS` | Email/username taken | 409 | Use different credentials |
| `USER_NOT_FOUND` | User doesn't exist | 404 | Verify user ID |
| `VALIDATION_ERROR` | Invalid input | 422 | Fix input data |
| `DATABASE_ERROR` | DB operation failed | 503 | Retry with backoff |
| `CACHE_ERROR` | Redis unavailable | N/A | Fallback to DB |
| `HASH_ERROR` | Password hashing failed | 500 | Retry or alert |

### 7.2 Error Response Format
```typescript
{
  success: false,
  error: {
    code: string,
    message: string,
    details?: object,
    recovery?: string
  }
}
```

### 7.3 Retry Logic

**Database Errors:**
- Max retries: 3
- Backoff: Exponential (1s, 2s, 4s)
- Timeout: 5 seconds per attempt

**Cache Errors:**
- Max retries: 1
- Backoff: None
- Fallback: Direct database query

---

## 8. Performance Considerations

### 8.1 Performance Targets

| Operation | Target (p95) | Max (p99) |
|-----------|--------------|-----------|
| `createUser` | < 200ms | < 400ms |
| `getUserById` (cached) | < 10ms | < 20ms |
| `getUserById` (uncached) | < 50ms | < 100ms |
| `updateUser` | < 100ms | < 200ms |
| `deleteUser` | < 100ms | < 200ms |
| `validateCredentials` | < 200ms | < 400ms |

### 8.2 Optimization Strategies

#### Database
- Connection pooling: 20-50 connections
- Prepared statements for all queries
- Index all frequently queried columns
- Use EXPLAIN ANALYZE to verify query plans

#### Caching
- Cache all read operations
- Batch invalidations when possible
- Use pipeline for multiple cache operations
- Monitor hit rate and adjust TTL

#### Password Hashing
- Use async bcrypt (non-blocking)
- Run in worker thread for Node.js
- Consider parallel hashing for batch operations

### 8.3 Scalability

**Horizontal Scaling:**
- Stateless service design
- Load balance across instances
- Share Redis cache cluster

**Vertical Scaling:**
- CPU-bound: password hashing
- Memory-bound: cache size
- I/O-bound: database connections

**Bottlenecks:**
- Password hashing: ~150ms per operation
- Database connection pool: 50 max connections
- Cache memory: 2GB limit

---

## 9. Dependencies

### 9.1 External Dependencies

| Dependency | Version | Purpose | Critical |
|------------|---------|---------|----------|
| PostgreSQL | 14+ | Data persistence | Yes |
| Redis | 6+ | Caching layer | No |
| bcrypt | 5+ | Password hashing | Yes |
| uuid | 8+ | ID generation | Yes |

### 9.2 Fallback Strategies

**Redis Unavailable:**
- Fall back to direct database queries
- Log cache miss rate
- Alert if cache down > 5 minutes

**Database Unavailable:**
- Return 503 Service Unavailable
- Retry with exponential backoff
- Alert immediately (critical)

---

## 10. Testing Requirements

### 10.1 Unit Tests
- [ ] Input validation for all operations
- [ ] Password hashing and verification
- [ ] Email normalization
- [ ] Username case-insensitive comparison
- [ ] Error handling for all paths

### 10.2 Integration Tests
- [ ] Create user with valid data
- [ ] Duplicate email rejection
- [ ] Duplicate username rejection
- [ ] Get user by ID (cache hit and miss)
- [ ] Update user and cache invalidation
- [ ] Delete user and cache invalidation
- [ ] Validate correct credentials
- [ ] Reject wrong credentials
- [ ] Transaction rollback on error

### 10.3 Performance Tests
- [ ] 100 concurrent createUser calls
- [ ] 1000 getUserById calls (measure cache hit rate)
- [ ] Password hashing under load
- [ ] Database connection pool exhaustion

### 10.4 Security Tests
- [ ] SQL injection via username/email
- [ ] Password never returned in response
- [ ] Password hash never logged
- [ ] Soft-deleted users not retrievable

---

## 11. Monitoring & Observability

### 11.1 Metrics to Track

**Performance Metrics:**
- Operation latency (p50, p95, p99)
- Cache hit rate
- Database query time
- Password hashing time

**Business Metrics:**
- Users created per hour
- Failed login attempts
- Active vs deleted users
- Most common operations

### 11.2 Logging

**Log Level: INFO**
- User created (user_id only)
- User updated (user_id, fields changed)
- User deleted (user_id)
- Cache hit/miss rate

**Log Level: WARN**
- Failed login attempts (masked email)
- Duplicate registration attempts
- Cache unavailable

**Log Level: ERROR**
- Database errors
- Password hashing errors
- Transaction rollbacks

### 11.3 Alerts

| Condition | Severity | Action |
|-----------|----------|--------|
| Cache hit rate < 70% | WARNING | Investigate |
| Database connection errors | CRITICAL | Page on-call |
| Password hashing > 500ms | WARNING | Check load |
| Transaction rollback rate > 5% | WARNING | Investigate |

---

## 12. Changelog

### Version 1.0.0 (2025-12-31)
**Status:** Active
**Changes:**
- Initial service specification
- Defined all CRUD operations
- Implemented caching strategy
- Established performance targets
- Created comprehensive test suite

---

## Appendix: Code Interface (Reference Only)

```typescript
interface UserManagementService {
  // Create new user
  createUser(data: CreateUserInput): Promise<User>;

  // Retrieve users
  getUserById(userId: UUID): Promise<User | null>;
  getUserByEmail(email: string): Promise<User | null>;

  // Update user
  updateUser(userId: UUID, updates: UpdateUserInput): Promise<User>;

  // Delete user (soft delete)
  deleteUser(userId: UUID): Promise<boolean>;

  // Validation
  validateCredentials(email: string, password: string): Promise<User | null>;
  isEmailTaken(email: string): Promise<boolean>;
  isUsernameTaken(username: string): Promise<boolean>;
}

interface CreateUserInput {
  username: string;
  email: string;
  password: string;
  role?: string;
}

interface UpdateUserInput {
  username?: string;
  email?: string;
  role?: string;
}

interface User {
  user_id: UUID;
  username: string;
  email: string;
  role: string;
  created_at: Date;
  updated_at: Date | null;
}
```

---

**End of Specification**
