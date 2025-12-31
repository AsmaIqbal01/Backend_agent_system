# Endpoint: Create User (Registration)

**Version:** 1.0.0
**Status:** Active
**Owner:** Backend Orchestrator Agent
**Created:** 2025-12-31
**Last Updated:** 2025-12-31
**Spec ID:** SPEC:EP-001

---

## Metadata

| Property | Value |
|----------|-------|
| **Type** | Endpoint |
| **Priority** | Critical |
| **Complexity** | Medium |
| **Dependencies** | SPEC:SVC-001 (User Management Service) |
| **Related Specs** | SPEC:FEAT-001 (User Management Feature) |
| **Skills Used** | validate-email, hash-password, db-transaction |

---

## 1. Goal / Purpose

### 1.1 Overview
Enable new users to create accounts in the system by providing username, email, and password. This is the entry point for all user onboarding.

### 1.2 Success Criteria
- [ ] User can register with valid credentials
- [ ] Email and username uniqueness enforced
- [ ] Password securely hashed before storage
- [ ] Response time < 200ms (p95)
- [ ] Proper validation errors returned

---

## 2. API Contract

### 2.1 Endpoint Definition

**HTTP Method:** `POST`
**Path:** `/api/v1/users/register`
**Content-Type:** `application/json`
**Accept:** `application/json`

### 2.2 Request Specification

#### Request Headers
| Header | Required | Description | Example |
|--------|----------|-------------|---------|
| `Content-Type` | Yes | Request format | "application/json" |
| `X-Request-ID` | No | Trace ID | "req-abc-123" |

#### Request Body
```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

#### Request Schema
| Field | Type | Required | Validation | Example |
|-------|------|----------|------------|---------|
| `username` | string | Yes | 3-50 chars, alphanumeric + underscore | "john_doe" |
| `email` | string | Yes | Valid email format | "john@example.com" |
| `password` | string | Yes | Min 8 chars, 1 upper, 1 number, 1 special | "SecurePass123" |

### 2.3 Response Specification

#### Success Response (201 Created)
```json
{
  "success": true,
  "data": {
    "user_id": "550e8400-e29b-41d4-a716-446655440000",
    "username": "john_doe",
    "email": "john@example.com",
    "role": "user",
    "created_at": "2025-12-31T12:00:00Z"
  },
  "metadata": {
    "timestamp": "2025-12-31T12:00:00Z",
    "version": "1.0.0"
  }
}
```

#### Error Response (422 Validation Error)
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": {
      "errors": [
        {
          "field": "password",
          "value": "weak",
          "constraint": "Must be at least 8 characters with 1 uppercase and 1 number"
        }
      ]
    },
    "recovery": "Fix the validation errors and retry"
  }
}
```

#### Error Response (409 Conflict)
```json
{
  "success": false,
  "error": {
    "code": "USER_EXISTS",
    "message": "A user with this email already exists",
    "details": {
      "field": "email",
      "value": "john@example.com"
    },
    "recovery": "Use a different email address or log in with existing account"
  }
}
```

---

## 3. Inputs and Outputs

### 3.1 Input Validation

#### Username Rules
- **Length:** 3-50 characters
- **Format:** Alphanumeric and underscore only (`^[a-zA-Z0-9_]+$`)
- **Case:** Case-insensitive for uniqueness check
- **Reserved:** Cannot be "admin", "root", "system", "null"

#### Email Rules
- **Format:** Valid RFC 5322 email format
- **Length:** Max 255 characters
- **Normalization:** Lowercase before storage
- **Uniqueness:** Must not exist in database

#### Password Rules
- **Length:** Minimum 8 characters
- **Complexity:** At least 1 uppercase letter
- **Complexity:** At least 1 number
- **Complexity:** At least 1 special character (recommended, not required)
- **Common Passwords:** Reject top 10,000 common passwords
- **Storage:** Hashed with bcrypt (cost factor 12)

### 3.2 Output Fields
| Field | Type | Description | Always Present |
|-------|------|-------------|----------------|
| `user_id` | UUID | Unique user identifier | Yes |
| `username` | string | User's username | Yes |
| `email` | string | User's email (normalized) | Yes |
| `role` | string | User role (default: "user") | Yes |
| `created_at` | ISO8601 | Account creation timestamp | Yes |

---

## 4. Authentication & Authorization

### 4.1 Authentication
**Not Required** - This is a public endpoint for new user registration.

### 4.2 Rate Limiting
- **Per IP:** 10 registrations per hour
- **Global:** 1000 registrations per hour
- **Throttle Response:** HTTP 429 with `Retry-After` header

---

## 5. Database Interactions

### 5.1 Queries

#### Query 1: Check Email Uniqueness
```sql
SELECT id FROM users
WHERE email = $1 AND deleted_at IS NULL
LIMIT 1;
```
- **Purpose:** Verify email not already registered
- **Parameters:** `$1` = normalized email
- **Performance:** ~1ms (indexed on email)

#### Query 2: Check Username Uniqueness
```sql
SELECT id FROM users
WHERE LOWER(username) = LOWER($1) AND deleted_at IS NULL
LIMIT 1;
```
- **Purpose:** Verify username not already taken
- **Parameters:** `$1` = username
- **Performance:** ~1ms (indexed on username)

#### Query 3: Insert User
```sql
INSERT INTO users (id, username, email, password_hash, role, created_at)
VALUES ($1, $2, $3, $4, 'user', NOW())
RETURNING id, username, email, role, created_at;
```
- **Parameters:**
  - `$1` = generated UUID
  - `$2` = username
  - `$3` = normalized email
  - `$4` = bcrypt hash of password
- **Performance:** ~2-3ms

### 5.2 Transaction Flow
```sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- Check email uniqueness
SELECT id FROM users WHERE email = $1 AND deleted_at IS NULL;

-- Check username uniqueness
SELECT id FROM users WHERE LOWER(username) = LOWER($2) AND deleted_at IS NULL;

-- If both unique, insert
INSERT INTO users (id, username, email, password_hash, role, created_at)
VALUES ($3, $4, $5, $6, 'user', NOW())
RETURNING id, username, email, role, created_at;

COMMIT;
```

---

## 6. Error Handling

### 6.1 Error Codes

| Code | HTTP Status | Scenario | Recovery |
|------|-------------|----------|----------|
| `VALIDATION_ERROR` | 422 | Invalid input format | Fix validation errors |
| `USER_EXISTS` | 409 | Email/username taken | Use different credentials |
| `WEAK_PASSWORD` | 422 | Password too weak | Use stronger password |
| `RATE_LIMIT_EXCEEDED` | 429 | Too many attempts | Wait and retry |
| `DATABASE_ERROR` | 503 | DB connection failed | Retry later |
| `INTERNAL_ERROR` | 500 | Unexpected error | Contact support |

### 6.2 Validation Error Details
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": {
      "errors": [
        {
          "field": "username",
          "value": "ab",
          "constraint": "Must be 3-50 characters"
        },
        {
          "field": "email",
          "value": "invalid-email",
          "constraint": "Must be valid email format"
        },
        {
          "field": "password",
          "value": "short",
          "constraint": "Must be at least 8 characters with 1 uppercase and 1 number"
        }
      ]
    },
    "recovery": "Fix the validation errors and retry"
  }
}
```

---

## 7. Performance Considerations

### 7.1 Response Time Targets
- **p50:** < 100ms
- **p95:** < 200ms
- **p99:** < 400ms

### 7.2 Optimization Strategies

#### Password Hashing
- Use async bcrypt to avoid blocking event loop
- Cost factor: 12 (balance of security and performance)
- Estimated hashing time: ~150ms

#### Database
- Indexed queries on email and username (< 1ms each)
- Connection pooling (reuse connections)
- Transaction timeout: 5 seconds

#### Input Validation
- Validate synchronously before DB operations
- Fail fast on invalid input
- Use compiled regex for format validation

### 7.3 Scalability
- Stateless endpoint - can scale horizontally
- Database is bottleneck (vertical scaling or read replicas)
- Expected load: 10-50 registrations per minute

---

## 8. Testing Requirements

### 8.1 Unit Tests
- [ ] Username validation (length, format, reserved words)
- [ ] Email validation (format, normalization)
- [ ] Password validation (length, complexity, common passwords)
- [ ] Password hashing (bcrypt with correct cost)

### 8.2 Integration Tests
- [ ] Successful registration with valid data
- [ ] Duplicate email rejection
- [ ] Duplicate username rejection (case-insensitive)
- [ ] Invalid email format rejection
- [ ] Weak password rejection
- [ ] Database connection failure handling
- [ ] Transaction rollback on error

### 8.3 Performance Tests
- [ ] Single registration completes in < 200ms
- [ ] 100 concurrent registrations succeed
- [ ] Rate limiting enforced at 10/hour per IP

### 8.4 Security Tests
- [ ] SQL injection attempts blocked
- [ ] XSS in username/email sanitized
- [ ] Password not returned in response
- [ ] Password stored as hash, not plaintext
- [ ] Common password rejection works

---

## 9. Examples

### Example 1: Successful Registration

**Request:**
```http
POST /api/v1/users/register HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
  "username": "alice_wonder",
  "email": "alice@example.com",
  "password": "MySecure123!"
}
```

**Response:**
```http
HTTP/1.1 201 Created
Content-Type: application/json
X-Request-ID: req-xyz-789

{
  "success": true,
  "data": {
    "user_id": "550e8400-e29b-41d4-a716-446655440000",
    "username": "alice_wonder",
    "email": "alice@example.com",
    "role": "user",
    "created_at": "2025-12-31T12:00:00Z"
  },
  "metadata": {
    "timestamp": "2025-12-31T12:00:00Z",
    "version": "1.0.0"
  }
}
```

### Example 2: Duplicate Email

**Request:**
```http
POST /api/v1/users/register HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
  "username": "bob_builder",
  "email": "alice@example.com",
  "password": "SecurePass456"
}
```

**Response:**
```http
HTTP/1.1 409 Conflict
Content-Type: application/json

{
  "success": false,
  "error": {
    "code": "USER_EXISTS",
    "message": "A user with this email already exists",
    "details": {
      "field": "email",
      "value": "alice@example.com"
    },
    "recovery": "Use a different email address or log in with existing account"
  }
}
```

### Example 3: Validation Errors

**Request:**
```http
POST /api/v1/users/register HTTP/1.1
Host: api.example.com
Content-Type: application/json

{
  "username": "ab",
  "email": "not-an-email",
  "password": "weak"
}
```

**Response:**
```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json

{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": {
      "errors": [
        {
          "field": "username",
          "value": "ab",
          "constraint": "Must be 3-50 characters"
        },
        {
          "field": "email",
          "value": "not-an-email",
          "constraint": "Must be valid email format"
        },
        {
          "field": "password",
          "value": "weak",
          "constraint": "Must be at least 8 characters with 1 uppercase and 1 number"
        }
      ]
    },
    "recovery": "Fix the validation errors and retry"
  }
}
```

---

## 10. Changelog

### Version 1.0.0 (2025-12-31)
**Status:** Active
**Changes:**
- Initial endpoint specification
- Defined request/response schemas
- Established validation rules
- Documented error handling
- Created test requirements

---

**End of Specification**
