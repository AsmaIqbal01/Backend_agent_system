# Backend Implementation Plan: User Management Feature

**Feature Spec:** SPEC:FEAT-001
**Plan Version:** 1.0.0
**Created:** 2025-12-31
**Status:** Ready for Implementation
**Orchestrator:** Backend Orchestrator Agent

---

## Executive Summary

**Goal:** Implement complete user lifecycle management (registration, authentication, profile management, deletion)

**Complexity:** High
**Priority:** Critical
**Estimated Components:** 5 endpoints, 2 services, 1 database table, 4 skills

**Success Criteria:**
- All 5 endpoints operational
- Performance targets met (< 200ms registration, < 150ms login)
- Support 1000+ concurrent users
- All security requirements implemented

---

## Implementation Strategy

### Phase 1: Foundation (Database + Services)
1. Create database schema and migrations
2. Implement User Management Service (SPEC:SVC-001)
3. Implement Auth Service (SPEC:SVC-002)

### Phase 2: API Layer (Endpoints)
4. Implement registration endpoint (SPEC:EP-001)
5. Implement login endpoint (SPEC:EP-002)
6. Implement profile endpoints (SPEC:EP-003, EP-004, EP-005)

### Phase 3: Optimization & Testing
7. Implement caching layer
8. Apply performance optimizations
9. Conduct testing (unit, integration, performance, security)

---

## Task Breakdown & Delegation

## TASK 1: Database Schema Setup
**Delegated To:** Database Sub-Agent
**Skill Applied:** `db-schema-normalization`
**Priority:** Critical (blocking)
**Estimated Effort:** Medium

### Objectives
- Create `users` table with proper schema
- Add indexes for performance
- Create migration scripts
- Ensure data integrity constraints

### Specifications Reference
- Database schema: SPEC:FEAT-001 Section 7
- Index requirements: SPEC:FEAT-001 Section 7.2

### Deliverables
```sql
-- Migration: 001_create_users_table.sql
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
CREATE UNIQUE INDEX idx_users_username_lower ON users(LOWER(username));
CREATE INDEX idx_users_created_at ON users(created_at);
CREATE INDEX idx_users_active ON users(deleted_at) WHERE deleted_at IS NULL;
```

### Validation Checklist
- [ ] Table created with all required columns
- [ ] Primary key on `id` (UUID)
- [ ] Unique constraints on `email` and `username`
- [ ] Case-insensitive username uniqueness
- [ ] All indexes created
- [ ] Migration script tested (up and down)
- [ ] No breaking changes to existing schema

### Dependencies
- PostgreSQL 14+ installed and configured
- Database connection established

---

## TASK 2: User Management Service Implementation
**Delegated To:** API Sub-Agent + Database Sub-Agent
**Skills Applied:** `validate-email`, `hash-password`, `db-transaction`
**Priority:** Critical (blocking)
**Estimated Effort:** High

### Objectives
- Implement core user CRUD operations
- Handle password hashing (bcrypt, cost 12)
- Manage database transactions
- Implement caching layer (Redis)

### Specifications Reference
- Service spec: SPEC:SVC-001 or SPEC:SVC-002
- Operations: SPEC:FEAT-001 Section 3.2

### Service Operations to Implement

#### Operation 1: createUser
**Input:** `{ username, email, password }`
**Process:**
1. Apply skill: `validate-email` on email field
2. Check email uniqueness (query DB)
3. Check username uniqueness (query DB, case-insensitive)
4. Apply skill: `hash-password` on password (bcrypt, cost 12)
5. Apply skill: `db-transaction` to insert user
6. Return user object (without password_hash)

**Output:** `{ user_id, username, email, role, created_at }`
**Error Codes:** `VALIDATION_ERROR`, `USER_EXISTS`, `DATABASE_ERROR`

#### Operation 2: getUserById
**Input:** `{ user_id }`
**Process:**
1. Check cache: `user:id:{user_id}` (Redis, TTL 5min)
2. If cache miss, query database
3. Store in cache before returning
4. Return user object

**Output:** `{ user_id, username, email, role, created_at, updated_at } | null`
**Error Codes:** None (returns null if not found)

#### Operation 3: getUserByEmail
**Input:** `{ email }`
**Process:**
1. Normalize email (lowercase)
2. Query database (includes password_hash for auth)
3. Do NOT cache (contains password_hash)
4. Return user object with password_hash

**Output:** `{ user_id, username, email, password_hash, role, created_at } | null`
**Error Codes:** None

#### Operation 4: updateUser
**Input:** `{ user_id, updates: { username?, email?, role? } }`
**Process:**
1. Validate updated fields (if provided)
2. Check uniqueness of new email/username if changed
3. Apply skill: `db-transaction` to update
4. Invalidate cache: `user:id:{user_id}`, `user:email:{old_email}`
5. Return updated user

**Output:** `{ user_id, username, email, role, created_at, updated_at }`
**Error Codes:** `VALIDATION_ERROR`, `USER_EXISTS`, `USER_NOT_FOUND`, `DATABASE_ERROR`

#### Operation 5: deleteUser
**Input:** `{ user_id }`
**Process:**
1. Apply skill: `db-transaction` to soft delete (set deleted_at)
2. Invalidate all caches for user
3. Return success

**Output:** `{ success: true }`
**Error Codes:** `USER_NOT_FOUND`, `DATABASE_ERROR`

#### Operation 6: validateCredentials
**Input:** `{ email, password }`
**Process:**
1. Call getUserByEmail to get user with password_hash
2. If user not found, return null (don't reveal)
3. Compare password with hash using bcrypt
4. If match, return user (without password_hash)
5. If no match, return null

**Output:** `{ user_id, username, email, role } | null`
**Error Codes:** None (returns null on failure)

### Validation Checklist
- [ ] All 6 operations implemented
- [ ] Email validation uses `validate-email` skill
- [ ] Password hashing uses `hash-password` skill (bcrypt, cost 12)
- [ ] Database operations use `db-transaction` skill
- [ ] Caching implemented with 5min TTL
- [ ] Cache invalidation on update/delete
- [ ] All error codes handled
- [ ] No password_hash in non-auth responses
- [ ] Async operations (bcrypt non-blocking)

### Dependencies
- TASK 1 completed (database schema exists)
- Skills available: `validate-email`, `hash-password`, `db-transaction`
- Redis connection configured

---

## TASK 3: Auth Service Implementation
**Delegated To:** Auth Sub-Agent
**Skill Applied:** `generate-jwt`
**Priority:** Critical (blocking)
**Estimated Effort:** Medium

### Objectives
- Generate JWT tokens on login
- Validate JWT tokens for protected endpoints
- Handle token expiration
- Implement token refresh strategy

### Specifications Reference
- Auth requirements: SPEC:FEAT-001 Section 4
- JWT spec: See feature spec Section 2.2 (Authentication Response)

### Operations to Implement

#### Operation 1: generateToken
**Input:** `{ user: { user_id, username, role } }`
**Process:**
1. Apply skill: `generate-jwt`
2. Include claims: `{ sub: user_id, username, role, iat, exp, iss }`
3. Set expiry: 1 hour (3600 seconds)
4. Sign with HS256 algorithm
5. Return token and expiry

**Output:** `{ token, expires_at, user }`
**Error Codes:** `TOKEN_GENERATION_ERROR`

#### Operation 2: verifyToken
**Input:** `{ token }`
**Process:**
1. Verify JWT signature
2. Check token expiration
3. Extract user claims
4. Verify user still exists (optional: check DB)
5. Return user data

**Output:** `{ user_id, username, role } | null`
**Error Codes:** `TOKEN_EXPIRED`, `TOKEN_INVALID`

### Validation Checklist
- [ ] JWT generation uses `generate-jwt` skill
- [ ] Token includes all required claims
- [ ] Token expiry set to 1 hour
- [ ] Signature verification works
- [ ] Expired tokens rejected
- [ ] Invalid tokens rejected
- [ ] JWT secret stored securely (env variable)

### Dependencies
- JWT library (e.g., jsonwebtoken) installed
- JWT_SECRET environment variable configured

---

## TASK 4: Registration Endpoint
**Delegated To:** API Sub-Agent
**Skills Applied:** Endpoint validation, error handling
**Priority:** High
**Estimated Effort:** Medium

### Objectives
- Implement POST /api/v1/users/register
- Validate input data
- Call User Management Service
- Return appropriate responses

### Specifications Reference
- Endpoint spec: SPEC:EP-001
- API contract: SPEC:FEAT-001 Section 3.1

### Implementation Flow
```
1. Receive POST request with { username, email, password }
2. Validate request body schema
   - username: 3-50 chars, alphanumeric + underscore
   - email: valid email format
   - password: min 8 chars, 1 upper, 1 number
3. Call userService.createUser(data)
4. If success:
   - Return 201 Created
   - Body: { success: true, data: { user_id, username, email, role, created_at } }
5. If error:
   - USER_EXISTS → 409 Conflict
   - VALIDATION_ERROR → 422 Unprocessable Entity
   - DATABASE_ERROR → 503 Service Unavailable
```

### Request/Response Examples
**Request:**
```http
POST /api/v1/users/register HTTP/1.1
Content-Type: application/json

{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

**Success Response (201):**
```json
{
  "success": true,
  "data": {
    "user_id": "550e8400-e29b-41d4-a716-446655440000",
    "username": "john_doe",
    "email": "john@example.com",
    "role": "user",
    "created_at": "2025-12-31T12:00:00Z"
  }
}
```

**Error Response (409):**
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

### Validation Checklist
- [ ] Endpoint route registered: POST /api/v1/users/register
- [ ] Request body validation implemented
- [ ] Service call: userService.createUser()
- [ ] Success returns 201 with user data
- [ ] Errors mapped to correct HTTP status codes
- [ ] Rate limiting: 10 requests/hour per IP
- [ ] No authentication required (public endpoint)

### Dependencies
- TASK 2 completed (User Management Service available)

---

## TASK 5: Login Endpoint
**Delegated To:** API Sub-Agent + Auth Sub-Agent
**Skills Applied:** Endpoint validation, JWT generation
**Priority:** High
**Estimated Effort:** Medium

### Objectives
- Implement POST /api/v1/users/login
- Validate credentials
- Generate JWT token
- Return token and user data

### Specifications Reference
- Endpoint spec: SPEC:EP-002
- Auth requirements: SPEC:FEAT-001 Section 4

### Implementation Flow
```
1. Receive POST request with { email, password }
2. Validate request body schema
3. Call userService.validateCredentials(email, password)
4. If credentials valid:
   - Call authService.generateToken(user)
   - Return 200 OK with token
5. If credentials invalid:
   - Return 401 Unauthorized (don't reveal if email exists)
6. Track failed attempts (rate limiting: 5 attempts/min per IP)
```

### Request/Response Examples
**Request:**
```http
POST /api/v1/users/login HTTP/1.1
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expires_at": "2025-12-31T13:00:00Z",
    "user": {
      "user_id": "550e8400-e29b-41d4-a716-446655440000",
      "username": "john_doe",
      "role": "user"
    }
  }
}
```

**Error Response (401):**
```json
{
  "success": false,
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "Invalid email or password",
    "recovery": "Check your credentials and try again"
  }
}
```

### Validation Checklist
- [ ] Endpoint route registered: POST /api/v1/users/login
- [ ] Request body validation implemented
- [ ] Service calls: validateCredentials(), generateToken()
- [ ] Success returns 200 with JWT token
- [ ] Failed login returns 401 (generic message)
- [ ] Rate limiting: 5 attempts/min per IP
- [ ] No authentication required (public endpoint)
- [ ] Lock account after repeated failures (optional)

### Dependencies
- TASK 2 completed (User Management Service)
- TASK 3 completed (Auth Service)

---

## TASK 6: Profile Management Endpoints
**Delegated To:** API Sub-Agent
**Skills Applied:** Endpoint validation, authorization
**Priority:** High
**Estimated Effort:** High (3 endpoints)

### Endpoints to Implement

#### 6.1: GET /api/v1/users/:id
**Purpose:** Retrieve user profile

**Flow:**
```
1. Receive GET request with user_id parameter
2. Extract JWT from Authorization header
3. Call authService.verifyToken(token)
4. Check authorization: user can view own profile OR is admin
5. Call userService.getUserById(user_id)
6. If user exists, return 200 with user data
7. If not found, return 404
8. If unauthorized, return 403
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "user_id": "uuid",
    "username": "john_doe",
    "email": "john@example.com",
    "role": "user",
    "created_at": "2025-12-31T12:00:00Z"
  }
}
```

#### 6.2: PUT /api/v1/users/:id
**Purpose:** Update user profile

**Flow:**
```
1. Receive PUT request with user_id and update fields
2. Verify JWT token
3. Check authorization: user can update own profile only
4. Validate update fields (username, email)
5. Call userService.updateUser(user_id, updates)
6. Return 200 with updated user data
7. Handle errors: 403 (unauthorized), 409 (duplicate), 422 (validation)
```

**Request:**
```http
PUT /api/v1/users/550e8400-e29b-41d4-a716-446655440000 HTTP/1.1
Authorization: Bearer <token>
Content-Type: application/json

{
  "username": "new_username",
  "email": "newemail@example.com"
}
```

#### 6.3: DELETE /api/v1/users/:id
**Purpose:** Delete user account (soft delete)

**Flow:**
```
1. Receive DELETE request with user_id
2. Verify JWT token
3. Check authorization: user can delete own account OR is admin
4. Prevent admin from deleting self
5. Call userService.deleteUser(user_id)
6. Return 200 with success message
7. Handle errors: 403 (unauthorized), 404 (not found), 409 (cannot delete self)
```

**Response (200):**
```json
{
  "success": true,
  "message": "User successfully deleted"
}
```

### Validation Checklist
- [ ] All 3 endpoints registered with correct routes
- [ ] JWT authentication middleware applied
- [ ] Authorization logic implemented per spec
- [ ] Service calls: verifyToken(), getUserById(), updateUser(), deleteUser()
- [ ] Cache utilized for GET (read operations)
- [ ] Proper HTTP status codes returned
- [ ] Rate limiting applied: 30 requests/min per user

### Dependencies
- TASK 2 completed (User Management Service)
- TASK 3 completed (Auth Service)

---

## TASK 7: Performance Optimization
**Delegated To:** Performance Sub-Agent
**Skill Applied:** `caching-optimization`
**Priority:** Medium
**Estimated Effort:** Medium

### Objectives
- Implement Redis caching layer
- Optimize database queries
- Configure connection pooling
- Meet performance targets

### Specifications Reference
- Performance requirements: SPEC:FEAT-001 Section 5
- Caching strategy: SPEC:SVC-001 Section 5 (or SVC-002)

### Optimization Tasks

#### 7.1: Caching Layer
**Implementation:**
- Cache user profiles in Redis (TTL: 5 minutes)
- Cache keys: `user:id:{uuid}`, `user:email:{email}`
- Invalidate on update/delete
- Target cache hit rate: > 80%

**Apply skill:** `caching-optimization`

#### 7.2: Database Optimization
**Implementation:**
- Connection pool: min 20, max 50 connections
- Use prepared statements for all queries
- Verify indexes are being used (EXPLAIN ANALYZE)
- Enable query logging for slow queries (> 100ms)

#### 7.3: Password Hashing Optimization
**Implementation:**
- Use async bcrypt (non-blocking)
- For Node.js: run in worker threads
- Cost factor: 12 (balance security and performance)

### Performance Targets
- Registration: < 200ms (p95)
- Login: < 150ms (p95)
- Profile GET: < 100ms (p95)
- Profile UPDATE: < 100ms (p95)
- Profile DELETE: < 100ms (p95)

### Validation Checklist
- [ ] Redis caching implemented and tested
- [ ] Cache hit rate > 80% for reads
- [ ] Connection pooling configured
- [ ] All queries use prepared statements
- [ ] Query performance verified with EXPLAIN
- [ ] Bcrypt operations are async/non-blocking
- [ ] Performance targets measured and met

### Dependencies
- TASK 2 completed (User Management Service)
- Redis server configured and available

---

## TASK 8: Error Handling Implementation
**Delegated To:** Error Handling Sub-Agent
**Priority:** Medium
**Estimated Effort:** Medium

### Objectives
- Implement standardized error responses
- Add error logging and tracing
- Implement retry logic for transient failures
- Configure rate limiting

### Specifications Reference
- Error handling: SPEC:FEAT-001 Section 6
- Error codes: See feature spec Section 6.1

### Error Handling Requirements

#### 8.1: Standardized Error Format
**Implementation:**
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable message",
    "details": { "field": "fieldname", "value": "..." },
    "recovery": "What user should do",
    "trace_id": "req-xyz-123"
  }
}
```

#### 8.2: Error Codes to Implement
- `VALIDATION_ERROR` (422)
- `USER_EXISTS` (409)
- `USER_NOT_FOUND` (404)
- `INVALID_CREDENTIALS` (401)
- `TOKEN_EXPIRED` (401)
- `UNAUTHORIZED` (403)
- `DATABASE_ERROR` (503)
- `RATE_LIMIT_EXCEEDED` (429)
- `INTERNAL_ERROR` (500)

#### 8.3: Error Logging
**Implementation:**
- Log all errors with trace_id
- Include: timestamp, endpoint, user_id (if available), error code
- NEVER log: passwords, full tokens, sensitive PII
- Use appropriate log levels (WARN for 4xx, ERROR for 5xx)

#### 8.4: Retry Logic
**Implementation:**
- Database errors: 3 retries, exponential backoff (1s, 2s, 4s)
- Timeout errors: 2 retries, linear backoff
- Validation errors: No retry (client must fix)

#### 8.5: Rate Limiting
**Implementation:**
- Registration: 10 requests/hour per IP
- Login: 5 attempts/minute per IP
- Profile operations: 30 requests/minute per user
- Use Redis for distributed rate limiting

### Validation Checklist
- [ ] All error codes implemented with correct HTTP statuses
- [ ] Error responses follow standard format
- [ ] Error logging implemented (with trace IDs)
- [ ] No sensitive data in logs
- [ ] Retry logic for transient failures
- [ ] Rate limiting configured for all endpoints
- [ ] Rate limit errors return 429 with Retry-After header

### Dependencies
- All previous tasks (endpoints and services implemented)
- Redis for rate limiting

---

## TASK 9: Testing Implementation
**Delegated To:** All Sub-Agents (respective domains)
**Priority:** High
**Estimated Effort:** High

### Test Categories

#### 9.1: Unit Tests
**Delegated To:** Each sub-agent for their components
**Coverage Target:** > 80%

**Tests Required:**
- [ ] Email validation (validate-email skill)
- [ ] Password strength validation
- [ ] Password hashing (hash-password skill)
- [ ] JWT generation and verification (generate-jwt skill)
- [ ] Input sanitization
- [ ] Error code mapping

#### 9.2: Integration Tests
**Delegated To:** API Sub-Agent
**Coverage:** All happy paths + critical error paths

**Tests Required:**
- [ ] Registration flow (success)
- [ ] Registration with duplicate email (409)
- [ ] Registration with duplicate username (409)
- [ ] Login flow (success)
- [ ] Login with wrong password (401)
- [ ] Get profile (own profile)
- [ ] Get profile (unauthorized - other user)
- [ ] Update profile (success)
- [ ] Update profile (unauthorized)
- [ ] Delete account (success)
- [ ] Token expiration handling

#### 9.3: Performance Tests
**Delegated To:** Performance Sub-Agent

**Tests Required:**
- [ ] 1000 concurrent registrations (< 200ms p95)
- [ ] 1000 concurrent logins (< 150ms p95)
- [ ] Cache hit rate measurement (> 80%)
- [ ] Database query performance (all < 10ms)
- [ ] Connection pool under load

#### 9.4: Security Tests
**Delegated To:** Auth Sub-Agent

**Tests Required:**
- [ ] SQL injection attempts (should be blocked)
- [ ] XSS in username/email (should be sanitized)
- [ ] Password brute force (rate limiting works)
- [ ] Token tampering (should be rejected)
- [ ] Authorization bypass attempts (should fail)
- [ ] Common password rejection

### Validation Checklist
- [ ] All test suites created and passing
- [ ] Unit test coverage > 80%
- [ ] All integration tests passing
- [ ] Performance targets met in tests
- [ ] All security tests passing
- [ ] CI/CD pipeline runs all tests

### Dependencies
- All implementation tasks completed (TASK 1-8)

---

## Skills Application Matrix

| Skill | Task(s) | Sub-Agent | Purpose |
|-------|---------|-----------|---------|
| `validate-email` | TASK 2, TASK 4 | API, Database | Validate email format and syntax |
| `hash-password` | TASK 2, TASK 4 | API, Database | Hash passwords with bcrypt (cost 12) |
| `generate-jwt` | TASK 3, TASK 5 | Auth | Create JWT tokens for authentication |
| `db-transaction` | TASK 2 | Database | Ensure atomic database operations |
| `db-schema-normalization` | TASK 1 | Database | Design normalized schema |
| `caching-optimization` | TASK 7 | Performance | Implement Redis caching |
| `endpoint-validation` | TASK 4, 5, 6 | API | Validate API request schemas |

---

## Dependencies & Prerequisites

### Infrastructure
- [x] PostgreSQL 14+ installed and configured
- [x] Redis 6+ installed and configured (for caching)
- [ ] Node.js / Python / [Runtime] installed
- [ ] Environment variables configured (JWT_SECRET, DB_URL, REDIS_URL)

### Libraries
- [ ] bcrypt (for password hashing)
- [ ] jsonwebtoken (for JWT)
- [ ] uuid (for ID generation)
- [ ] Database client (pg for PostgreSQL)
- [ ] Redis client

### Specifications
- [x] SPEC:FEAT-001 (User Management Feature)
- [ ] SPEC:EP-001 through EP-005 (Endpoints)
- [ ] SPEC:SVC-001 or SVC-002 (Services)

---

## Implementation Order

### Critical Path (Blocking)
```
TASK 1 (Database Schema)
   ↓
TASK 2 (User Management Service)
   ↓
TASK 3 (Auth Service)
   ↓
TASK 4 (Registration Endpoint)
   ↓
TASK 5 (Login Endpoint)
   ↓
TASK 6 (Profile Endpoints)
```

### Parallel Path (Can be done concurrently)
```
TASK 7 (Performance Optimization) - Can start after TASK 2
TASK 8 (Error Handling) - Can start after TASK 4, 5, 6
TASK 9 (Testing) - Ongoing throughout
```

### Recommended Sequence
1. TASK 1 → TASK 2 → TASK 3 (Foundation)
2. TASK 4 → TASK 5 (Public endpoints)
3. TASK 6 (Protected endpoints)
4. TASK 7 (Performance) + TASK 8 (Error handling) in parallel
5. TASK 9 (Testing) - verify all requirements met

---

## Monitoring & Validation

### Metrics to Track During Implementation
- Response times (p50, p95, p99) for each endpoint
- Cache hit rate
- Database query performance
- Error rates by error code
- Request rates and rate limiting effectiveness

### Success Criteria Validation
- [ ] All 5 endpoints operational
- [ ] Registration < 200ms (p95)
- [ ] Login < 150ms (p95)
- [ ] Profile operations < 100ms (p95)
- [ ] System handles 1000+ concurrent users
- [ ] All security requirements met
- [ ] All tests passing

---

## Risk Mitigation

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Performance targets not met | Medium | High | Implement caching early, benchmark continuously |
| Security vulnerabilities | Low | Critical | Follow security checklist, conduct security tests |
| Database schema changes needed | Medium | Medium | Use migrations, test rollback procedures |
| Cache failures impact availability | Low | Medium | Implement fallback to direct DB queries |
| bcrypt hashing too slow | Low | Medium | Use async operations, consider worker threads |

---

## Rollout Plan

### Phase 1: Internal Testing
- Deploy to development environment
- Run all test suites
- Manual testing by team
- Performance benchmarking

### Phase 2: Staging Deployment
- Deploy to staging environment
- Conduct user acceptance testing
- Load testing with realistic data
- Security audit

### Phase 3: Production Rollout
- Deploy registration and login endpoints first
- Monitor performance and errors
- Deploy profile management endpoints
- Enable full feature access

### Rollback Plan
- Database migrations are reversible
- Feature flags for endpoints
- Can disable individual endpoints
- Cache can be cleared if issues arise

---

## Token Optimization Notes

**Spec References:** Use shorthand to minimize token usage
- SPEC:FEAT-001 instead of repeating full spec content
- SPEC:EP-XXX for endpoint specifications
- SPEC:SVC-XXX for service specifications

**Implementation:** Do not duplicate spec content
- Reference specifications, don't copy
- Link to sections: e.g., "See SPEC:FEAT-001 Section 5"
- Summarize only what's needed for implementation

**Agent Communication:** Structured format
- Use tables for task breakdowns
- Bullet points for checklists
- Code blocks for examples only

---

## Next Steps

1. **Review this plan** with stakeholders
2. **Assign sub-agents** to tasks
3. **Begin TASK 1** (Database Schema)
4. **Track progress** using checklist format
5. **Update plan** if deviations occur
6. **Validate against specs** at each milestone

---

## Constitutional Compliance Checklist

- [x] Spec-driven: All tasks reference specifications
- [x] Modular: Tasks are atomic and reusable
- [x] No implementation code: Plan only, no actual code
- [x] Token efficient: Uses references, not duplication
- [x] Delegated properly: Tasks assigned to appropriate sub-agents
- [x] Skills applied: All required skills identified and mapped
- [x] Versioned: Plan has version number
- [x] Testable: Clear validation criteria for each task

---

**End of Implementation Plan**

**Status:** Ready for execution
**Next Action:** Begin TASK 1 (Database Schema Setup)
