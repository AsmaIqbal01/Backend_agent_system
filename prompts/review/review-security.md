# Prompt: Review Security

**Purpose:** Review backend systems for security vulnerabilities and best practices
**Context:** Use during or after implementation planning
**Version:** 1.0.0

---

## Input Requirements

- **Artifact to Review:** Plan, specification, or implementation
- **Security Focus Areas:** Authentication, Authorization, Data Handling, etc.

---

## Security Review Checklist

### Authentication
- [ ] Passwords properly hashed (bcrypt/argon2)
- [ ] JWT tokens properly signed and validated
- [ ] Token expiration configured
- [ ] Secure password requirements enforced

### Authorization
- [ ] Role-based access control implemented
- [ ] Resource ownership validated
- [ ] Authorization checks on all protected endpoints
- [ ] Principle of least privilege followed

### Data Handling
- [ ] Sensitive data encrypted at rest
- [ ] Sensitive data encrypted in transit (HTTPS)
- [ ] No sensitive data in logs
- [ ] PII properly protected

### Input Validation
- [ ] All inputs validated at API boundary
- [ ] SQL injection prevention (parameterized queries)
- [ ] XSS prevention (input sanitization)
- [ ] CSRF protection implemented

### Security Controls
- [ ] Rate limiting on authentication endpoints
- [ ] Brute force protection
- [ ] Session management secure
- [ ] Error messages don't leak information

---

## Output Format

```markdown
# Security Review Report

**Artifact:** [Path]
**Review Date:** YYYY-MM-DD
**Security Level:** ✅ Secure | ⚠️ Needs Improvement | ❌ Vulnerabilities Found

## Summary
[Overall security assessment]

## Critical Issues (Fix Immediately)
1. [Issue] - Impact: [Description]

## Security Improvements (Recommended)
1. [Recommendation]

## Best Practices Applied
✅ [Practice 1]
✅ [Practice 2]

## OWASP Top 10 Compliance
[Assessment against OWASP Top 10]

## Conclusion
[Security verdict and recommendations]
```

---

## Common Security Issues

### Authentication Issues
- Weak password requirements
- Passwords stored in plaintext
- No password hashing salt
- Hardcoded credentials
- Insufficient session timeout

### Authorization Issues
- Missing authorization checks
- Broken access control
- Insecure direct object references
- Privilege escalation possible

### Data Security Issues
- Sensitive data in logs
- Unencrypted sensitive data
- SQL injection vulnerabilities
- XSS vulnerabilities
- Missing input validation

### Configuration Issues
- Debug mode in production
- Default credentials
- Exposed API keys
- Insecure CORS configuration
- Missing security headers

---

## Security Best Practices

### DO:
✓ Hash all passwords with bcrypt (cost 12+)
✓ Use HTTPS everywhere
✓ Validate all inputs
✓ Use parameterized queries
✓ Implement rate limiting
✓ Log security events
✓ Keep dependencies updated
✓ Follow principle of least privilege

### DON'T:
✗ Store passwords in plaintext
✗ Expose sensitive data in errors
✗ Trust client-side validation
✗ Use weak encryption
✗ Hardcode secrets
✗ Disable security features
✗ Ignore security updates

---

**End of Prompt**
