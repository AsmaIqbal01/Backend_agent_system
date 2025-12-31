# Skill: validate-email

**Purpose:** Validate email addresses against RFC 5322 standard format
**Category:** Validation
**Version:** 1.0.0
**Status:** Active
**Used By:** API Sub-Agent, Database Sub-Agent
**Created:** 2025-12-31

---

## When to Use

Apply this skill when:
- Validating user registration input (email field)
- Validating profile update data (email changes)
- Validating any form input that accepts email addresses
- Before storing email in database
- Before sending emails to addresses

---

## How to Apply

1. Receive email string as input
2. Normalize email (trim whitespace, convert to lowercase)
3. Validate format against RFC 5322 regex
4. Check for common invalid patterns (e.g., multiple @, missing domain)
5. Return validation result with specific error if invalid

**Prerequisites:**
- Email must be a string
- No preprocessing required (skill handles normalization)

---

## Inputs

### Required
| Parameter | Type | Description | Validation | Example |
|-----------|------|-------------|------------|---------|
| email | string | Email address to validate | Non-empty string | "user@example.com" |

### Optional
| Parameter | Type | Default | Description | Example |
|-----------|------|---------|-------------|---------|
| allow_plus | boolean | true | Allow + in local part | false |
| max_length | number | 255 | Maximum email length | 320 |

---

## Outputs

### Success (Valid Email)
```json
{
  "success": true,
  "valid": true,
  "normalized": "user@example.com",
  "parts": {
    "local": "user",
    "domain": "example.com"
  }
}
```

### Success (Invalid Email)
```json
{
  "success": true,
  "valid": false,
  "error": {
    "code": "INVALID_FORMAT",
    "message": "Email format is invalid",
    "reason": "Missing @ symbol"
  }
}
```

### Error (Processing Failed)
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Unable to validate email"
  }
}
```

---

## Validation Rules

**Format Requirements:**
- Must contain exactly one @ symbol
- Local part (before @): 1-64 characters
- Domain part (after @): 1-255 characters
- Total length: max 255 characters (or configured max_length)
- Allowed characters in local: alphanumeric, . _ % + -
- Allowed characters in domain: alphanumeric, . -
- Domain must contain at least one dot
- No consecutive dots
- Cannot start/end with dot or hyphen

**RFC 5322 Pattern:**
```
^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$
```

---

## Reusability

**Used By:**
- API Sub-Agent for endpoint input validation
- Database Sub-Agent for column value validation
- Auth Sub-Agent for user identification

**Composability:**
- Often used before: `hash-password` (during registration)
- Often used with: `endpoint-validation` (as part of request validation)
- Can be chained: `validate-email` → `check-email-uniqueness` → `create-user`

**Stateless:**
- No side effects
- Same email always produces same validation result
- No dependencies on external services

---

## Examples

### Example 1: Valid Email

**Input:**
```json
{
  "email": "  john.doe+test@example.com  "
}
```

**Process:**
1. Trim whitespace: "john.doe+test@example.com"
2. Convert to lowercase: "john.doe+test@example.com"
3. Check format: ✓ Valid
4. Extract parts: local="john.doe+test", domain="example.com"

**Output:**
```json
{
  "success": true,
  "valid": true,
  "normalized": "john.doe+test@example.com",
  "parts": {
    "local": "john.doe+test",
    "domain": "example.com"
  }
}
```

### Example 2: Invalid Email (Missing @)

**Input:**
```json
{
  "email": "userexample.com"
}
```

**Output:**
```json
{
  "success": true,
  "valid": false,
  "error": {
    "code": "INVALID_FORMAT",
    "message": "Email format is invalid",
    "reason": "Missing @ symbol"
  }
}
```

### Example 3: Invalid Email (Too Long)

**Input:**
```json
{
  "email": "very.long.email.address.that.exceeds.maximum.length@example.com...",
  "max_length": 255
}
```

**Output:**
```json
{
  "success": true,
  "valid": false,
  "error": {
    "code": "INVALID_LENGTH",
    "message": "Email exceeds maximum length",
    "reason": "Email is 280 characters (max: 255)"
  }
}
```

### Example 4: Agent Integration (API Sub-Agent)

**Agent:** API Sub-Agent
**Context:** Validating user registration request
**Usage:**
```
1. API Sub-Agent receives POST /users/register
2. Extract email from request body
3. Apply validate-email skill
4. If valid:
   - Proceed to check email uniqueness
   - Continue with user creation
5. If invalid:
   - Return 422 Unprocessable Entity
   - Include validation error details
```

---

## Configuration

### Parameters
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| allow_plus | boolean | true | Allow + character in local part (for email aliases) |
| allow_subdomain | boolean | true | Allow subdomains (e.g., user@mail.example.com) |
| max_length | number | 255 | Maximum total email length |
| require_tld | boolean | true | Require top-level domain (.com, .org, etc.) |

---

## Testing

### Unit Tests Required
- [ ] Valid email passes validation
- [ ] Invalid email (no @) fails with correct error
- [ ] Invalid email (multiple @) fails
- [ ] Email with + character validates correctly
- [ ] Email is normalized (trimmed, lowercased)
- [ ] Email exceeding max length fails
- [ ] Empty string fails validation
- [ ] Email with special characters validates per RFC 5322

### Test Cases

**Test 1: Valid Standard Email**
```
Input: { email: "user@example.com" }
Expected: { success: true, valid: true, normalized: "user@example.com" }
```

**Test 2: Valid with Plus Sign**
```
Input: { email: "user+tag@example.com" }
Expected: { success: true, valid: true }
```

**Test 3: Valid with Subdomain**
```
Input: { email: "user@mail.example.com" }
Expected: { success: true, valid: true }
```

**Test 4: Invalid - No @**
```
Input: { email: "userexample.com" }
Expected: { success: true, valid: false, error: { reason: "Missing @ symbol" } }
```

**Test 5: Invalid - Multiple @**
```
Input: { email: "user@@example.com" }
Expected: { success: true, valid: false }
```

**Test 6: Normalization**
```
Input: { email: "  User@EXAMPLE.com  " }
Expected: { success: true, valid: true, normalized: "user@example.com" }
```

---

## Implementation Notes

### For Implementers:

**Recommended Approach:**
- Use well-tested email validation library (e.g., validator.js, email-validator)
- Don't implement regex from scratch (easy to get wrong)
- Always normalize before validation
- Be permissive (allow most valid emails) but reject obviously invalid ones

**Performance:**
- Typical validation time: < 1ms
- Regex compilation should be cached
- No network calls required (format validation only, not existence check)

**Security:**
- Validate format only, not email existence (avoid security issues)
- Sanitize email before using in queries (prevent SQL injection)
- Don't reveal whether email exists in system (privacy/security)

---

## Changelog

### Version 1.0.0 (2025-12-31)
- Initial skill definition
- RFC 5322 validation rules
- Configurable parameters
- Comprehensive test cases

---

**End of Skill Definition**
