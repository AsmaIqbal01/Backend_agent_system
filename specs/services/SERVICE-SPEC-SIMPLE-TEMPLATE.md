# Service Specification: [Service Name]

**Version:** 1.0.0
**Status:** Active
**Spec ID:** SPEC:SVC-XXX
**Owner:** [Agent/Team]
**Created:** YYYY-MM-DD

---

## Purpose

[1-2 sentence description of what this service does and why it exists]

**Business Value:**
- [Key benefit 1]
- [Key benefit 2]
- [Key benefit 3]

---

## Service Operations

| Operation | Input | Output | Description |
|-----------|-------|--------|-------------|
| `operationName()` | InputType | OutputType | What it does |
| `anotherOperation()` | InputType | OutputType | What it does |

---

## Inputs

### From API Endpoints
- [Endpoint 1]: Receives [data type/structure]
- [Endpoint 2]: Receives [data type/structure]

### From Other Services
- [Service name]: [What data/events]

### Input Validation
- [Field 1]: [Validation rules]
- [Field 2]: [Validation rules]
- [Field 3]: [Validation rules]

---

## Outputs

### Success Response
```json
{
  "success": true,
  "data": {
    "field1": "value",
    "field2": "value"
  }
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Description",
    "recovery": "What to do"
  }
}
```

---

## Database

### Tables Used
**Table: `table_name`**
- **Columns:** id, field1, field2, created_at, updated_at
- **Primary Key:** id
- **Foreign Keys:** other_table_id references other_table(id)

**Table: `another_table`**
- **Columns:** id, field1, field2
- **Relations:** Joins with table_name on field_id

### Key Queries

**Query 1: [Operation Name]**
```sql
SELECT * FROM table_name WHERE condition = $1;
```
- **Performance:** ~Xms
- **Index Used:** index_name

**Query 2: [Operation Name]**
```sql
INSERT INTO table_name (fields) VALUES ($1, $2);
```
- **Performance:** ~Xms
- **Transaction:** Yes/No

### Indexing Strategy
- **Index 1:** `(email)` - Fast email lookups
- **Index 2:** `(username)` - Unique username checks
- **Index 3:** `(created_at)` - Sorting and filtering

---

## Authentication & Security

### Token Management
- **JWT Creation:** Generate tokens on successful login
- **JWT Verification:** Validate tokens on protected endpoints
- **Token Expiry:** [Duration, e.g., 1 hour]
- **Refresh Strategy:** [How tokens are refreshed]

### Password Security
- **Hashing Algorithm:** bcrypt (cost factor: 12)
- **Salt:** Auto-generated per password
- **Storage:** Never store plaintext passwords
- **Validation:** Compare hashed values only

### Data Security
- **Sanitization:** Strip/escape special characters
- **Encryption:** [What fields are encrypted, if any]
- **PII Handling:** [How sensitive data is protected]

---

## Performance

### Targets
- **Response Time:** < [X]ms (p95)
- **Throughput:** [X] operations/second
- **Concurrent Operations:** Support [X] simultaneous requests

### Optimization Strategies

**Caching:**
- **What:** [What data is cached]
- **Where:** [Redis/Memory/etc.]
- **TTL:** [Cache lifetime]
- **Invalidation:** [When cache is cleared]

**Database:**
- Connection pooling: [min-max connections]
- Prepared statements for all queries
- Batch operations where possible
- Pagination: [default page size]

**Query Optimization:**
- Use indexes for frequent lookups
- Avoid N+1 queries
- Use JOINs efficiently
- EXPLAIN ANALYZE for complex queries

---

## Error Handling

### Error Codes

| Code | Description | Recovery Action |
|------|-------------|-----------------|
| `VALIDATION_ERROR` | Invalid input data | Fix validation errors |
| `NOT_FOUND` | Resource doesn't exist | Verify ID/reference |
| `DUPLICATE` | Unique constraint violated | Use different value |
| `UNAUTHORIZED` | Auth failed | Re-authenticate |
| `DATABASE_ERROR` | DB operation failed | Retry or contact support |
| `INTERNAL_ERROR` | Unexpected error | Contact support |

### Error Handling Logic
1. **Catch all errors** at service boundary
2. **Log errors** with trace ID (not sensitive data)
3. **Map to error codes** for consistent responses
4. **Return structured errors** to caller
5. **Retry transient failures** (DB timeouts, etc.)

### Retry Strategy
- **Database errors:** 3 attempts, exponential backoff
- **Network errors:** 2 attempts, linear backoff
- **Validation errors:** No retry (client error)

---

## Dependencies

### Required Services
| Service | Purpose | Fallback |
|---------|---------|----------|
| [Service name] | [What it provides] | [What happens if unavailable] |

### Required Infrastructure
- **Database:** PostgreSQL 14+
- **Cache:** Redis 6+ (optional, can fall back to DB)
- **Libraries:** [library1, library2]

### Impact of Failures
- **Database down:** Service unavailable (critical)
- **Cache down:** Degraded performance (non-critical)
- **Dependent service down:** [Describe impact]

---

## Testing

### Unit Tests
- [ ] Input validation logic
- [ ] Business logic functions
- [ ] Error handling paths
- [ ] Edge cases

### Integration Tests
- [ ] Database operations (CRUD)
- [ ] Transaction rollbacks
- [ ] Cache hit/miss scenarios
- [ ] Error scenarios

### Performance Tests
- [ ] Load test at expected throughput
- [ ] Cache effectiveness (hit rate > [X]%)
- [ ] Query performance (all < [X]ms)

---

## Monitoring

### Metrics to Track
- Operation latency (p50, p95, p99)
- Error rate by error code
- Database query time
- Cache hit rate
- Throughput (ops/second)

### Alerts
| Metric | Threshold | Severity |
|--------|-----------|----------|
| Error rate | > 5% | WARNING |
| Error rate | > 10% | CRITICAL |
| Response time | > [X]ms | WARNING |
| DB connections | > 80% pool | WARNING |

---

## Changelog

### Version 1.0.0 (YYYY-MM-DD)
- Initial service specification
- Defined operations and data flow
- Established performance targets

---

## Quick Reference

### Common Operations
```
createResource()  → Create new resource in DB
getResource()     → Retrieve resource (cached)
updateResource()  → Update and invalidate cache
deleteResource()  → Soft delete resource
```

### Performance Targets
- Create: < [X]ms
- Read: < [X]ms (cached: < [Y]ms)
- Update: < [X]ms
- Delete: < [X]ms

### Error Response Format
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable message",
    "details": {},
    "recovery": "Suggested action"
  }
}
```

---

**End of Specification**
