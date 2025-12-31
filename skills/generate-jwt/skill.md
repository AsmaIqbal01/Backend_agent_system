# Skill: generate-jwt

**Purpose:** Generate JWT (JSON Web Token) with specified claims and expiration
**Category:** Security
**Version:** 1.0.0
**Status:** Active
**Used By:** Auth Sub-Agent
**Created:** 2025-12-31

---

## When to Use

- User successfully logs in (generate access token)
- Refreshing expired tokens
- Generating service-to-service tokens
- API authentication

---

## How to Apply

1. Receive user/service data and expiration time
2. Create token claims (payload)
3. Sign token with secret or private key
4. Return signed JWT

---

## Inputs

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| subject | string | User ID or subject identifier | "550e8400-e29b-41d4-a716-446655440000" |
| payload | object | Additional claims (username, role, etc.) | { "username": "john", "role": "user" } |
| expiry | number | Token lifetime in seconds | 3600 (1 hour) |
| algorithm | string | Signing algorithm | "HS256" or "RS256" |

---

## Outputs

### Success
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI1NTBlODQwMC1lMjliLTQxZDQtYTcxNi00NDY2NTU0NDAwMDAiLCJ1c2VybmFtZSI6ImpvaG5fZG9lIiwicm9sZSI6InVzZXIiLCJpYXQiOjE3MDM5ODA4MDAsImV4cCI6MTcwMzk4NDQwMCwiaXNzIjoiYXBpLmV4YW1wbGUuY29tIn0.signature",
  "expires_at": "2025-12-31T13:00:00Z",
  "expires_in": 3600
}
```

### Error
```json
{
  "success": false,
  "error": {
    "code": "TOKEN_GENERATION_FAILED",
    "message": "Failed to generate JWT token"
  }
}
```

---

## Standard Claims

**Required:**
- `sub` (subject): User ID or identifier
- `iat` (issued at): Current timestamp
- `exp` (expiration): iat + expiry
- `iss` (issuer): API/service identifier

**Optional:**
- `username`: User's username
- `role`: User's role (user, admin, etc.)
- `email`: User's email
- `jti` (JWT ID): Unique token identifier
- Custom claims as needed

---

## Token Structure

**Header:**
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**Payload:**
```json
{
  "sub": "550e8400-e29b-41d4-a716-446655440000",
  "username": "john_doe",
  "role": "user",
  "iat": 1703980800,
  "exp": 1703984400,
  "iss": "api.example.com"
}
```

**Encoded Format:** `{base64(header)}.{base64(payload)}.{signature}`

---

## Configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| algorithm | HS256 | Signing algorithm |
| issuer | "api" | Token issuer identifier |
| default_expiry | 3600 | Default 1 hour (in seconds) |

**Algorithm Options:**
- **HS256** (HMAC SHA256): Symmetric key, simpler, good for single-server
- **RS256** (RSA SHA256): Asymmetric keys, better for microservices

---

## Examples

### Example 1: Generate Token for User Login

**Input:**
```json
{
  "subject": "550e8400-e29b-41d4-a716-446655440000",
  "payload": {
    "username": "john_doe",
    "role": "user",
    "email": "john@example.com"
  },
  "expiry": 3600,
  "algorithm": "HS256"
}
```

**Output:**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI1NTBlODQwMC1lMjliLTQxZDQtYTcxNi00NDY2NTU0NDAwMDAiLCJ1c2VybmFtZSI6ImpvaG5fZG9lIiwicm9sZSI6InVzZXIiLCJlbWFpbCI6ImpvaG5AZXhhbXBsZS5jb20iLCJpYXQiOjE3MDM5ODA4MDAsImV4cCI6MTcwMzk4NDQwMCwiaXNzIjoiYXBpLmV4YW1wbGUuY29tIn0.HsLXGqYXlLvV0JKLdDLZQBQGZBDGZQBQGZBDGZQBQGZ",
  "expires_at": "2025-12-31T13:00:00Z",
  "expires_in": 3600
}
```

### Example 2: Short-Lived Token

**Input:**
```json
{
  "subject": "admin-user",
  "payload": { "role": "admin" },
  "expiry": 300,
  "algorithm": "HS256"
}
```

**Output:**
```json
{
  "success": true,
  "token": "eyJhbGc...",
  "expires_at": "2025-12-31T12:05:00Z",
  "expires_in": 300
}
```

### Example 3: Agent Integration

**Agent:** Auth Sub-Agent
**Context:** User login flow

**Usage:**
1. User successfully authenticates (credentials validated)
2. Extract user data (user_id, username, role)
3. Apply `generate-jwt` skill:
   - subject: user_id
   - payload: { username, role }
   - expiry: 3600 (1 hour)
4. Return token to client
5. Client stores token (localStorage/cookie)
6. Client includes in subsequent requests: `Authorization: Bearer {token}`

---

## Security Considerations

**Secret Key Management:**
- Store JWT_SECRET in environment variables
- Use strong, random secrets (minimum 32 characters for HS256)
- Rotate secrets periodically (e.g., every 90 days)
- Use different secrets for different environments

**Token Expiry:**
- Shorter expiry = more secure (recommended: 1 hour)
- Balance security vs user experience
- Use refresh tokens for longer sessions
- Force re-authentication for sensitive operations

**Algorithm Selection:**
- **HS256**: Shared secret, simpler, suitable for monolithic apps
- **RS256**: Public/private key, better for distributed systems, allows public verification

**Claims Security:**
- Don't include sensitive data (passwords, credit cards, SSN)
- Keep payload small (included in every request)
- Use standard claims for interoperability

---

## Token Verification (Companion Process)

When token is received, verify by:
1. Check signature is valid
2. Check token hasn't expired (exp > now)
3. Check issuer matches expected value
4. Extract and use claims

**Note:** Token verification is typically handled by authentication middleware, not this skill.

---

## Implementation Notes

**Libraries:**
- Node.js: `jsonwebtoken`
- Python: `PyJWT`
- Java: `java-jwt`
- Go: `golang-jwt`

**Performance:**
- Token generation: ~10ms for HS256, ~20ms for RS256
- No database calls needed
- Stateless (tokens are self-contained)

**Best Practices:**
- Always use HTTPS to transmit tokens
- Store tokens securely on client (httpOnly cookies recommended)
- Implement token blacklist for logout if needed
- Include `jti` claim for token revocation capabilities

---

## Testing

### Unit Tests Required
- [ ] Valid input generates proper JWT format
- [ ] Token includes all required claims (sub, iat, exp, iss)
- [ ] Expiry is correctly calculated (iat + expiry = exp)
- [ ] Token signature is valid and verifiable
- [ ] Same input produces different tokens (different iat)
- [ ] Algorithm is correctly set in header

### Test Cases

**Test 1: Generate Valid Token**
```
Input: { subject: "user-123", payload: { role: "user" }, expiry: 3600 }
Expected: Token starts with "eyJ", has 3 parts separated by dots
```

**Test 2: Verify Expiry**
```
Input: { subject: "user-123", expiry: 3600 }
Expected: exp claim = iat + 3600
```

**Test 3: Verify Claims**
```
Input: { subject: "user-123", payload: { username: "john", role: "user" } }
Expected: Decoded token contains sub, username, role, iat, exp, iss
```

---

## Changelog

### Version 1.0.0 (2025-12-31)
- Initial skill definition
- HS256 and RS256 algorithm support
- Standard JWT claims (sub, iat, exp, iss)
- Configurable expiry

---

**End of Skill Definition**
