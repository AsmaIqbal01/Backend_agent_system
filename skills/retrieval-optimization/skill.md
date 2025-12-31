# Skill: retrieval-optimization

**Purpose:** Optimize retrieval strategies for RAG systems to maximize relevance and performance
**Category:** RAG (Retrieval-Augmented Generation)
**Version:** 1.0.0
**Status:** Active
**Used By:** RAG Agent
**Created:** 2025-12-31

---

## When to Use

- Designing retrieval strategies for RAG systems
- Optimizing search relevance and accuracy
- Planning hybrid search approaches
- Improving retrieval latency
- Designing re-ranking strategies

---

## How to Apply

1. Define retrieval requirements (latency, accuracy, cost)
2. Choose retrieval strategy (vector, keyword, hybrid)
3. Design query enhancement techniques
4. Plan re-ranking strategy
5. Define relevance metrics and evaluation
6. Optimize for performance and cost

---

## Inputs

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| use_case | string | RAG application type | "qa", "search", "recommendation" |
| latency_requirement | string | Max acceptable latency | "< 100ms", "< 500ms", "< 1s" |
| accuracy_priority | string | Accuracy vs speed tradeoff | "high", "balanced", "fast" |
| query_complexity | string | Expected query types | "simple", "complex", "conversational" |

---

## Outputs

```json
{
  "success": true,
  "retrieval_strategy": {
    "primary_approach": "hybrid_search",
    "configuration": {
      "vector_search": {
        "enabled": true,
        "similarity_metric": "cosine",
        "top_k": 20,
        "min_similarity": 0.7,
        "weight": 0.7
      },
      "keyword_search": {
        "enabled": true,
        "algorithm": "BM25",
        "top_k": 20,
        "weight": 0.3
      },
      "fusion_strategy": "reciprocal_rank_fusion"
    },
    "query_enhancement": {
      "techniques": [
        {
          "name": "Query expansion",
          "method": "synonym_expansion",
          "enabled": true
        },
        {
          "name": "Query rewriting",
          "method": "llm_based",
          "enabled": true,
          "model": "gpt-4o-mini"
        },
        {
          "name": "Multi-query generation",
          "method": "perspective_generation",
          "num_queries": 3
        }
      ]
    },
    "re_ranking": {
      "enabled": true,
      "model": "cross-encoder",
      "top_k_before_rerank": 20,
      "top_k_after_rerank": 5,
      "latency_impact": "+150ms"
    },
    "filtering": {
      "metadata_filters": [
        {
          "field": "document_type",
          "operator": "equals",
          "value": "documentation"
        },
        {
          "field": "timestamp",
          "operator": "greater_than",
          "value": "2024-01-01"
        }
      ],
      "score_threshold": 0.7
    },
    "performance": {
      "estimated_latency": "< 300ms",
      "estimated_accuracy": "90% relevance @ top-5",
      "cost_per_query": "$0.001"
    }
  }
}
```

---

## Retrieval Strategies

### 1. Vector Search (Semantic Search)
**Description:** Use embedding similarity for retrieval

**Pros:**
- Semantic understanding
- Handles synonyms and paraphrasing
- Good for natural language queries

**Cons:**
- May miss exact keyword matches
- Computationally expensive
- Requires quality embeddings

**Configuration:**
```json
{
  "strategy": "vector_search",
  "similarity_metric": "cosine",
  "top_k": 10,
  "min_similarity": 0.7
}
```

**When to use:** Natural language questions, semantic understanding needed

---

### 2. Keyword Search (BM25)
**Description:** Traditional keyword-based search

**Pros:**
- Fast
- Exact keyword matching
- No embedding needed

**Cons:**
- No semantic understanding
- Poor with synonyms
- Sensitive to keyword choice

**Configuration:**
```json
{
  "strategy": "keyword_search",
  "algorithm": "BM25",
  "top_k": 10,
  "boost_fields": {
    "title": 2.0,
    "headings": 1.5,
    "body": 1.0
  }
}
```

**When to use:** Technical terms, product codes, exact matches

---

### 3. Hybrid Search
**Description:** Combine vector and keyword search

**Pros:**
- Best of both worlds
- Higher accuracy
- Robust to query variation

**Cons:**
- More complex
- Higher latency
- Requires tuning weights

**Configuration:**
```json
{
  "strategy": "hybrid_search",
  "vector_weight": 0.7,
  "keyword_weight": 0.3,
  "fusion_method": "reciprocal_rank_fusion"
}
```

**When to use:** General-purpose RAG, production systems (RECOMMENDED)

---

## Query Enhancement Techniques

### 1. Query Expansion
Add synonyms and related terms to query

**Example:**
```
Original: "car repair"
Expanded: "car repair vehicle maintenance auto service fix automobile"
```

---

### 2. Query Rewriting
Rewrite query for better retrieval

**Example:**
```
Original: "How do I reset my password?"
Rewritten: "password reset procedure steps"
```

---

### 3. Multi-Query Generation
Generate multiple perspectives of the same question

**Example:**
```
Original: "What are the benefits of JWT?"
Generated:
- "JWT authentication advantages"
- "Why use JWT tokens"
- "JWT vs session-based auth benefits"
```

---

### 4. Hypothetical Document Embeddings (HyDE)
Generate hypothetical answer, embed it, retrieve similar

**Example:**
```
Query: "What is JWT?"
Hypothetical answer: "JWT is a JSON Web Token used for authentication..."
Embed hypothetical answer → Retrieve similar documents
```

---

## Re-Ranking Strategies

### 1. Cross-Encoder Re-Ranking
**Description:** Use cross-encoder model to re-score top results

**Pros:**
- Highest accuracy
- Better than bi-encoder alone
- Captures query-document interaction

**Cons:**
- Slower (150-300ms)
- More expensive
- Requires additional model

**Configuration:**
```json
{
  "model": "cross-encoder/ms-marco-MiniLM-L-12-v2",
  "top_k_before": 20,
  "top_k_after": 5,
  "latency": "+200ms"
}
```

---

### 2. LLM-Based Re-Ranking
**Description:** Use LLM to score relevance

**Pros:**
- Very high accuracy
- Understands complex queries
- Can provide explanations

**Cons:**
- Expensive
- High latency (500ms+)
- API costs

**Configuration:**
```json
{
  "model": "gpt-4o-mini",
  "prompt": "Rate relevance 1-10 for query: {query} and document: {doc}",
  "top_k_before": 10,
  "top_k_after": 3,
  "cost_per_query": "$0.002"
}
```

---

### 3. Metadata-Based Re-Ranking
**Description:** Boost results based on metadata

**Pros:**
- Fast
- No additional models
- Business logic control

**Cons:**
- Not ML-based
- Requires good metadata
- May miss nuanced relevance

**Configuration:**
```json
{
  "boost_factors": {
    "recency": 1.2,
    "document_type_match": 1.5,
    "view_count": 1.1
  }
}
```

---

## Similarity Metrics

### Cosine Similarity
```
Most common for embeddings
Range: [-1, 1] (usually [0, 1] for text)
Formula: dot(A, B) / (||A|| * ||B||)
```

### Euclidean Distance
```
L2 distance
Range: [0, ∞]
Formula: sqrt(sum((A - B)^2))
```

### Dot Product
```
Faster than cosine
Range: (-∞, ∞)
Formula: sum(A * B)
```

**Recommendation:** Use **cosine** for text embeddings (standard)

---

## Top-K Selection Strategy

### Conservative (High Precision)
```json
{
  "top_k": 5,
  "min_similarity": 0.8,
  "use_case": "High-stakes answers (legal, medical)"
}
```

### Balanced (Production Default)
```json
{
  "top_k": 10,
  "min_similarity": 0.7,
  "use_case": "General RAG chatbots"
}
```

### Aggressive (High Recall)
```json
{
  "top_k": 20,
  "min_similarity": 0.6,
  "use_case": "Exploratory search, recommendations"
}
```

---

## Retrieval Pipelines

### Basic Pipeline
```
User Query
    ↓
Embed Query
    ↓
Vector Search (top-10)
    ↓
Return Results
```

**Latency:** ~50ms
**Accuracy:** 70-80%

---

### Enhanced Pipeline
```
User Query
    ↓
Query Rewriting (LLM)
    ↓
Embed Enhanced Query
    ↓
Hybrid Search (vector + keyword, top-20)
    ↓
Metadata Filtering
    ↓
Return Results
```

**Latency:** ~150ms
**Accuracy:** 85-90%

---

### Production Pipeline (RECOMMENDED)
```
User Query
    ↓
Multi-Query Generation (3 variants)
    ↓
Embed All Queries
    ↓
Hybrid Search Each (top-20 per query)
    ↓
Reciprocal Rank Fusion
    ↓
Cross-Encoder Re-Ranking (top-20 → top-5)
    ↓
Metadata Filtering & Deduplication
    ↓
Return Top-5 Results
```

**Latency:** ~300ms
**Accuracy:** 90-95%

---

## Examples

### Example 1: Documentation QA Chatbot

**Input:**
```json
{
  "use_case": "qa",
  "latency_requirement": "< 500ms",
  "accuracy_priority": "high",
  "query_complexity": "simple"
}
```

**Output:**
```json
{
  "retrieval_strategy": {
    "primary_approach": "hybrid_search",
    "vector_search": {
      "top_k": 20,
      "min_similarity": 0.7,
      "weight": 0.7
    },
    "keyword_search": {
      "algorithm": "BM25",
      "top_k": 20,
      "weight": 0.3
    },
    "query_enhancement": {
      "query_rewriting": true,
      "model": "gpt-4o-mini"
    },
    "re_ranking": {
      "enabled": true,
      "model": "cross-encoder",
      "top_k_after": 5
    },
    "estimated_latency": "300ms",
    "estimated_accuracy": "92%"
  }
}
```

---

### Example 2: Fast Code Search

**Input:**
```json
{
  "use_case": "search",
  "latency_requirement": "< 100ms",
  "accuracy_priority": "balanced",
  "query_complexity": "simple"
}
```

**Output:**
```json
{
  "retrieval_strategy": {
    "primary_approach": "vector_search",
    "vector_search": {
      "top_k": 10,
      "min_similarity": 0.65
    },
    "query_enhancement": {
      "enabled": false
    },
    "re_ranking": {
      "enabled": false
    },
    "metadata_filtering": {
      "language": "python",
      "min_stars": 10
    },
    "estimated_latency": "80ms",
    "estimated_accuracy": "78%"
  }
}
```

---

## Best Practices

### DO:
✓ Use hybrid search for production systems
✓ Re-rank top results with cross-encoder
✓ Filter by metadata when possible
✓ Monitor retrieval metrics (latency, relevance)
✓ A/B test retrieval strategies
✓ Cache popular queries
✓ Set minimum similarity thresholds

### DON'T:
✗ Use vector search alone for all cases
✗ Skip re-ranking for high-stakes answers
✗ Retrieve more than 20 results before re-ranking
✗ Ignore query enhancement for complex queries
✗ Use euclidean distance for text embeddings
✗ Forget to deduplicate results
✗ Return low-similarity results (< 0.6)

---

## Performance Optimization

### Caching
```json
{
  "cache_embeddings": "Query embedding cache (1 hour TTL)",
  "cache_results": "Top-K results cache (10 min TTL)",
  "hit_rate": "~30-40%",
  "latency_improvement": "50% reduction on cache hit"
}
```

### Pre-Computation
```json
{
  "pre_compute_filters": "Common metadata filters",
  "pre_aggregate_results": "Popular queries",
  "update_frequency": "Hourly"
}
```

### Batching
```json
{
  "batch_queries": "Process multiple queries together",
  "batch_size": 10,
  "throughput_improvement": "3x"
}
```

---

## Evaluation Metrics

### Relevance Metrics
```
MRR (Mean Reciprocal Rank): Position of first relevant result
NDCG (Normalized Discounted Cumulative Gain): Quality of ranking
Precision@K: Proportion of relevant results in top-K
Recall@K: Proportion of all relevant results retrieved in top-K
```

### Performance Metrics
```
Latency p50: Median retrieval time
Latency p95: 95th percentile latency
Latency p99: 99th percentile latency
Throughput: Queries per second
```

---

## Testing

- [ ] Retrieval latency meets requirements
- [ ] Relevance meets accuracy targets
- [ ] Hybrid search weights tuned
- [ ] Re-ranking improves results
- [ ] Query enhancement works correctly
- [ ] Metadata filtering accurate
- [ ] Deduplication prevents duplicates
- [ ] Cache hit rate monitored

---

## Changelog

### Version 1.0.0 (2025-12-31)
- Initial skill definition
- Retrieval strategies (vector, keyword, hybrid)
- Query enhancement techniques
- Re-ranking approaches
- Performance optimization patterns
- Evaluation metrics

---

**End of Skill Definition**
