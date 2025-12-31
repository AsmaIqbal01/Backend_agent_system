# Skill: test-case-generation

**Purpose:** Generate comprehensive test cases for backend systems
**Category:** Testing
**Version:** 1.0.0
**Status:** Active
**Used By:** Testing Agent
**Created:** 2025-12-31

---

## When to Use

- Creating test plans for new features
- Defining test coverage for API endpoints
- Planning integration tests
- Designing contract tests
- Covering edge cases and failure scenarios

---

## How to Apply

1. Analyze feature specification or API contract
2. Identify test scenarios (happy path, edge cases, failures)
3. Define test types (unit, integration, contract, e2e)
4. Specify expected inputs and outputs
5. Document assertions and validation criteria
6. Plan test data and mocks

---

## Inputs

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| feature_spec | object | Feature or endpoint specification | { "endpoint": "/users", "method": "POST" } |
| test_types | array | Types of tests to generate | ["unit", "integration", "contract"] |
| coverage_level | string | Coverage thoroughness | "basic", "comprehensive", "exhaustive" |

---

## Outputs

```json
{
  "success": true,
  "test_plan": {
    "feature": "User Registration",
    "coverage_summary": {
      "total_test_cases": 15,
      "unit_tests": 5,
      "integration_tests": 6,
      "contract_tests": 4
    },
    "test_cases": {
      "unit_tests": [
        {
          "id": "UT-001",
          "name": "Email validation rejects invalid format",
          "type": "unit",
          "target": "validateEmail function",
          "input": { "email": "invalid-email" },
          "expected_output": { "valid": false, "error": "Invalid email format" },
          "assertions": [
            "Result.valid === false",
            "Result.error is defined"
          ]
        },
        {
          "id": "UT-002",
          "name": "Password hashing produces different hashes for same password",
          "type": "unit",
          "target": "hashPassword function",
          "input": { "password": "SecurePass123" },
          "assertions": [
            "Hash1 !== Hash2 (different salts)",
            "Hash length === 60 characters"
          ]
        }
      ],
      "integration_tests": [
        {
          "id": "IT-001",
          "name": "User registration creates user and returns JWT",
          "type": "integration",
          "target": "POST /api/v1/users/register",
          "setup": "Clean database",
          "input": {
            "username": "testuser",
            "email": "test@example.com",
            "password": "SecurePass123"
          },
          "expected_status": 201,
          "expected_response": {
            "success": true,
            "data": {
              "user_id": "<uuid>",
              "username": "testuser",
              "token": "<jwt>"
            }
          },
          "assertions": [
            "Status === 201",
            "Response.success === true",
            "Response.data.user_id is UUID",
            "Response.data.token is valid JWT",
            "Database contains user record",
            "Password is hashed (not plaintext)"
          ],
          "teardown": "Delete test user"
        },
        {
          "id": "IT-002",
          "name": "Registration rejects duplicate email",
          "type": "integration",
          "target": "POST /api/v1/users/register",
          "setup": "Create user with email test@example.com",
          "input": {
            "username": "testuser2",
            "email": "test@example.com",
            "password": "SecurePass123"
          },
          "expected_status": 409,
          "expected_response": {
            "success": false,
            "error": {
              "code": "EMAIL_ALREADY_EXISTS",
              "message": "Email already registered"
            }
          },
          "assertions": [
            "Status === 409",
            "Error.code === 'EMAIL_ALREADY_EXISTS'"
          ]
        }
      ],
      "contract_tests": [
        {
          "id": "CT-001",
          "name": "Registration endpoint contract validation",
          "type": "contract",
          "target": "POST /api/v1/users/register",
          "contract": {
            "request": {
              "method": "POST",
              "headers": {
                "Content-Type": "application/json"
              },
              "body": {
                "username": "string",
                "email": "string",
                "password": "string"
              }
            },
            "response_success": {
              "status": 201,
              "headers": {
                "Content-Type": "application/json"
              },
              "body": {
                "success": true,
                "data": {
                  "user_id": "string (uuid)",
                  "username": "string",
                  "email": "string",
                  "token": "string (jwt)"
                }
              }
            },
            "response_validation_error": {
              "status": 422,
              "body": {
                "success": false,
                "error": {
                  "code": "VALIDATION_ERROR",
                  "message": "string",
                  "details": "object"
                }
              }
            }
          },
          "assertions": [
            "Contract matches OpenAPI specification",
            "All required fields present",
            "Field types match schema"
          ]
        }
      ],
      "edge_cases": [
        {
          "id": "EC-001",
          "name": "Registration with maximum length inputs",
          "scenario": "Username 50 chars, password 100 chars",
          "expected": "Success (within limits)"
        },
        {
          "id": "EC-002",
          "name": "Registration with minimum length inputs",
          "scenario": "Username 3 chars, password 8 chars",
          "expected": "Success (meets requirements)"
        },
        {
          "id": "EC-003",
          "name": "Registration with special characters in username",
          "scenario": "Username contains @, #, $",
          "expected": "Validation error (pattern mismatch)"
        }
      ],
      "failure_scenarios": [
        {
          "id": "FS-001",
          "name": "Database connection failure during registration",
          "scenario": "Database unavailable",
          "expected": "500 Internal Server Error, proper error logging"
        },
        {
          "id": "FS-002",
          "name": "Email service failure after user creation",
          "scenario": "User created but welcome email fails",
          "expected": "User created successfully, email failure logged"
        }
      ]
    }
  }
}
```

---

## Test Types

### Unit Tests
- Test individual functions in isolation
- Mock external dependencies
- Fast execution (< 100ms per test)
- Focus on business logic

### Integration Tests
- Test API endpoints end-to-end
- Use test database
- Verify database operations
- Check complete workflows

### Contract Tests
- Validate API contracts
- Ensure request/response schemas match
- Check OpenAPI specification compliance
- Verify field types and formats

### End-to-End Tests
- Test complete user flows
- Simulate real user scenarios
- Include multiple API calls
- Verify system behavior

---

## Coverage Guidelines

### Basic Coverage
- Happy path tests
- Primary validation rules
- Success scenarios

### Comprehensive Coverage
- Happy path + edge cases
- All validation rules
- Success + error scenarios
- Boundary conditions

### Exhaustive Coverage
- All scenarios above
- Failure scenarios (database errors, timeouts)
- Race conditions
- Concurrent requests
- Performance degradation

---

## Examples

### Example 1: User Login Endpoint Tests

**Input:**
```json
{
  "feature_spec": {
    "endpoint": "/api/v1/users/login",
    "method": "POST",
    "inputs": {
      "email": "string",
      "password": "string"
    }
  },
  "test_types": ["unit", "integration"],
  "coverage_level": "comprehensive"
}
```

**Output:**
```json
{
  "test_plan": {
    "feature": "User Login",
    "test_cases": {
      "unit_tests": [
        {
          "name": "Password comparison returns true for valid credentials",
          "target": "comparePassword function"
        },
        {
          "name": "JWT generation includes correct claims",
          "target": "generateJWT function"
        }
      ],
      "integration_tests": [
        {
          "name": "Valid credentials return 200 with JWT token",
          "input": { "email": "test@example.com", "password": "correct" },
          "expected_status": 200
        },
        {
          "name": "Invalid password returns 401 unauthorized",
          "input": { "email": "test@example.com", "password": "wrong" },
          "expected_status": 401
        },
        {
          "name": "Nonexistent email returns 401 unauthorized",
          "input": { "email": "nonexistent@example.com", "password": "any" },
          "expected_status": 401
        },
        {
          "name": "Rate limit exceeded returns 429",
          "scenario": "6 login attempts within 1 minute",
          "expected_status": 429
        }
      ]
    }
  }
}
```

---

## Best Practices

### DO:
✓ Test happy path first
✓ Cover all validation rules
✓ Test boundary conditions
✓ Include failure scenarios
✓ Use descriptive test names
✓ Keep tests independent
✓ Clean up test data (teardown)
✓ Mock external services

### DON'T:
✗ Test implementation details
✗ Write flaky tests
✗ Leave test data in database
✗ Skip edge cases
✗ Test multiple things in one test
✗ Use production data
✗ Hardcode test values

---

## Test Data Guidelines

### Test Users
```json
{
  "valid_user": {
    "username": "testuser",
    "email": "test@example.com",
    "password": "SecurePass123"
  },
  "invalid_email": {
    "username": "testuser",
    "email": "invalid-email",
    "password": "SecurePass123"
  },
  "weak_password": {
    "username": "testuser",
    "email": "test@example.com",
    "password": "weak"
  }
}
```

---

## Testing Checklist

- [ ] Happy path covered
- [ ] All validation rules tested
- [ ] Edge cases identified
- [ ] Failure scenarios tested
- [ ] Error responses validated
- [ ] Database operations verified
- [ ] Authentication tested
- [ ] Authorization tested
- [ ] Rate limiting tested
- [ ] Performance acceptable

---

## Changelog

### Version 1.0.0 (2025-12-31)
- Initial skill definition
- Unit, integration, and contract test generation
- Edge cases and failure scenarios
- Test data guidelines

---

**End of Skill Definition**
