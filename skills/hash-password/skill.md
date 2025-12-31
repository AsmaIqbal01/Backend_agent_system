# Skill: hash-password

**Purpose:** Hash passwords using bcrypt algorithm with configurable cost factor
**Category:** Security
**Version:** 1.0.0
**Status:** Active
**Used By:** Auth Sub-Agent, API Sub-Agent
**Created:** 2025-12-31

---

## When to Use

- Creating new user accounts (hash plaintext password before storage)
- Changing user passwords
- Implementing password reset functionality
- ANY operation that stores passwords in database

**CRITICAL: Never store plaintext passwords**

---

## How to Apply

1. Receive plaintext password
2. Validate password strength (optional but recommended)
3. Generate salt (bcrypt handles automatically)
4. Hash password with specified cost factor
5. Return hash for database storage

---

## Inputs

| Parameter | Type | Description | Default | Example |
|-----------|------|-------------|---------|---------|
| password | string | Plaintext password to hash | Required | "SecurePass123" |
| cost_factor | number | Bcrypt cost (higher = slower, more secure) | 12 | 12 |

---

## Outputs

### Success
```json
{
  "success": true,
  "hash": "$2b$12$hashed_password_string_here",
  "cost_factor": 12,
  "algorithm": "bcrypt"
}
```

### Error
```json
{
  "success": false,
  "error": {
    "code": "HASH_FAILED",
    "message": "Failed to hash password"
  }
}
```

---

## Configuration

**Cost Factor Guidelines:**
- **10**: Fast, lower security (development)
- **12**: Recommended (production) - ~150ms
- **14**: High security - ~600ms
- **16**: Very high security - ~2.5s

**Trade-off:** Higher cost = better security but slower hashing

---

## Examples

### Example 1: Hash Password for New User

**Input:**
```json
{
  "password": "MySecurePassword123!",
  "cost_factor": 12
}
```

**Output:**
```json
{
  "success": true,
  "hash": "$2b$12$EixZaYVK1fsbw1ZfbX3OXePaWxn96p36WQoeG6Lruj3vjPGga31lW",
  "cost_factor": 12,
  "algorithm": "bcrypt"
}
```

### Example 2: Agent Integration

**Agent:** Auth Sub-Agent
**Context:** User registration flow
**Usage:**
1. Receive registration request with plaintext password
2. Validate password strength
3. Apply `hash-password` skill with cost_factor=12
4. Store returned hash in database (password_hash column)
5. **Never** store the plaintext password

---

## Implementation Notes

**Bcrypt Characteristics:**
- Automatically generates salt (no need to manage separately)
- Cost factor = 2^cost iterations
- Hash output includes algorithm, cost, salt, and hash
- Same password produces different hashes (due to random salt)

**Performance:**
- Cost 12: ~150ms (recommended)
- Use async/non-blocking implementation
- Run in worker thread for Node.js to avoid blocking

**Security:**
- Always use bcrypt or argon2id (NOT MD5, SHA1, or plain SHA256)
- Never reduce cost factor below 10
- Store hash as VARCHAR(255) in database

---

## Testing

- [ ] Valid password produces hash starting with $2b$
- [ ] Cost factor is embedded in hash
- [ ] Same password produces different hashes (different salts)
- [ ] Hashing completes within expected time
- [ ] Empty password fails gracefully

---

## Changelog

### Version 1.0.0 (2025-12-31)
- Initial skill definition
- Bcrypt implementation
- Cost factor configuration

---

**End of Skill Definition**
