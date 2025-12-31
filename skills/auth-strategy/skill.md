# Skill: auth-strategy

**Purpose:** Define comprehensive authentication and authorization strategies for backend systems
**Category:** Security
**Version:** 1.0.0
**Status:** Active
**Used By:** Auth Sub-Agent
**Created:** 2025-12-31

---

## When to Use

- Designing authentication system for new application
- Adding authentication to existing endpoints
- Planning authorization rules (who can access what)
- Implementing role-based or resource-based access control
- Securing APIs and microservices

---

## How to Apply

1. Analyze authentication requirements (who needs access)
2. Choose authentication mechanism (JWT, sessions, OAuth)
3. Define user roles and permissions
4. Design authorization rules (role-based, resource-based)
5. Plan token/session management
6. Define security controls (rate limiting, brute force protection)

---

## Inputs

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| requirements | object | Auth requirements | { "user_types": ["customer", "admin"], "sensitive_data": true } |
| endpoints | array | Endpoints to secure | [{ "path": "/api/v1/users", "method": "GET" }] |
| architecture | string | System architecture | "monolith", "microservices", "serverless" |

---

## Outputs

```json
{
  "success": true,
  "auth_strategy": {
    "authentication": {
      "mechanism": "JWT",
      "algorithm": "HS256",
      "token_expiry": "1 hour",
      "refresh_strategy": "re-authenticate",
      "password_requirements": {
        "min_length": 8,
        "require_uppercase": true,
        "require_number": true,
        "require_special": false
      }
    },
    "authorization": {
      "model": "RBAC",
      "roles": ["user", "admin"],
      "permissions": {
        "user": ["read:own_profile", "update:own_profile"],
        "admin": ["read:all_users", "update:all_users", "delete:users"]
      },
      "rules": [
        {
          "resource": "User Profile",
          "action": "read",
          "allowed_roles": ["user", "admin"],
          "condition": "user.id === resource.id OR user.role === 'admin'"
        }
      ]
    },
    "security_controls": {
      "rate_limiting": {
        "login": "5 attempts per minute per IP",
        "registration": "10 attempts per hour per IP"
      },
      "brute_force_protection": {
        "max_failed_attempts": 5,
        "lockout_duration": "15 minutes"
      },
      "session_management": {
        "concurrent_sessions": "single_device",
        "idle_timeout": "30 minutes"
      }
    }
  },
  "implementation_plan": {
    "authentication_flow": [
      "User submits credentials",
      "Validate credentials (hash comparison)",
      "Generate JWT token",
      "Return token to client",
      "Client includes token in subsequent requests"
    ],
    "authorization_flow": [
      "Extract JWT from Authorization header",
      "Verify JWT signature and expiration",
      "Extract user ID and role from token",
      "Check if user role has required permission",
      "Allow or deny request"
    ]
  }
}
```

---

## Authentication Mechanisms

### 1. JWT (JSON Web Tokens)
**When to use:** Stateless APIs, microservices, mobile apps

**Pros:**
- Stateless (no server-side session storage)
- Scalable (no session storage to replicate)
- Self-contained (all data in token)
- Cross-domain support

**Cons:**
- Cannot be revoked easily (until expiry)
- Token size (included in every request)
- Requires secret management

**Configuration:**
```json
{
  "mechanism": "JWT",
  "algorithm": "HS256",
  "secret": "ENV:JWT_SECRET",
  "expiry": "1 hour (3600 seconds)",
  "issuer": "api.example.com",
  "claims": ["sub", "username", "role", "iat", "exp"]
}
```

### 2. Session-Based Authentication
**When to use:** Traditional web apps, server-side rendering

**Pros:**
- Easy to revoke (just delete session)
- Smaller cookie size
- Server has full control

**Cons:**
- Requires session storage (memory, Redis, database)
- Less scalable (session replication needed)
- CSRF protection needed

**Configuration:**
```json
{
  "mechanism": "Session",
  "storage": "Redis",
  "cookie_name": "session_id",
  "expiry": "2 hours",
  "secure": true,
  "httpOnly": true,
  "sameSite": "strict"
}
```

### 3. OAuth 2.0 / OpenID Connect
**When to use:** Third-party authentication, "Login with Google/GitHub"

**Pros:**
- No password management
- Trusted identity providers
- Standard protocol

**Cons:**
- Complex setup
- Dependency on third-party
- User data privacy concerns

**Configuration:**
```json
{
  "mechanism": "OAuth2",
  "providers": ["Google", "GitHub"],
  "scopes": ["profile", "email"],
  "callback_url": "https://api.example.com/auth/callback"
}
```

---

## Authorization Models

### 1. Role-Based Access Control (RBAC)
Users have roles, roles have permissions

**Example:**
```json
{
  "model": "RBAC",
  "roles": {
    "user": {
      "permissions": ["read:own_profile", "update:own_profile"]
    },
    "admin": {
      "permissions": ["read:all_users", "update:all_users", "delete:users", "read:analytics"]
    }
  },
  "rules": {
    "GET /users/:id": ["user (own)", "admin (any)"],
    "PUT /users/:id": ["user (own)", "admin (any)"],
    "DELETE /users/:id": ["admin"],
    "GET /analytics": ["admin"]
  }
}
```

### 2. Attribute-Based Access Control (ABAC)
Access based on attributes (user, resource, environment)

**Example:**
```json
{
  "model": "ABAC",
  "policies": [
    {
      "resource": "Document",
      "action": "read",
      "condition": "user.department === resource.department OR user.role === 'manager'"
    },
    {
      "resource": "Document",
      "action": "delete",
      "condition": "user.id === resource.owner_id OR user.role === 'admin'"
    }
  ]
}
```

### 3. Resource-Based (Ownership)
Access based on resource ownership

**Example:**
```json
{
  "model": "Resource-Based",
  "rules": [
    {
      "resource": "User Profile",
      "action": "update",
      "allowed": "owner OR admin"
    },
    {
      "resource": "Blog Post",
      "action": "edit",
      "allowed": "author OR editor OR admin"
    }
  ]
}
```

---

## Examples

### Example 1: Simple Web Application

**Input:**
```json
{
  "requirements": {
    "user_types": ["customer", "admin"],
    "sensitive_data": false,
    "architecture": "monolith"
  },
  "endpoints": [
    { "path": "/users/:id", "method": "GET" },
    { "path": "/users/:id", "method": "PUT" },
    { "path": "/admin/users", "method": "GET" }
  ]
}
```

**Output:**
```json
{
  "success": true,
  "auth_strategy": {
    "authentication": {
      "mechanism": "JWT",
      "algorithm": "HS256",
      "token_expiry": "1 hour",
      "password_hashing": "bcrypt (cost: 12)"
    },
    "authorization": {
      "model": "RBAC",
      "roles": ["customer", "admin"],
      "permissions": {
        "customer": ["read:own_profile", "update:own_profile"],
        "admin": ["read:all_users", "update:all_users", "read:analytics"]
      }
    },
    "endpoint_protection": {
      "GET /users/:id": {
        "auth_required": true,
        "roles_allowed": ["customer (own)", "admin (any)"],
        "authorization_check": "user.id === params.id OR user.role === 'admin'"
      },
      "PUT /users/:id": {
        "auth_required": true,
        "roles_allowed": ["customer (own)", "admin (any)"],
        "authorization_check": "user.id === params.id OR user.role === 'admin'"
      },
      "GET /admin/users": {
        "auth_required": true,
        "roles_allowed": ["admin"],
        "authorization_check": "user.role === 'admin'"
      }
    },
    "security_controls": {
      "rate_limiting": {
        "login": "5 attempts/minute per IP",
        "registration": "10 attempts/hour per IP"
      },
      "brute_force_protection": {
        "max_failed_attempts": 5,
        "lockout_duration": "15 minutes"
      }
    }
  }
}
```

### Example 2: Microservices with OAuth

**Input:**
```json
{
  "requirements": {
    "architecture": "microservices",
    "third_party_auth": true,
    "services": ["api-gateway", "user-service", "order-service"]
  }
}
```

**Output:**
```json
{
  "success": true,
  "auth_strategy": {
    "authentication": {
      "mechanism": "OAuth2 + JWT",
      "oauth_providers": ["Google", "GitHub"],
      "jwt_for_internal": true,
      "algorithm": "RS256",
      "token_expiry": "15 minutes",
      "refresh_token_expiry": "7 days"
    },
    "authorization": {
      "model": "RBAC",
      "centralized_auth_service": true
    },
    "architecture": {
      "api_gateway": {
        "role": "Authentication & initial authorization",
        "validates": "JWT signature and expiration",
        "passes_to_services": "User ID and role in header"
      },
      "services": {
        "user-service": "Validates user.role for admin operations",
        "order-service": "Validates user.id === order.user_id"
      }
    }
  }
}
```

---

## Security Best Practices

### Password Security
- Hash with bcrypt or argon2id (cost factor 12+)
- Min 8 characters, require uppercase + number
- Reject common passwords (top 10,000 list)
- Never store plaintext
- Use HTTPS for transmission

### Token Security
- Sign JWTs with strong secret (min 32 chars)
- Use HTTPS only
- Short expiry times (1 hour recommended)
- Validate signature and expiration
- Store securely on client (httpOnly cookies preferred)

### Session Security
- Regenerate session ID after login
- Set secure, httpOnly, sameSite flags on cookies
- Implement idle timeout and absolute timeout
- Destroy sessions on logout

---

## Testing

- [ ] Unauthenticated requests to protected endpoints return 401
- [ ] Unauthorized requests (wrong role) return 403
- [ ] Expired tokens return 401
- [ ] Invalid tokens return 401
- [ ] Password hashing works correctly
- [ ] Token generation includes correct claims
- [ ] Rate limiting enforced on auth endpoints
- [ ] Brute force protection locks accounts after failed attempts

---

## Changelog

### Version 1.0.0 (2025-12-31)
- Initial skill definition
- Authentication mechanisms (JWT, Session, OAuth)
- Authorization models (RBAC, ABAC, Resource-Based)
- Security controls and best practices

---

**End of Skill Definition**
