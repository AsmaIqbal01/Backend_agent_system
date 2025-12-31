# Service Specification: User Service

**Version:** 1.0.0
**Status:** Active
**Spec ID:** SPEC:SVC-002
**Owner:** Backend Orchestrator Agent
**Created:** 2025-12-31

---

## Purpose

Handle all business logic for user management including validation, authentication, password hashing, and database interactions. Serves as the central layer between API endpoints and the database.

**Business Value:**
- Centralizes user logic for reuse across all endpoints
- Ensures consistent validation and security
- Provides optimized database access with caching
- Maintains data integrity through transactions

---

## Service Operations

| Operation | Input | Output | Description |
|-----------|-------|--------|-------------|
| `createUser()` | UserData | User | Create new user with password hashing |
| `getUserById()` | UUID | User \| null | Get user by ID (cached) |
| `getUserByEmail()` | string | User \| null | Get user by email for login |
| `updateUser()` | UUID, Updates | User | Update user fields, invalidate cache |
| `deleteUser()` | UUID | boolean | Soft delete user account |
| `validateCredentials()` | email, password | User \| null | Check login credentials |
| `generateToken()` | User | JWT | Create authentication token |
| `verifyToken()` | JWT | User \| null | Validate and decode token |

---

## Inputs

### From API Endpoints
- **POST /users/register**: `{ username, email, password }`
- **POST /users/login**: `{ email, password }`
- **PUT /users/:id**: `{ username?, email?, role? }`
- **DELETE /users/:id**: `{ user_id }`

### From Other Services
- **Auth Middleware**: JWT tokens for verification
- **Admin Service**: User role management requests

### Input Validation
- **username**: 3-50 chars, alphanumeric + underscore, case-insensitive uniqueness
- **email**: Valid RFC 5322 format, lowercase normalized, unique
- **password**: Min 8 chars, 1 uppercase, 1 number, not in common password list
- **role**: Must be one of: 'user', 'admin'
- **user_id**: Valid UUID format

---

## Outputs

### Success Response
```json
{
  "success": true,
  "data": {
    "user_id": "550e8400-e29b-41d4-a716-446655440000",
    "username": "john_doe",
    "email": "john@example.com",
    "role": "user",
    "created_at": "2025-12-31T12:00:00Z",
    "updated_at": null
  }
}
```

### Token Response
```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expires_at": "2025-12-31T13:00:00Z",
    "user": { "user_id": "...", "username": "...", "role": "..." }
  }
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "USER_EXISTS",
    "message": "A user with this email already exists",
    "details": { "field": "email" },
    "recovery": "Use a different email or log in"
  }
}
```

---

## Database

### Tables Used

**Table: `users`**
- **Columns:** id (UUID), username (VARCHAR 50), email (VARCHAR 255), password_hash (VARCHAR 255), role (VARCHAR 20), created_at (TIMESTAMP), updated_at (TIMESTAMP), deleted_at (TIMESTAMP)
- **Primary Key:** id
- **Unique Constraints:** email, username (case-insensitive)
- **Default Values:** role = 'user', created_at = NOW()

**Table: `user_sessions` (optional, for token blacklisting)**
- **Columns:** id, user_id, token_hash, expires_at, revoked_at
- **Foreign Key:** user_id references users(id)

### Key Queries

**Query 1: Create User**
```sql
-- Check uniqueness first
SELECT id FROM users WHERE email = $1 OR LOWER(username) = LOWER($2) AND deleted_at IS NULL;

-- Insert if unique
INSERT INTO users (id, username, email, password_hash, role, created_at)
VALUES ($1, $2, $3, $4, 'user', NOW())
RETURNING id, username, email, role, created_at;
```
- **Performance:** ~3ms (includes uniqueness check)
- **Transaction:** Required

**Query 2: Get User by ID**
```sql
SELECT id, username, email, role, created_at, updated_at
FROM users
WHERE id = $1 AND deleted_at IS NULL;
```
- **Performance:** ~1ms (primary key lookup)
- **Cache:** 5 min TTL

**Query 3: Get User by Email (for login)**
```sql
SELECT id, username, email, password_hash, role, created_at, updated_at
FROM users
WHERE email = $1 AND deleted_at IS NULL;
```
- **Performance:** ~1ms (indexed)
- **Cache:** No (includes password_hash)

**Query 4: Update User**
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
- **Cache:** Invalidate immediately

**Query 5: Soft Delete User**
```sql
UPDATE users
SET deleted_at = NOW()
WHERE id = $1 AND deleted_at IS NULL;
```
- **Performance:** ~2ms
- **Cache:** Invalidate immediately

### Indexing Strategy
- **Primary:** `id` (clustered index)
- **Unique:** `email` - Fast email lookups and duplicate prevention
- **Unique:** `LOWER(username)` - Case-insensitive username uniqueness
- **Index:** `created_at` - User sorting and analytics
- **Partial Index:** `deleted_at IS NULL` - Active users only

---

## Authentication & Security

### Token Management (JWT)
- **JWT Creation:** Generate on successful login
- **Algorithm:** HS256 (HMAC with SHA-256)
- **Secret:** Stored in environment variable `JWT_SECRET`
- **Token Expiry:** 1 hour (3600 seconds)
- **Refresh Strategy:** Client re-authenticates after expiry
- **Claims:** `{ sub: user_id, username, role, iat, exp, iss }`

### Password Security
- **Hashing Algorithm:** bcrypt
- **Cost Factor:** 12 (provides ~150ms hash time)
- **Salt:** Auto-generated per password (bcrypt handles this)
- **Storage:** Only store hash, never plaintext
- **Validation:** Use `bcrypt.compare(plaintext, hash)`
- **Common Passwords:** Reject top 10,000 common passwords

### Data Security
- **Input Sanitization:** Strip HTML, escape SQL special chars
- **Email Normalization:** Lowercase all emails before storage
- **PII Logging:** Never log passwords, mask emails in logs
- **SQL Injection:** Use parameterized queries exclusively
- **Output Filtering:** Never return password_hash in responses

---

## Performance

### Targets
- **createUser:** < 200ms (p95) - includes bcrypt hashing
- **getUserById (cached):** < 10ms (p95)
- **getUserById (uncached):** < 50ms (p95)
- **updateUser:** < 100ms (p95)
- **validateCredentials:** < 200ms (p95) - includes bcrypt compare
- **Throughput:** 100 operations/second sustained

### Optimization Strategies

**Caching:**
- **What:** User profile data (without password_hash)
- **Where:** Redis
- **TTL:** 5 minutes (300 seconds)
- **Keys:** `user:id:{uuid}`, `user:email:{email}`
- **Invalidation:** On update/delete, clear all user's cache keys
- **Target Hit Rate:** > 80%

**Database:**
- **Connection Pool:** Min 10, Max 50 connections
- **Prepared Statements:** All queries use prepared statements
- **Batch Operations:** N/A (user operations typically single)
- **Pagination:** When listing users, max 100 per page

**Password Hashing:**
- **Async Operations:** Use async bcrypt (non-blocking)
- **Worker Threads:** For Node.js, hash in worker thread
- **No Caching:** Never cache password hashes

**Query Optimization:**
- All lookups use indexes (email, username, id)
- Avoid SELECT * (specify needed columns)
- Use EXPLAIN ANALYZE to verify query plans
- Soft delete (deleted_at) uses partial index

---

## Error Handling

### Error Codes

| Code | Description | Recovery Action |
|------|-------------|-----------------|
| `VALIDATION_ERROR` | Input validation failed | Fix the validation errors in request |
| `USER_EXISTS` | Email or username already taken | Use different credentials |
| `USER_NOT_FOUND` | User ID doesn't exist | Verify user ID is correct |
| `INVALID_CREDENTIALS` | Wrong email/password | Check login credentials |
| `WEAK_PASSWORD` | Password doesn't meet requirements | Use stronger password |
| `TOKEN_EXPIRED` | JWT token has expired | Re-authenticate |
| `TOKEN_INVALID` | JWT token is malformed/invalid | Provide valid token |
| `DATABASE_ERROR` | Database operation failed | Retry or contact support |
| `HASH_ERROR` | Password hashing failed | Retry the operation |
| `UNAUTHORIZED` | Missing authentication | Provide authentication token |

### Error Handling Logic
1. **Input Validation First:** Validate all inputs before DB operations
2. **Catch All Exceptions:** Wrap all operations in try-catch
3. **Log with Trace ID:** Include request ID for debugging (no sensitive data)
4. **Map to Error Codes:** Convert exceptions to standardized error codes
5. **Return Structured Errors:** Always use error response format
6. **Security:** Don't reveal whether email exists on login failures

### Retry Strategy
- **Database Errors:** 3 attempts, exponential backoff (1s, 2s, 4s)
- **Connection Timeouts:** 2 attempts, 5s timeout each
- **Validation Errors:** No retry (client must fix)
- **Password Hashing Errors:** 1 retry, then fail

---

## Dependencies

### Required Services
| Service | Purpose | Fallback |
|---------|---------|----------|
| None | This is a base service | N/A |

### Required Infrastructure
- **Database:** PostgreSQL 14+ (CRITICAL - no fallback)
- **Cache:** Redis 6+ (optional - fallback to direct DB queries)
- **Libraries:** bcrypt (^5.0), jsonwebtoken (^9.0), uuid (^9.0)

### Impact of Failures
- **PostgreSQL down:** Service completely unavailable (critical system)
- **Redis down:** Performance degraded, all queries hit DB directly
- **bcrypt library issue:** Cannot create/validate passwords (critical)
- **JWT library issue:** Cannot authenticate users (critical)

---

## Testing

### Unit Tests
- [ ] Email validation (format, normalization)
- [ ] Password validation (length, complexity, common passwords)
- [ ] Username validation (length, format, case-insensitivity)
- [ ] Password hashing (bcrypt with cost 12)
- [ ] Password comparison (correct and incorrect)
- [ ] JWT generation (claims, expiry)
- [ ] JWT verification (valid, expired, invalid)
- [ ] Input sanitization

### Integration Tests
- [ ] Create user with valid data (success)
- [ ] Create user with duplicate email (409 error)
- [ ] Create user with duplicate username case-insensitive (409 error)
- [ ] Get user by ID from cache (hit)
- [ ] Get user by ID without cache (miss, then cached)
- [ ] Update user and verify cache invalidation
- [ ] Delete user (soft delete, not retrievable)
- [ ] Validate correct credentials (success)
- [ ] Validate wrong password (fail, don't reveal email exists)
- [ ] Transaction rollback on database constraint violation

### Performance Tests
- [ ] 100 concurrent createUser operations
- [ ] 1000 getUserById operations (measure cache hit rate > 80%)
- [ ] Password hashing under load (< 200ms p95)
- [ ] Cache invalidation speed (< 10ms)
- [ ] Database connection pool at capacity

### Security Tests
- [ ] SQL injection attempts via username/email
- [ ] XSS attempts in username/email (sanitized)
- [ ] Password never returned in any response
- [ ] Password hash never logged
- [ ] Common passwords rejected
- [ ] Soft-deleted users not accessible
- [ ] JWT signature verification

---

## Monitoring

### Metrics to Track

**Performance:**
- Operation latency by operation type (p50, p95, p99)
- Cache hit rate (should be > 80%)
- Database query time by query type
- Password hash time (bcrypt operations)
- JWT generation/verification time

**Business:**
- Users created per hour/day
- Failed login attempts (security monitoring)
- Most frequent operations
- Active vs deleted users ratio

**System:**
- Database connection pool utilization
- Cache memory usage
- Error rate by error code
- Retry count and success rate

### Alerts

| Metric | Threshold | Severity | Action |
|--------|-----------|----------|--------|
| Error rate | > 5% | WARNING | Investigate logs |
| Error rate | > 10% | CRITICAL | Page on-call |
| Cache hit rate | < 70% | WARNING | Check Redis, adjust TTL |
| DB connections | > 80% pool | WARNING | Scale up or investigate leaks |
| Password hash time | > 500ms | WARNING | Check CPU load |
| Failed login spike | > 100/min | SECURITY | Potential attack |
| Database down | Any | CRITICAL | Page on-call immediately |

---

## Changelog

### Version 1.0.0 (2025-12-31)
- Initial service specification
- Defined 8 core operations
- Established caching strategy (5 min TTL, Redis)
- Set performance targets (< 200ms for writes)
- Implemented bcrypt password hashing (cost 12)
- Added JWT authentication (1 hour expiry)
- Created comprehensive test suite

---

## Quick Reference

### Common Operations
```javascript
// Create user
createUser({ username, email, password }) → User

// Login
validateCredentials(email, password) → User | null
generateToken(user) → JWT

// Retrieve
getUserById(uuid) → User | null (cached)
getUserByEmail(email) → User | null

// Update
updateUser(uuid, { username?, email?, role? }) → User

// Delete
deleteUser(uuid) → boolean
```

### Performance Targets
- **Create:** < 200ms (includes bcrypt)
- **Read (cached):** < 10ms
- **Read (uncached):** < 50ms
- **Update:** < 100ms
- **Delete:** < 100ms
- **Login:** < 200ms (includes bcrypt compare)

### Cache Keys
```
user:id:{uuid}              # User by ID
user:email:{email}          # User by email (without password_hash)
```

### Error Response Format
```json
{
  "success": false,
  "error": {
    "code": "USER_EXISTS",
    "message": "A user with this email already exists",
    "details": { "field": "email", "value": "john@example.com" },
    "recovery": "Use a different email address or log in"
  }
}
```

---

**End of Specification**
