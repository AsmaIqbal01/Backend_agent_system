# Skill: embedding-lifecycle

**Purpose:** Design embedding generation, storage, and management strategies for RAG systems
**Category:** RAG (Retrieval-Augmented Generation)
**Version:** 1.0.0
**Status:** Active
**Used By:** RAG Agent
**Created:** 2025-12-31

---

## When to Use

- Planning embedding generation pipeline
- Designing vector database schema
- Managing embedding updates and versioning
- Planning embedding model selection
- Optimizing embedding costs and performance

---

## How to Apply

1. Select embedding model based on requirements
2. Design embedding generation pipeline
3. Plan vector database storage strategy
4. Define embedding update and sync strategy
5. Plan embedding versioning for model changes
6. Design embedding metadata strategy

---

## Inputs

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| use_case | string | RAG application type | "chatbot", "search", "recommendation" |
| data_volume | string | Expected document volume | "small (<10k)", "medium (10k-100k)", "large (>100k)" |
| update_frequency | string | How often documents change | "static", "daily", "real-time" |
| budget | string | Cost constraints | "low", "medium", "high" |

---

## Outputs

```json
{
  "success": true,
  "embedding_lifecycle": {
    "model_selection": {
      "embedding_model": "text-embedding-3-small",
      "dimensions": 1536,
      "max_tokens": 8191,
      "cost_per_1k_tokens": 0.00002,
      "latency": "~50ms per request",
      "rationale": "Balance of quality, cost, and speed"
    },
    "generation_pipeline": {
      "trigger": "on_document_upload",
      "steps": [
        {
          "step": 1,
          "action": "Document preprocessing",
          "details": "Clean, chunk, extract metadata"
        },
        {
          "step": 2,
          "action": "Batch embedding generation",
          "batch_size": 100,
          "rate_limit": "3000 RPM",
          "retry_strategy": "exponential_backoff"
        },
        {
          "step": 3,
          "action": "Store in vector database",
          "database": "Pinecone/Weaviate/Qdrant",
          "index_creation": "immediate"
        },
        {
          "step": 4,
          "action": "Update metadata index",
          "sync": "real-time"
        }
      ]
    },
    "storage_strategy": {
      "vector_database": "Pinecone",
      "index_configuration": {
        "dimensions": 1536,
        "metric": "cosine",
        "pod_type": "p1.x1",
        "replicas": 1
      },
      "metadata_fields": [
        "document_id",
        "chunk_index",
        "document_title",
        "section",
        "timestamp",
        "version"
      ],
      "partitioning": {
        "strategy": "by_document_type",
        "namespaces": ["documentation", "api_reference", "blog"]
      }
    },
    "update_strategy": {
      "trigger": "on_document_change",
      "approach": "incremental_update",
      "steps": [
        "Identify changed documents",
        "Delete old embeddings",
        "Generate new embeddings",
        "Upsert to vector database"
      ],
      "deduplication": "hash_based"
    },
    "versioning": {
      "track_model_version": true,
      "migration_strategy": "parallel_indexes",
      "rollback_support": true,
      "version_metadata": "embedding_model_v3_small_20251231"
    },
    "cost_optimization": {
      "batch_requests": true,
      "cache_embeddings": true,
      "deduplicate_before_embedding": true,
      "estimated_monthly_cost": "$50 (10k documents, 1M tokens)"
    }
  }
}
```

---

## Embedding Model Selection

### OpenAI Embeddings

#### text-embedding-3-small
```json
{
  "dimensions": 1536,
  "max_tokens": 8191,
  "cost_per_1k_tokens": "$0.00002",
  "performance": "Fast, cost-effective",
  "use_case": "General-purpose, high-volume"
}
```

#### text-embedding-3-large
```json
{
  "dimensions": 3072,
  "max_tokens": 8191,
  "cost_per_1k_tokens": "$0.00013",
  "performance": "Highest quality",
  "use_case": "High-accuracy requirements"
}
```

### Open Source Models

#### all-MiniLM-L6-v2
```json
{
  "dimensions": 384,
  "max_tokens": 512,
  "cost": "Free (self-hosted)",
  "performance": "Fast, lightweight",
  "use_case": "Cost-sensitive, on-premise"
}
```

#### all-mpnet-base-v2
```json
{
  "dimensions": 768,
  "max_tokens": 514,
  "cost": "Free (self-hosted)",
  "performance": "High quality, slower",
  "use_case": "Quality-first, self-hosted"
}
```

---

## Embedding Generation Pipeline

### Real-Time Pipeline
```
Document Upload
    ↓
Preprocessing & Chunking
    ↓
Generate Embeddings (API call)
    ↓
Store in Vector DB
    ↓
Return Success
```

**When to use:** Low-volume, immediate availability needed

---

### Batch Pipeline
```
Documents Queued
    ↓
Batch Processing (every N minutes)
    ↓
Chunk Documents
    ↓
Generate Embeddings in Batches
    ↓
Bulk Insert to Vector DB
    ↓
Update Index
```

**When to use:** High-volume, cost optimization priority

---

### Hybrid Pipeline
```
Critical Documents → Real-time
Regular Documents → Batch (hourly)
Bulk Uploads → Offline batch (daily)
```

**When to use:** Mixed workload, balance speed and cost

---

## Vector Database Storage

### Pinecone
```json
{
  "type": "managed",
  "pros": ["Fully managed", "Auto-scaling", "Good performance"],
  "cons": ["Cost", "Vendor lock-in"],
  "pricing": "~$70/month (p1.x1 pod)",
  "best_for": "Production, ease of use"
}
```

### Weaviate
```json
{
  "type": "open-source / managed",
  "pros": ["Flexible", "GraphQL API", "Hybrid search"],
  "cons": ["Complex setup", "Resource intensive"],
  "pricing": "Free (self-hosted) or managed",
  "best_for": "Complex queries, hybrid search"
}
```

### Qdrant
```json
{
  "type": "open-source / managed",
  "pros": ["Fast", "Rust-based", "Good filtering"],
  "cons": ["Smaller ecosystem"],
  "pricing": "Free (self-hosted) or managed",
  "best_for": "High performance, cost-sensitive"
}
```

### Chroma
```json
{
  "type": "open-source",
  "pros": ["Simple", "Embedded mode", "Python-first"],
  "cons": ["Less mature", "Limited scale"],
  "pricing": "Free (self-hosted)",
  "best_for": "Development, small-scale"
}
```

---

## Embedding Update Strategies

### 1. Full Reindex
**Approach:** Delete all embeddings, regenerate from scratch

**Pros:**
- Clean slate
- No stale data
- Simplest logic

**Cons:**
- Expensive
- Downtime risk
- Time-consuming

**When to use:** Model change, major data cleanup

---

### 2. Incremental Update
**Approach:** Only update changed documents

**Pros:**
- Cost-effective
- Fast
- No downtime

**Cons:**
- Complex tracking
- Potential inconsistencies

**When to use:** Regular updates, large datasets

---

### 3. Parallel Indexes
**Approach:** Create new index, switch over when ready

**Pros:**
- Zero downtime
- Easy rollback
- Safe migration

**Cons:**
- Double storage cost (temporarily)
- Complex orchestration

**When to use:** Model upgrades, major migrations

---

## Embedding Versioning

### Version Tracking
```json
{
  "document_id": "doc_123",
  "chunk_id": "doc_123_chunk_5",
  "embedding_version": "text-embedding-3-small-20251231",
  "embedding_model": "text-embedding-3-small",
  "dimensions": 1536,
  "generated_at": "2025-12-31T10:00:00Z"
}
```

### Migration Strategy
```
1. Create new index (new_model_v2)
2. Generate embeddings with new model
3. Populate new index
4. Test retrieval quality
5. Switch traffic to new index
6. Deprecate old index after 7 days
```

---

## Cost Optimization

### Batch API Calls
```python
# Instead of 1000 individual calls
# Make 10 batch calls of 100 documents each
# Reduces overhead and improves throughput
```

### Deduplicate Before Embedding
```
10,000 chunks → Check for duplicates → 8,500 unique chunks
Savings: 15% reduction in embedding costs
```

### Cache Embeddings
```json
{
  "strategy": "cache_by_content_hash",
  "cache_ttl": "30 days",
  "cache_hit_rate": "~40%",
  "cost_savings": "40% reduction in API calls"
}
```

### Use Smaller Models When Appropriate
```
Small model (text-embedding-3-small): $0.02 per 1M tokens
Large model (text-embedding-3-large): $0.13 per 1M tokens

Savings: 85% for similar quality on general content
```

---

## Examples

### Example 1: Documentation Chatbot

**Input:**
```json
{
  "use_case": "chatbot",
  "data_volume": "medium",
  "update_frequency": "daily",
  "budget": "medium"
}
```

**Output:**
```json
{
  "embedding_lifecycle": {
    "model_selection": {
      "embedding_model": "text-embedding-3-small",
      "rationale": "Cost-effective for medium volume"
    },
    "generation_pipeline": {
      "trigger": "nightly_batch",
      "batch_size": 100
    },
    "storage_strategy": {
      "vector_database": "Qdrant (self-hosted)",
      "index_configuration": {
        "dimensions": 1536,
        "metric": "cosine"
      }
    },
    "update_strategy": {
      "approach": "incremental_update",
      "frequency": "daily"
    },
    "estimated_cost": "$30/month"
  }
}
```

---

## Best Practices

### DO:
✓ Batch embedding generation for cost efficiency
✓ Cache embeddings by content hash
✓ Track embedding model version in metadata
✓ Monitor embedding generation failures
✓ Use appropriate vector database for scale
✓ Implement retry logic with exponential backoff
✓ Test retrieval quality after model changes

### DON'T:
✗ Generate embeddings synchronously for large batches
✗ Store embeddings without version metadata
✗ Change embedding models without migration plan
✗ Skip deduplication before embedding
✗ Ignore rate limits on embedding APIs
✗ Use oversized embedding models for simple tasks
✗ Forget to monitor embedding costs

---

## Testing

- [ ] Embedding generation succeeds for all document types
- [ ] Batch processing handles rate limits
- [ ] Vector database stores correct dimensions
- [ ] Metadata preserved correctly
- [ ] Update strategy doesn't create duplicates
- [ ] Versioning allows rollback
- [ ] Cost estimates are accurate
- [ ] Retrieval quality meets requirements

---

## Changelog

### Version 1.0.0 (2025-12-31)
- Initial skill definition
- Embedding model selection criteria
- Generation pipeline patterns
- Storage strategies for vector databases
- Update and versioning approaches
- Cost optimization techniques

---

**End of Skill Definition**
