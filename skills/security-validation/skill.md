# Skill: security-validation

**Purpose:** Validate security requirements and identify vulnerabilities in backend specifications
**Category:** Security
**Version:** 1.0.0
**Status:** Active
**Used By:** Auth Sub-Agent
**Created:** 2025-12-31

---

## When to Use

- Reviewing authentication and authorization designs
- Validating API security requirements
- Identifying security gaps in specifications
- Ensuring OWASP compliance
- Validating password and token security

---

## How to Apply

1. Review authentication mechanism for security best practices
2. Validate authorization rules for proper access control
3. Check for common security vulnerabilities (OWASP Top 10)
4. Verify input validation and sanitization
5. Ensure sensitive data protection
6. Validate rate limiting and brute force protection

---

## Inputs

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| auth_spec | object | Authentication specification | { "mechanism": "JWT", "expiry": "1h" } |
| endpoints | array | API endpoints to validate | [{ "path": "/login", "method": "POST" }] |
| data_fields | array | Data fields to protect | ["password", "email", "ssn"] |

---

## Outputs

```json
{
  "success": true,
  "validation_result": {
    "security_score": "A",
    "vulnerabilities": [],
    "warnings": [
      {
        "type": "JWT_EXPIRY",
        "severity": "medium",
        "message": "JWT expiry of 24 hours is long. Consider 1 hour.",
        "recommendation": "Reduce token expiry to 1 hour"
      }
    ],
    "best_practices_applied": [
      "Password hashing with bcrypt",
      "JWT token-based authentication",
      "HTTPS required",
      "Rate limiting on auth endpoints"
    ],
    "owasp_compliance": {
      "A01_broken_access_control": "pass",
      "A02_cryptographic_failures": "pass",
      "A03_injection": "pass",
      "A07_auth_failures": "pass"
    }
  }
}
```

---

## Security Checks

### Authentication Security
- [ ] Password hashing algorithm (bcrypt, argon2)
- [ ] Password minimum requirements enforced
- [ ] JWT tokens properly signed
- [ ] Token expiration configured (< 1 hour recommended)
- [ ] Secure token storage on client
- [ ] HTTPS enforced

### Authorization Security
- [ ] Role-based access control implemented
- [ ] Resource ownership validated
- [ ] Authorization checks on all protected endpoints
- [ ] Principle of least privilege followed

### Input Validation
- [ ] All inputs validated at API boundary
- [ ] SQL injection prevention (parameterized queries)
- [ ] XSS prevention (input sanitization)
- [ ] File upload restrictions
- [ ] Request size limits

### Rate Limiting & Brute Force
- [ ] Rate limiting on authentication endpoints
- [ ] Brute force protection (account lockout)
- [ ] IP-based rate limiting
- [ ] CAPTCHA for repeated failures

### Data Protection
- [ ] Sensitive data encrypted in transit (HTTPS)
- [ ] Sensitive data encrypted at rest
- [ ] No sensitive data in logs
- [ ] PII properly protected
- [ ] Secure session management

---

## Common Vulnerabilities Detected

### Critical
- Passwords stored in plaintext
- No authentication on sensitive endpoints
- SQL injection vulnerabilities
- Missing authorization checks
- Hardcoded secrets/credentials

### High
- Weak password requirements
- Long JWT expiration (> 4 hours)
- Missing rate limiting
- No brute force protection
- Sensitive data in logs

### Medium
- Missing input validation
- No HTTPS enforcement
- Weak session timeout
- Missing CSRF protection
- Verbose error messages

### Low
- Missing security headers
- No audit logging
- Weak CORS configuration

---

## Examples

### Example 1: JWT Authentication Validation

**Input:**
```json
{
  "auth_spec": {
    "mechanism": "JWT",
    "algorithm": "HS256",
    "expiry": "1 hour",
    "password_hashing": "bcrypt",
    "cost_factor": 12
  },
  "endpoints": [
    {
      "path": "/api/v1/login",
      "method": "POST",
      "rate_limit": "5 per minute"
    }
  ]
}
```

**Output:**
```json
{
  "success": true,
  "validation_result": {
    "security_score": "A",
    "vulnerabilities": [],
    "warnings": [],
    "best_practices_applied": [
      "bcrypt password hashing (cost 12)",
      "JWT with 1 hour expiry",
      "Rate limiting on login endpoint",
      "HS256 signing algorithm"
    ],
    "recommendations": [
      "Consider adding brute force protection (account lockout)",
      "Implement refresh token strategy",
      "Add security headers (CSP, X-Frame-Options)"
    ]
  }
}
```

---

## Best Practices

### DO:
✓ Hash passwords with bcrypt (cost 12+)
✓ Use short JWT expiration (≤ 1 hour)
✓ Validate all inputs at API boundary
✓ Implement rate limiting on auth endpoints
✓ Use HTTPS everywhere
✓ Follow principle of least privilege
✓ Sanitize error messages (no info leakage)

### DON'T:
✗ Store passwords in plaintext
✗ Use weak password requirements
✗ Trust client-side validation
✗ Expose sensitive data in errors
✗ Skip authorization checks
✗ Hardcode secrets
✗ Use long-lived tokens without refresh

---

## OWASP Top 10 Validation

### A01: Broken Access Control
- Verify authorization checks on all endpoints
- Validate resource ownership
- Check for privilege escalation vulnerabilities

### A02: Cryptographic Failures
- Verify password hashing algorithm
- Check JWT signing algorithm
- Ensure HTTPS usage
- Validate encryption for sensitive data

### A03: Injection
- Check for parameterized queries
- Validate input sanitization
- Verify output encoding

### A07: Identification and Authentication Failures
- Validate password requirements
- Check session management
- Verify MFA implementation (if applicable)
- Check brute force protection

---

## Testing

- [ ] All authentication mechanisms validated
- [ ] Authorization rules checked
- [ ] OWASP Top 10 compliance verified
- [ ] Rate limiting configured
- [ ] Input validation comprehensive
- [ ] No sensitive data leakage
- [ ] Security headers configured

---

## Changelog

### Version 1.0.0 (2025-12-31)
- Initial skill definition
- OWASP Top 10 validation
- Authentication and authorization checks
- Common vulnerability detection

---

**End of Skill Definition**
