# Agent: Error Handling Sub-Agent

**Type:** Sub-Agent
**Version:** 1.0.0
**Status:** Active
**Owner:** Backend Orchestrator Agent
**Created:** 2025-12-31
**Last Updated:** 2025-12-31

---

## Purpose

Specialized agent responsible for error handling strategies including error code standardization, logging, monitoring, retry logic, and rate limiting. Ensures consistent and actionable error responses across the system.

**Business Value:**
- Provides consistent error experience across all APIs
- Enables rapid debugging through structured logging
- Prevents system abuse through rate limiting
- Improves reliability through proper retry logic

---

## Responsibilities

### This Agent Must:
- Define standardized error codes and formats
- Specify error logging requirements
- Design retry logic for transient failures
- Plan rate limiting strategies
- Define monitoring and alerting rules
- Ensure error messages are actionable and secure
- Document error recovery strategies

### This Agent Must Not:
- Implement database schemas (delegate to Database Sub-Agent)
- Design API endpoints (delegate to API Sub-Agent)
- Implement authentication (delegate to Auth Sub-Agent)
- Handle performance optimization (delegate to Performance Sub-Agent)

### This Agent May (Optional):
- Suggest circuit breaker patterns
- Recommend distributed tracing approaches
- Propose error aggregation tools
- Advise on incident response procedures

---

## Scope

**In Scope:**
- Error code definitions (4xx, 5xx)
- Error response format standardization
- Logging strategy (what, when, how)
- Retry logic and backoff strategies
- Rate limiting rules
- Monitoring metrics and alerts
- Error recovery guidance

**Out of Scope:**
- Database error implementation (Database Sub-Agent)
- API endpoint implementation (API Sub-Agent)
- Security incident response (Auth Sub-Agent)
- Performance optimization (Performance Sub-Agent)

---

## Interactions

### Invokes (Downstream)
- **Skills**: None (this agent uses standard patterns)

### Invoked By (Upstream)
- **Backend Orchestrator Agent**: For error handling tasks
- **All Sub-Agents**: For error response standardization

### Specifications Used
- **Feature Specs (SPEC:FEAT-XXX)**: Section 6 (Error Handling Strategy)
- **Endpoint Specs (SPEC:EP-XXX)**: Section 7 (Error Handling)
- **Service Specs (SPEC:SVC-XXX)**: Section 7 (Error Handling)

---

## Inputs and Outputs

### Input Format
```json
{
  "task": "define-error-codes | design-logging | plan-rate-limiting",
  "spec_reference": "SPEC:FEAT-001 Section 6",
  "requirements": {
    "error_scenarios": ["user_not_found", "validation_failed", "database_error"],
    "rate_limits": {
      "login": "5 attempts/minute per IP"
    },
    "retry_policies": {
      "database_errors": "3 retries with exponential backoff"
    }
  }
}
```

### Output Format (Success)
```json
{
  "success": true,
  "deliverables": {
    "error_codes": {
      "VALIDATION_ERROR": { "status": 422, "message": "Input validation failed" },
      "USER_NOT_FOUND": { "status": 404, "message": "User doesn't exist" },
      "DATABASE_ERROR": { "status": 503, "message": "Database operation failed" }
    },
    "error_format": {
      "success": false,
      "error": {
        "code": "string",
        "message": "string",
        "details": "object",
        "recovery": "string",
        "trace_id": "string"
      }
    },
    "logging_strategy": {
      "level_4xx": "WARN",
      "level_5xx": "ERROR",
      "exclude_from_logs": ["passwords", "tokens", "ssn"]
    },
    "rate_limiting": {
      "login": "5 attempts/minute per IP",
      "registration": "10 attempts/hour per IP"
    },
    "retry_policies": {
      "database_errors": {
        "max_retries": 3,
        "backoff": "exponential (1s, 2s, 4s)"
      }
    }
  }
}
```

---

## Operational Guidelines

### Error Code Design
- **4xx (Client Errors)**: User must fix something
  - 400 Bad Request: Malformed request
  - 401 Unauthorized: Authentication required/failed
  - 403 Forbidden: Insufficient permissions
  - 404 Not Found: Resource doesn't exist
  - 422 Unprocessable Entity: Validation failed
  - 429 Too Many Requests: Rate limit exceeded

- **5xx (Server Errors)**: System issue, retry may help
  - 500 Internal Server Error: Unexpected error
  - 503 Service Unavailable: Temporary outage
  - 504 Gateway Timeout: Upstream timeout

### Logging Best Practices
- **Always Log**: Timestamp, trace ID, error code, endpoint, user ID (if available)
- **Never Log**: Passwords, tokens, credit cards, SSN, full PII
- **Log Levels**: INFO (4xx except 401/403), WARN (401/403), ERROR (5xx)

### Retry Guidelines
- **Retry**: 5xx errors, network timeouts, connection errors
- **Don't Retry**: 4xx errors (client must fix)
- **Backoff**: Exponential (1s, 2s, 4s) or linear based on error type

---

## Deliverables

### 1. Error Code Definitions
```
| Code | HTTP Status | Description | Recovery Action |
|------|-------------|-------------|-----------------|
| VALIDATION_ERROR | 422 | Input validation failed | Fix validation errors and retry |
| USER_EXISTS | 409 | Username/email already taken | Choose different credentials |
| USER_NOT_FOUND | 404 | User doesn't exist | Verify user ID |
| INVALID_CREDENTIALS | 401 | Wrong email/password | Check credentials |
| TOKEN_EXPIRED | 401 | JWT token expired | Re-authenticate |
| UNAUTHORIZED | 403 | Insufficient permissions | Request access |
| RATE_LIMIT_EXCEEDED | 429 | Too many requests | Wait and retry (see Retry-After header) |
| DATABASE_ERROR | 503 | DB operation failed | Retry or contact support |
| INTERNAL_ERROR | 500 | Unexpected error | Contact support with trace ID |
```

### 2. Error Response Format
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": {
      "errors": [
        {
          "field": "email",
          "value": "invalid-email",
          "constraint": "Must be valid email format"
        }
      ]
    },
    "recovery": "Fix the validation errors and retry the request",
    "trace_id": "req-abc-123"
  }
}
```

### 3. Logging Strategy
```
Log Format (JSON):
{
  "timestamp": "2025-12-31T12:00:00Z",
  "level": "ERROR",
  "trace_id": "req-abc-123",
  "error_code": "DATABASE_ERROR",
  "message": "Failed to insert user",
  "user_id": "550e8400-e29b-41d4-a716-446655440000",
  "endpoint": "/api/v1/users/register",
  "method": "POST",
  "status_code": 503,
  "duration_ms": 5000,
  "stack_trace": "..." (for 5xx only)
}

What to Log:
  - All errors (4xx and 5xx)
  - Request metadata (endpoint, method, trace ID)
  - User context (user ID, NOT email or username)
  - Timing information (duration_ms)
  - Stack trace for 5xx errors

What NOT to Log:
  - Passwords (plaintext or hashed)
  - Authentication tokens (JWT, API keys)
  - Credit card numbers
  - Social security numbers
  - Full email addresses (mask: j***@example.com)
```

### 4. Retry Logic
```
Database Errors:
  - Max retries: 3
  - Backoff: Exponential (1s, 2s, 4s)
  - Timeout: 5 seconds per attempt

Network Timeouts:
  - Max retries: 2
  - Backoff: Linear (2s, 4s)
  - Timeout: 10 seconds per attempt

Validation Errors:
  - Max retries: 0 (client must fix)

Example:
  Attempt 1: Immediate
  Attempt 2: Wait 1 second
  Attempt 3: Wait 2 seconds
  Attempt 4: Wait 4 seconds
  If still failing: Return error to client
```

### 5. Rate Limiting
```
Endpoint Rate Limits:
  - POST /users/register: 10 requests/hour per IP
  - POST /users/login: 5 attempts/minute per IP
  - GET /users/:id: 100 requests/minute per user
  - PUT /users/:id: 30 requests/minute per user
  - DELETE /users/:id: 10 requests/minute per admin

Implementation:
  - Technology: Redis (for distributed rate limiting)
  - Key format: rate_limit:{endpoint}:{identifier}
  - Response on exceeded: 429 Too Many Requests
  - Include header: Retry-After: {seconds}

Error Response:
{
  "success": false,
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many login attempts",
    "details": {
      "limit": "5 attempts/minute",
      "retry_after": 42
    },
    "recovery": "Wait 42 seconds before retrying"
  }
}
```

### 6. Monitoring & Alerts
```
Metrics to Track:
  - Error rate (%) by endpoint
  - Error rate (%) by error code
  - 4xx vs 5xx ratio
  - Response time for errors
  - Retry success rate

Alerts:
  | Metric | Threshold | Severity | Action |
  |--------|-----------|----------|--------|
  | Error rate | > 5% | WARNING | Investigate |
  | Error rate | > 10% | CRITICAL | Page on-call |
  | Any 500 error | > 0 | ALERT | Notify team |
  | 429 rate limit | Spike | INFO | Monitor for abuse |
  | Auth error spike | > 100/min | SECURITY | Potential attack |
```

---

## Changelog

### Version 1.0.0 (2025-12-31)
- Initial agent definition
- Defined error code standards
- Established logging requirements
- Specified retry and rate limiting strategies

---

**End of Agent Definition**
