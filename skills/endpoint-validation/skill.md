# Skill: endpoint-validation

**Purpose:** Define comprehensive input validation rules for API endpoints
**Category:** Validation
**Version:** 1.0.0
**Status:** Active
**Used By:** API Sub-Agent
**Created:** 2025-12-31

---

## When to Use

- Designing new API endpoints
- Defining request body validation
- Specifying query parameter validation
- Validating path parameters
- Ensuring data quality at API boundary

---

## How to Apply

1. Receive endpoint specification with inputs
2. Identify all input sources (body, query, path, headers)
3. Define validation rules for each input
4. Specify error messages for each validation failure
5. Document validation order and short-circuit behavior

---

## Inputs

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| endpoint_spec | object | Endpoint definition with inputs | { "method": "POST", "path": "/users", "inputs": [...] } |
| validation_strategy | string | Fail-fast or collect-all-errors | "collect-all" |

---

## Outputs

```json
{
  "success": true,
  "validation_rules": {
    "body": {
      "username": {
        "type": "string",
        "required": true,
        "min_length": 3,
        "max_length": 50,
        "pattern": "^[a-zA-Z0-9_]+$",
        "error_messages": {
          "required": "Username is required",
          "min_length": "Username must be at least 3 characters",
          "max_length": "Username cannot exceed 50 characters",
          "pattern": "Username can only contain letters, numbers, and underscores"
        }
      },
      "email": {
        "type": "string",
        "required": true,
        "format": "email",
        "max_length": 255,
        "error_messages": {
          "required": "Email is required",
          "format": "Email must be a valid email address",
          "max_length": "Email cannot exceed 255 characters"
        }
      }
    },
    "query": {
      "page": {
        "type": "integer",
        "required": false,
        "default": 1,
        "min": 1,
        "max": 1000,
        "error_messages": {
          "type": "Page must be an integer",
          "min": "Page must be at least 1",
          "max": "Page cannot exceed 1000"
        }
      }
    }
  },
  "validation_strategy": "collect-all",
  "validation_order": ["type", "required", "format", "length", "range", "pattern"]
}
```

---

## Validation Types

### 1. Type Validation
Ensure correct data type
```
- string
- number (integer, float)
- boolean
- array
- object
- date
```

### 2. Required Validation
Field must be present and non-null
```
required: true | false
```

### 3. Format Validation
Specific format patterns
```
- email: RFC 5322 format
- url: Valid URL
- uuid: Valid UUID
- date: ISO 8601 date
- phone: E.164 phone format
```

### 4. Length Validation
String or array length constraints
```
- min_length: Minimum length
- max_length: Maximum length
- exact_length: Exact length required
```

### 5. Range Validation
Numeric value constraints
```
- min: Minimum value (inclusive)
- max: Maximum value (inclusive)
- exclusive_min: Minimum value (exclusive)
- exclusive_max: Maximum value (exclusive)
```

### 6. Pattern Validation
Regular expression matching
```
pattern: "^[a-zA-Z0-9_]+$"
```

### 7. Enum Validation
Value must be in allowed set
```
enum: ["user", "admin", "guest"]
```

### 8. Custom Validation
Business logic validation
```
custom: "password_strength"
custom: "unique_email"
```

---

## Examples

### Example 1: User Registration Endpoint

**Input:**
```json
{
  "endpoint_spec": {
    "method": "POST",
    "path": "/api/v1/users/register",
    "inputs": {
      "body": {
        "username": { "type": "string" },
        "email": { "type": "string" },
        "password": { "type": "string" },
        "age": { "type": "integer" }
      }
    }
  },
  "validation_strategy": "collect-all"
}
```

**Output:**
```json
{
  "success": true,
  "validation_rules": {
    "body": {
      "username": {
        "type": "string",
        "required": true,
        "min_length": 3,
        "max_length": 50,
        "pattern": "^[a-zA-Z0-9_]+$",
        "error_messages": {
          "required": "Username is required",
          "min_length": "Username must be at least 3 characters",
          "max_length": "Username cannot exceed 50 characters",
          "pattern": "Username can only contain alphanumeric characters and underscores"
        }
      },
      "email": {
        "type": "string",
        "required": true,
        "format": "email",
        "max_length": 255,
        "transform": "lowercase",
        "error_messages": {
          "required": "Email is required",
          "format": "Email must be a valid email address"
        }
      },
      "password": {
        "type": "string",
        "required": true,
        "min_length": 8,
        "max_length": 100,
        "custom_validators": ["password_strength"],
        "error_messages": {
          "required": "Password is required",
          "min_length": "Password must be at least 8 characters",
          "password_strength": "Password must contain at least 1 uppercase letter and 1 number"
        }
      },
      "age": {
        "type": "integer",
        "required": false,
        "min": 13,
        "max": 120,
        "error_messages": {
          "type": "Age must be a number",
          "min": "Must be at least 13 years old",
          "max": "Age must be less than 120"
        }
      }
    }
  },
  "validation_strategy": "collect-all",
  "error_response_format": {
    "success": false,
    "error": {
      "code": "VALIDATION_ERROR",
      "message": "Request validation failed",
      "details": {
        "errors": [
          { "field": "username", "value": "ab", "constraint": "Must be at least 3 characters" }
        ]
      }
    }
  }
}
```

### Example 2: Query Parameter Validation

**Input:**
```json
{
  "endpoint_spec": {
    "method": "GET",
    "path": "/api/v1/users",
    "inputs": {
      "query": {
        "page": { "type": "integer" },
        "limit": { "type": "integer" },
        "role": { "type": "string" },
        "sort": { "type": "string" }
      }
    }
  }
}
```

**Output:**
```json
{
  "success": true,
  "validation_rules": {
    "query": {
      "page": {
        "type": "integer",
        "required": false,
        "default": 1,
        "min": 1,
        "max": 1000
      },
      "limit": {
        "type": "integer",
        "required": false,
        "default": 20,
        "min": 1,
        "max": 100
      },
      "role": {
        "type": "string",
        "required": false,
        "enum": ["user", "admin", "guest"],
        "error_messages": {
          "enum": "Role must be one of: user, admin, guest"
        }
      },
      "sort": {
        "type": "string",
        "required": false,
        "default": "created_at",
        "enum": ["created_at", "username", "email"],
        "error_messages": {
          "enum": "Sort must be one of: created_at, username, email"
        }
      }
    }
  }
}
```

---

## Validation Strategies

### Fail-Fast
Stop at first validation error
```
Pros: Faster, less processing
Cons: User only sees one error at a time
Use when: Performance is critical
```

### Collect-All-Errors
Collect all validation errors before returning
```
Pros: Better UX, user sees all errors at once
Cons: Slightly slower, more processing
Use when: User experience is priority (recommended for most APIs)
```

---

## Error Response Format

**Single Error (Fail-Fast):**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Username is required",
    "details": {
      "field": "username",
      "constraint": "required"
    }
  }
}
```

**Multiple Errors (Collect-All):**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": {
      "errors": [
        { "field": "username", "value": "ab", "constraint": "Must be at least 3 characters" },
        { "field": "email", "value": "invalid", "constraint": "Must be valid email format" }
      ]
    }
  }
}
```

---

## Best Practices

### DO:
✓ Validate at API boundary (don't trust client)
✓ Provide clear, actionable error messages
✓ Sanitize inputs (trim whitespace, normalize case)
✓ Use collect-all strategy for better UX
✓ Validate types before other rules
✓ Return 422 for validation errors
✓ Include the invalid value in error (if not sensitive)

### DON'T:
✗ Perform expensive validation (database lookups) in basic validation
✗ Expose internal system details in error messages
✗ Return different errors for security reasons (e.g., "email exists" vs "email invalid")
✗ Skip validation assuming client validates
✗ Use vague error messages ("Invalid input")
✗ Validate business logic here (use service layer)

---

## Testing

- [ ] Required fields when missing return appropriate error
- [ ] Type mismatches return type error
- [ ] Length constraints enforced
- [ ] Pattern validation works correctly
- [ ] Enum validation rejects invalid values
- [ ] Multiple errors collected when using collect-all strategy
- [ ] Default values applied correctly

---

## Implementation Notes

**Libraries:**
- Node.js: `joi`, `yup`, `ajv`, `express-validator`
- Python: `pydantic`, `marshmallow`, `cerberus`
- Java: `javax.validation`, `Hibernate Validator`
- Go: `validator/v10`

**Performance:**
- Validation should complete in < 10ms
- Cache compiled schemas/patterns
- Validate in order: type → required → format → constraints

---

## Changelog

### Version 1.0.0 (2025-12-31)
- Initial skill definition
- Common validation types
- Validation strategies
- Error response formats

---

**End of Skill Definition**
