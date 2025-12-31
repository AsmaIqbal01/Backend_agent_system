# Endpoint Collection: User API

**Version:** 1.0.0
**Status:** Active
**Owner:** Backend Orchestrator Agent
**Created:** 2025-12-31
**Last Updated:** 2025-12-31
**Spec ID:** SPEC:EP-COLLECTION-001

---

## Overview

Complete REST API for user management operations. Provides endpoints for listing, creating, updating, and deleting users.

**Base Path:** `/api/v1/users`
**Authentication:** JWT Bearer Token (except where noted)
**Content-Type:** `application/json`

---

## Endpoints Summary

| Method | Path | Purpose | Auth Required |
|--------|------|---------|---------------|
| GET | `/users` | List all users | Yes (Admin) |
| POST | `/users` | Create new user | No (Public) |
| GET | `/users/:id` | Get user by ID | Yes (User/Admin) |
| PUT | `/users/:id` | Update user | Yes (Owner/Admin) |
| DELETE | `/users/:id` | Delete user | Yes (Admin) |

---

## GET /api/v1/users

### Purpose
List all users in the system with pagination and filtering support.

### Authentication
- **Required:** Yes
- **Role:** Admin only
- **Header:** `Authorization: Bearer <token>`

### Query Parameters
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `page` | number | No | 1 | Page number |
| `limit` | number | No | 20 | Items per page (max 100) |
| `role` | string | No | all | Filter by role (user, admin) |
| `sort` | string | No | created_at | Sort field |
| `order` | string | No | desc | Sort order (asc, desc) |

### Request Example
```http
GET /api/v1/users?page=1&limit=20&role=user&sort=created_at&order=desc HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGc...
```

### Response (200 OK)
```json
{
  "success": true,
  "data": [
    {
      "user_id": "uuid",
      "username": "john_doe",
      "email": "john@example.com",
      "role": "user",
      "created_at": "2025-12-31T12:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "pages": 8
  }
}
```

### Error Responses
- **401 Unauthorized:** Missing or invalid token
- **403 Forbidden:** User is not admin
- **422 Validation Error:** Invalid query parameters

### Performance
- **Target:** < 100ms (p95)
- **Caching:** 1 minute TTL
- **Max Results:** 100 per page

---

## POST /api/v1/users

### Purpose
Create a new user account (public registration endpoint).

### Authentication
- **Required:** No (Public endpoint)

### Request Body
```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

### Input Schema
| Field | Type | Required | Validation |
|-------|------|----------|------------|
| `username` | string | Yes | 3-50 chars, alphanumeric + underscore |
| `email` | string | Yes | Valid email format |
| `password` | string | Yes | Min 8 chars, 1 upper, 1 number |

### Response (201 Created)
```json
{
  "success": true,
  "data": {
    "user_id": "550e8400-e29b-41d4-a716-446655440000",
    "username": "john_doe",
    "email": "john@example.com",
    "role": "user",
    "created_at": "2025-12-31T12:00:00Z"
  }
}
```

### Error Responses
- **409 Conflict:** Email or username already exists
- **422 Validation Error:** Invalid input format

### Performance
- **Target:** < 200ms (p95)
- **Rate Limit:** 10 requests/hour per IP

### Notes
- Password is hashed with bcrypt (cost factor 12)
- Default role is 'user'
- Email is normalized to lowercase

---

## GET /api/v1/users/:id

### Purpose
Retrieve a specific user by their ID.

### Authentication
- **Required:** Yes
- **Role:** User (own profile) or Admin (any profile)
- **Header:** `Authorization: Bearer <token>`

### Path Parameters
| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | UUID | User identifier |

### Request Example
```http
GET /api/v1/users/550e8400-e29b-41d4-a716-446655440000 HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGc...
```

### Response (200 OK)
```json
{
  "success": true,
  "data": {
    "user_id": "550e8400-e29b-41d4-a716-446655440000",
    "username": "john_doe",
    "email": "john@example.com",
    "role": "user",
    "created_at": "2025-12-31T12:00:00Z",
    "updated_at": "2025-12-31T13:00:00Z"
  }
}
```

### Error Responses
- **401 Unauthorized:** Missing or invalid token
- **403 Forbidden:** Cannot access other user's profile
- **404 Not Found:** User doesn't exist

### Performance
- **Target:** < 50ms (p95)
- **Caching:** 5 minute TTL

---

## PUT /api/v1/users/:id

### Purpose
Update user details (username, email, or role).

### Authentication
- **Required:** Yes
- **Role:** User (own profile) or Admin (any profile)
- **Header:** `Authorization: Bearer <token>`

### Path Parameters
| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | UUID | User identifier |

### Request Body
```json
{
  "username": "new_username",
  "email": "newemail@example.com",
  "role": "admin"
}
```

### Input Schema (All Optional)
| Field | Type | Validation |
|-------|------|------------|
| `username` | string | 3-50 chars, alphanumeric + underscore |
| `email` | string | Valid email format |
| `role` | string | One of: user, admin (admin only) |

### Response (200 OK)
```json
{
  "success": true,
  "data": {
    "user_id": "550e8400-e29b-41d4-a716-446655440000",
    "username": "new_username",
    "email": "newemail@example.com",
    "role": "admin",
    "created_at": "2025-12-31T12:00:00Z",
    "updated_at": "2025-12-31T14:00:00Z"
  }
}
```

### Error Responses
- **401 Unauthorized:** Missing or invalid token
- **403 Forbidden:** Cannot update other user's profile or role without admin
- **404 Not Found:** User doesn't exist
- **409 Conflict:** New email/username already taken
- **422 Validation Error:** Invalid input format

### Performance
- **Target:** < 100ms (p95)
- **Cache Invalidation:** Immediate

### Authorization Rules
- Users can update their own username and email
- Only admins can update the `role` field
- Users cannot update other users' profiles

---

## DELETE /api/v1/users/:id

### Purpose
Delete a user account (soft delete - sets deleted_at timestamp).

### Authentication
- **Required:** Yes
- **Role:** Admin only
- **Header:** `Authorization: Bearer <token>`

### Path Parameters
| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | UUID | User identifier |

### Request Example
```http
DELETE /api/v1/users/550e8400-e29b-41d4-a716-446655440000 HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGc...
```

### Response (200 OK)
```json
{
  "success": true,
  "message": "User successfully deleted"
}
```

### Error Responses
- **401 Unauthorized:** Missing or invalid token
- **403 Forbidden:** User is not admin
- **404 Not Found:** User doesn't exist or already deleted
- **409 Conflict:** Cannot delete yourself

### Performance
- **Target:** < 100ms (p95)
- **Cache Invalidation:** Immediate

### Notes
- This is a soft delete (sets `deleted_at` timestamp)
- Deleted users cannot log in
- Deleted users are excluded from all queries
- Admin cannot delete their own account

---

## Common Response Formats

### Success Response
```json
{
  "success": true,
  "data": { ... },
  "metadata": {
    "timestamp": "2025-12-31T12:00:00Z",
    "version": "1.0.0"
  }
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": { ... },
    "recovery": "Suggested action"
  }
}
```

---

## Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `VALIDATION_ERROR` | 422 | Input validation failed |
| `USER_EXISTS` | 409 | Email/username already taken |
| `USER_NOT_FOUND` | 404 | User doesn't exist |
| `UNAUTHORIZED` | 401 | Authentication required/failed |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `RATE_LIMIT_EXCEEDED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Unexpected server error |

---

## Rate Limiting

| Endpoint | Limit | Window |
|----------|-------|--------|
| POST /users | 10 requests | 1 hour per IP |
| GET /users | 100 requests | 1 minute per user |
| GET /users/:id | 100 requests | 1 minute per user |
| PUT /users/:id | 30 requests | 1 minute per user |
| DELETE /users/:id | 10 requests | 1 minute per admin |

---

## Dependencies

- **Service:** User Management Service (SPEC:SVC-001)
- **Feature:** User Management (SPEC:FEAT-001)
- **Database:** PostgreSQL users table
- **Cache:** Redis for user data caching

---

## Testing Checklist

### Functional Tests
- [ ] List users as admin
- [ ] Create user with valid data
- [ ] Get user by ID (own and other)
- [ ] Update own profile
- [ ] Update user role as admin
- [ ] Delete user as admin
- [ ] All error scenarios tested

### Security Tests
- [ ] Non-admin cannot list all users
- [ ] User cannot access other profiles
- [ ] User cannot update other profiles
- [ ] Non-admin cannot delete users
- [ ] Admin cannot delete self
- [ ] Rate limiting enforced

### Performance Tests
- [ ] All endpoints meet p95 targets
- [ ] Cache hit rate > 80% for reads
- [ ] Pagination works with 10,000+ users

---

## Changelog

### Version 1.0.0 (2025-12-31)
**Status:** Active
**Changes:**
- Initial API specification
- Defined all CRUD endpoints
- Established auth and rate limiting rules
- Created test checklist

---

**End of Specification**
