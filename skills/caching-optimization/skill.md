# Skill: caching-optimization

**Purpose:** Design optimal caching strategies based on data access patterns
**Category:** Performance
**Version:** 1.0.0
**Status:** Active
**Used By:** Performance Sub-Agent
**Created:** 2025-12-31

---

## When to Use

- Designing caching layer for new features
- Optimizing slow endpoints or database queries
- Reducing database load
- Improving API response times
- Planning system scalability
- Meeting performance SLAs

---

## How to Apply

1. Analyze data access patterns (read/write frequency)
2. Identify cacheable data (static, frequently read)
3. Design cache keys and namespaces
4. Define TTL based on data freshness requirements
5. Plan cache invalidation strategy
6. Select appropriate caching technology
7. Estimate cache hit rate and performance improvement

---

## Inputs

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| access_patterns | object | Read/write frequencies | { "reads_per_sec": 100, "writes_per_sec": 5 } |
| data_types | array | Types of data to cache | ["user_profiles", "product_catalog"] |
| freshness_requirement | string/number | How fresh data must be | "5 minutes" or 300 |
| scale | object | Expected system load | { "concurrent_users": 1000, "total_records": 100000 } |
| current_performance | object | Current latency/throughput | { "avg_response_ms": 50, "p95_ms": 100 } |

---

## Outputs

```json
{
  "success": true,
  "cache_strategy": {
    "technology": "Redis",
    "pattern": "cache-aside",
    "ttl_seconds": 300,
    "cache_keys": {
      "user_profile": "user:id:{uuid}",
      "user_by_email": "user:email:{email}"
    },
    "invalidation_strategy": "event-based",
    "invalidation_triggers": ["user_update", "user_delete"],
    "estimated_hit_rate": "85%",
    "estimated_latency": {
      "cache_hit": "5ms",
      "cache_miss": "50ms"
    },
    "estimated_improvement": "90% reduction in DB load"
  },
  "recommendations": [
    "Use Redis for distributed caching across instances",
    "Set TTL to 5 minutes (300 seconds) for user profiles",
    "Invalidate cache on update/delete events",
    "Monitor hit rate, target > 80%",
    "Allocate 2GB memory for cache"
  ],
  "configuration": {
    "max_memory": "2GB",
    "eviction_policy": "allkeys-lru",
    "persistence": "disabled"
  }
}
```

---

## Caching Patterns

### 1. Cache-Aside (Lazy Loading)
**When to use:** Most common pattern, application controls caching
**Flow:**
```
1. Application checks cache for data
2. If cache HIT → return cached data
3. If cache MISS → query database
4. Store result in cache
5. Return data
```
**Pros:** Simple, cache only what's needed
**Cons:** First request always slow (cold cache)

### 2. Read-Through
**When to use:** Cache library handles database interaction
**Flow:** Cache automatically loads from DB on miss
**Pros:** Simplified application code
**Cons:** Tight coupling with cache library

### 3. Write-Through
**When to use:** Strong consistency needed
**Flow:** Write to cache AND database simultaneously
**Pros:** Cache always consistent with DB
**Cons:** Higher write latency

### 4. Write-Behind (Write-Back)
**When to use:** High write throughput required
**Flow:** Write to cache, async write to DB
**Pros:** Very fast writes
**Cons:** Risk of data loss, eventual consistency

---

## Cache Key Design

**Best Practices:**
- Consistent naming convention: `{resource}:{field}:{value}`
- Use hierarchical structure with separators: `:`
- Include version if schema changes: `v2:user:id:{uuid}`
- Avoid user input directly in keys (sanitize first)
- Keep keys short but descriptive

**Examples:**
```
user:id:550e8400-e29b-41d4-a716-446655440000
user:email:john@example.com
product:category:electronics:page:1
session:token:abc123xyz789
api:response:/users/123:v1
```

---

## TTL Guidelines

| Data Type | Recommended TTL | Rationale |
|-----------|-----------------|-----------|
| User profiles | 5-10 minutes | Changes infrequently, balance freshness/performance |
| Product catalog | 1 hour | Updates are scheduled, can tolerate staleness |
| Session data | Session lifetime | Tied to user session (30 min - 2 hours) |
| API responses | 1-5 minutes | Balance between freshness and cache effectiveness |
| Static content | 1 day - 1 week | Rarely changes (images, CSS, JS) |
| Real-time data | No cache or 1-5 seconds | Must be very fresh |
| Computed results | 10-30 minutes | Expensive to compute, acceptable staleness |

**Formula:** Shorter TTL = fresher data, potentially lower hit rate

---

## Invalidation Strategies

### 1. TTL-Based (Time Expiration)
- **How:** Data expires after TTL
- **Pros:** Simple, automatic cleanup
- **Cons:** May serve stale data until TTL expires
- **Best for:** Data with predictable update patterns

### 2. Event-Based (Active Invalidation)
- **How:** Invalidate on specific events (update, delete)
- **Pros:** Always fresh data
- **Cons:** Requires event system, more complex
- **Best for:** Critical data that must be fresh

### 3. Version-Based
- **How:** Include version in cache key
- **Pros:** No invalidation needed, simple
- **Cons:** Increases cache size (old versions remain)
- **Best for:** Immutable data or versioned APIs

### 4. Tag-Based
- **How:** Group related cache entries with tags, invalidate by tag
- **Pros:** Flexible, can invalidate groups
- **Cons:** Complex to implement
- **Best for:** Related data that changes together

---

## Examples

### Example 1: User Profile Caching

**Input:**
```json
{
  "access_patterns": {
    "reads_per_second": 100,
    "writes_per_second": 2,
    "read_write_ratio": "50:1"
  },
  "data_types": ["user_profiles"],
  "freshness_requirement": "5 minutes acceptable",
  "scale": {
    "total_users": 100000,
    "concurrent_users": 1000,
    "avg_user_size_bytes": 500
  },
  "current_performance": {
    "avg_db_query_ms": 50,
    "p95_db_query_ms": 100
  }
}
```

**Output:**
```json
{
  "success": true,
  "cache_strategy": {
    "technology": "Redis",
    "pattern": "cache-aside",
    "ttl_seconds": 300,
    "cache_keys": {
      "user_by_id": "user:id:{uuid}",
      "user_by_email": "user:email:{email}"
    },
    "invalidation_strategy": "event-based",
    "invalidation_triggers": ["user_update", "user_delete"],
    "estimated_hit_rate": "98%",
    "estimated_latency": {
      "cache_hit": "3ms",
      "cache_miss": "50ms"
    },
    "memory_estimate": "50MB (for 10,000 cached users)",
    "estimated_improvement": "94% faster (50ms → 3ms for hits)"
  },
  "recommendations": [
    "Use Redis Cluster for high availability",
    "Cache both user:id and user:email lookups",
    "Invalidate on update/delete events",
    "Warm cache for top 10k users on startup",
    "Monitor hit rate, alert if < 80%"
  ]
}
```

### Example 2: Product Catalog Caching

**Input:**
```json
{
  "access_patterns": {
    "reads_per_second": 500,
    "writes_per_second": 1,
    "read_write_ratio": "500:1"
  },
  "data_types": ["product_listings", "product_details"],
  "freshness_requirement": "1 hour acceptable",
  "scale": {
    "total_products": 50000,
    "products_per_page": 20
  }
}
```

**Output:**
```json
{
  "success": true,
  "cache_strategy": {
    "technology": "Redis",
    "pattern": "cache-aside",
    "ttl_seconds": 3600,
    "cache_keys": {
      "product_list": "products:category:{category}:page:{page}",
      "product_detail": "product:id:{product_id}"
    },
    "estimated_hit_rate": "95%",
    "memory_estimate": "200MB"
  },
  "recommendations": [
    "Cache product listings by category and page",
    "TTL = 1 hour (products updated infrequently)",
    "Use CDN for product images",
    "Pre-cache popular categories"
  ]
}
```

### Example 3: Agent Integration

**Agent:** Performance Sub-Agent
**Context:** Optimizing user management feature

**Usage:**
1. Receive performance requirements (< 100ms p95)
2. Analyze current performance (200ms average)
3. Apply `caching-optimization` skill with user access patterns
4. Receive caching strategy recommendation
5. Include in implementation plan:
   - Database Sub-Agent: Add cache queries to service spec
   - API Sub-Agent: Implement cache-aside pattern in endpoints
   - Performance Sub-Agent: Configure Redis with recommended settings

---

## Technology Selection

| Technology | Best For | Pros | Cons | When to Use |
|------------|----------|------|------|-------------|
| **Redis** | Distributed apps, high perf | Very fast, rich features, persistence, pub/sub | Separate service, memory-based | Multi-server apps, complex caching needs |
| **Memcached** | Simple key-value caching | Extremely fast, simple, multi-threaded | No persistence, limited data structures | Simple caching, very high throughput |
| **In-Memory (App)** | Single-server apps | No dependencies, very fast | Not shared across instances, lost on restart | Development, single-server deployments |
| **CDN** | Static assets, global users | Global distribution, edge caching | Only for static content, cost | Images, CSS, JS, public APIs |
| **Database Query Cache** | Query results | Built-in, no separate service | Limited control, database-specific | Simple use cases, single DB |

**Recommendation Matrix:**
- **< 100 req/s, single server:** In-memory cache
- **> 100 req/s, multiple servers:** Redis
- **Static content:** CDN
- **Very high throughput (10k+ req/s):** Redis or Memcached
- **Complex data structures needed:** Redis

---

## Monitoring and Metrics

### Key Metrics to Track

**Cache Performance:**
- **Hit Rate (%):** `cache_hits / (cache_hits + cache_misses)`
  - Target: > 80%
  - Alert if < 70%
- **Miss Rate (%):** `cache_misses / (cache_hits + cache_misses)`
  - Target: < 20%
- **Latency:**
  - Cache hit latency: Target < 5ms
  - Cache miss latency: Target = DB query time

**Resource Usage:**
- **Memory Usage:** Current / Max memory
  - Alert if > 80%
- **Eviction Rate:** Keys evicted per second
  - High evictions = need more memory or lower TTL
- **Connection Count:** Active connections to cache

**Business Impact:**
- **Database Load Reduction:** % of queries served from cache
- **Response Time Improvement:** Before vs after caching
- **Cost Savings:** Reduced database resources needed

### Alerts to Configure

| Metric | Threshold | Severity | Action |
|--------|-----------|----------|--------|
| Hit rate < 70% | WARNING | Investigate cache strategy |
| Hit rate < 50% | CRITICAL | Cache not effective, review design |
| Memory > 80% | WARNING | Increase memory or reduce TTL |
| Memory > 95% | CRITICAL | Immediate action, risk of evictions |
| Eviction rate high | WARNING | Memory pressure, scale up |
| Cache unavailable | CRITICAL | Fallback to DB, alert team |

---

## Testing

### Performance Tests Required
- [ ] Cache hit produces data in < 5ms (p95)
- [ ] Cache miss queries database and caches result
- [ ] Hit rate achieves target (> 80%) under load
- [ ] Cache survives expected load (concurrent requests)
- [ ] Memory usage stays within limits

### Functional Tests
- [ ] Cache invalidation works on update events
- [ ] Cache invalidation works on delete events
- [ ] TTL expiration removes stale data
- [ ] Cache miss fallback to database works
- [ ] Cache unavailable fallback works

### Test Scenarios

**Test 1: Cache Hit Performance**
```
Given: User data cached with TTL=300s
When: Request user by ID (cache hit)
Then: Response time < 5ms
```

**Test 2: Cache Miss Performance**
```
Given: User data not in cache
When: Request user by ID (cache miss)
Then:
  - Query database
  - Store in cache
  - Subsequent requests are cache hits
```

**Test 3: Cache Invalidation**
```
Given: User data cached
When: User is updated
Then:
  - Cache for that user is invalidated
  - Next request fetches fresh data from DB
```

**Test 4: TTL Expiration**
```
Given: User data cached with TTL=60s
When: Wait 61 seconds
Then: Cache entry expired, next request is cache miss
```

---

## Best Practices

### DO:
✓ Cache frequently read, infrequently written data
✓ Use consistent cache key naming
✓ Monitor hit rate and alert on drops
✓ Set appropriate TTLs based on data freshness needs
✓ Implement cache warming for critical data
✓ Handle cache failures gracefully (fallback to DB)
✓ Use distributed cache (Redis) for multi-server apps

### DON'T:
✗ Cache highly dynamic or real-time data
✗ Cache user-specific sensitive data without encryption
✗ Set TTL too high (risk of stale data)
✗ Set TTL too low (poor hit rate)
✗ Cache data that's expensive to invalidate
✗ Assume cache is always available (have fallback)
✗ Cache without monitoring (blind caching)

---

## Changelog

### Version 1.0.0 (2025-12-31)
- Initial skill definition
- Common caching patterns (cache-aside, read-through, write-through, write-behind)
- TTL and invalidation strategies
- Technology recommendations
- Monitoring and metrics guidelines

---

**End of Skill Definition**
