# Skill: error-standardization

**Purpose:** Standardize error codes, formats, and responses across backend systems
**Category:** Error Handling
**Version:** 1.0.0
**Status:** Active
**Used By:** Error Handling Agent
**Created:** 2025-12-31

---

## When to Use

- Designing error response formats for APIs
- Defining error code standards
- Creating consistent error messages
- Planning error logging strategies
- Standardizing client-facing error responses

---

## How to Apply

1. Define error categories (validation, authentication, authorization, server, etc.)
2. Assign error code ranges to each category
3. Specify error response format (JSON structure)
4. Define error severity levels
5. Plan error message guidelines (user-friendly vs technical)
6. Specify logging requirements for each error type

---

## Inputs

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| error_types | array | List of error scenarios | ["validation_failed", "unauthorized", "not_found"] |
| response_format | string | Desired response format | "json", "xml" |
| include_stack_trace | boolean | Include stack traces in development | true |

---

## Outputs

```json
{
  "success": true,
  "error_standard": {
    "format": {
      "success": false,
      "error": {
        "code": "ERROR_CODE",
        "message": "Human-readable message",
        "details": {}
      }
    },
    "categories": {
      "validation": {
        "code_range": "4000-4099",
        "http_status": 422,
        "examples": [
          {
            "code": "VALIDATION_ERROR",
            "message": "Request validation failed",
            "details": {
              "errors": [
                {
                  "field": "email",
                  "message": "Email format is invalid"
                }
              ]
            }
          }
        ]
      },
      "authentication": {
        "code_range": "4100-4199",
        "http_status": 401,
        "examples": [
          {
            "code": "INVALID_CREDENTIALS",
            "message": "Invalid username or password"
          },
          {
            "code": "TOKEN_EXPIRED",
            "message": "Authentication token has expired"
          }
        ]
      },
      "authorization": {
        "code_range": "4300-4399",
        "http_status": 403,
        "examples": [
          {
            "code": "INSUFFICIENT_PERMISSIONS",
            "message": "You do not have permission to perform this action"
          }
        ]
      },
      "not_found": {
        "code_range": "4400-4499",
        "http_status": 404,
        "examples": [
          {
            "code": "RESOURCE_NOT_FOUND",
            "message": "The requested resource was not found"
          }
        ]
      },
      "server_error": {
        "code_range": "5000-5999",
        "http_status": 500,
        "examples": [
          {
            "code": "INTERNAL_SERVER_ERROR",
            "message": "An unexpected error occurred"
          }
        ]
      }
    },
    "logging": {
      "validation_errors": "info",
      "authentication_errors": "warn",
      "authorization_errors": "warn",
      "server_errors": "error"
    }
  }
}
```

---

## Error Code Standards

### Code Format
```
ERROR_CATEGORY_SPECIFIC_NAME
Examples: VALIDATION_ERROR, INVALID_CREDENTIALS, RESOURCE_NOT_FOUND
```

### HTTP Status Code Mapping
```
400 - Bad Request (malformed request)
401 - Unauthorized (authentication failed)
403 - Forbidden (authorization failed)
404 - Not Found (resource doesn't exist)
422 - Unprocessable Entity (validation failed)
429 - Too Many Requests (rate limit exceeded)
500 - Internal Server Error (unexpected errors)
503 - Service Unavailable (maintenance, overload)
```

---

## Error Response Format

### Standard Format
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "User-friendly error message",
    "details": {}
  }
}
```

### Validation Error Format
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
          "message": "Email must be a valid email address"
        }
      ]
    }
  }
}
```

---

## Examples

### Example 1: API Error Standards

**Input:**
```json
{
  "error_types": [
    "validation",
    "authentication",
    "authorization",
    "not_found",
    "server_error"
  ],
  "response_format": "json"
}
```

**Output:**
Complete error standardization with codes, formats, and logging levels (see Outputs section above)

---

## Best Practices

### DO:
✓ Use consistent error code naming (UPPERCASE_SNAKE_CASE)
✓ Provide user-friendly error messages
✓ Include field-level details for validation errors
✓ Map errors to appropriate HTTP status codes
✓ Log all errors with appropriate severity
✓ Sanitize error messages (no sensitive data)

### DON'T:
✗ Expose internal system details in errors
✗ Include stack traces in production responses
✗ Use generic error messages ("Error occurred")
✗ Return different error formats across endpoints
✗ Leak database query errors to clients
✗ Include sensitive data in error details

---

## Testing

- [ ] All error types return standardized format
- [ ] HTTP status codes match error categories
- [ ] Validation errors include field-level details
- [ ] Error messages are user-friendly
- [ ] No sensitive data in error responses
- [ ] Error logging captures all necessary context
- [ ] Stack traces only in development environment

---

## Changelog

### Version 1.0.0 (2025-12-31)
- Initial skill definition
- Error categories and code ranges
- Standard response formats
- Logging guidelines

---

**End of Skill Definition**
