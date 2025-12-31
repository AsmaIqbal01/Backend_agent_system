# Skill: rag-chunking-strategy

**Purpose:** Define optimal document chunking strategies for RAG systems
**Category:** RAG (Retrieval-Augmented Generation)
**Version:** 1.0.0
**Status:** Active
**Used By:** RAG Agent
**Created:** 2025-12-31

---

## When to Use

- Designing document ingestion for RAG systems
- Optimizing text chunking for embeddings
- Planning document preprocessing pipelines
- Balancing chunk size vs semantic coherence
- Handling various document types (PDFs, markdown, HTML)

---

## How to Apply

1. Analyze document types and structure
2. Define chunk size based on embedding model limits
3. Choose chunking strategy (fixed, semantic, recursive)
4. Plan overlap strategy for context preservation
5. Define metadata extraction for chunks
6. Plan chunk deduplication strategy

---

## Inputs

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| document_types | array | Types of documents to process | ["pdf", "markdown", "html", "docx"] |
| embedding_model | string | Embedding model being used | "text-embedding-3-small", "all-MiniLM-L6-v2" |
| max_tokens | number | Maximum tokens per chunk | 512, 1024, 2048 |
| use_case | string | RAG use case | "documentation", "chatbot", "search" |

---

## Outputs

```json
{
  "success": true,
  "chunking_strategy": {
    "strategy_type": "recursive_character_text_splitter",
    "configuration": {
      "chunk_size": 1000,
      "chunk_overlap": 200,
      "separators": ["\n\n", "\n", ". ", " ", ""],
      "keep_separator": true
    },
    "preprocessing": {
      "steps": [
        "Remove headers and footers",
        "Normalize whitespace",
        "Extract metadata (title, author, date)",
        "Convert HTML/PDF to plain text",
        "Preserve code blocks intact"
      ]
    },
    "metadata_strategy": {
      "extract_per_chunk": {
        "document_id": "Source document identifier",
        "chunk_index": "Position in document",
        "document_title": "Document title",
        "section": "Section/chapter name",
        "page_number": "Page number (if PDF)",
        "source_url": "Original URL (if web)",
        "timestamp": "Ingestion timestamp"
      }
    },
    "chunk_types": {
      "text": {
        "strategy": "recursive_splitter",
        "chunk_size": 1000,
        "overlap": 200
      },
      "code": {
        "strategy": "language_aware",
        "chunk_size": 1500,
        "overlap": 100,
        "preserve_functions": true
      },
      "tables": {
        "strategy": "preserve_structure",
        "convert_to": "markdown",
        "include_headers": true
      }
    },
    "deduplication": {
      "enabled": true,
      "similarity_threshold": 0.95,
      "method": "embedding_similarity"
    }
  }
}
```

---

## Chunking Strategies

### 1. Fixed-Size Chunking
**Description:** Split text into fixed character/token chunks

**Pros:**
- Simple and fast
- Predictable chunk sizes
- Easy to implement

**Cons:**
- May split sentences mid-way
- No semantic awareness
- Poor context preservation

**When to use:** Simple use cases, uniform documents

**Configuration:**
```json
{
  "strategy": "fixed_size",
  "chunk_size": 1000,
  "chunk_overlap": 200,
  "unit": "characters"
}
```

---

### 2. Recursive Character Text Splitter
**Description:** Recursively split by separators (paragraphs → sentences → words)

**Pros:**
- Preserves document structure
- Semantic awareness
- Better context preservation

**Cons:**
- More complex
- Variable chunk sizes
- Requires tuning

**When to use:** General-purpose RAG, documentation, articles

**Configuration:**
```json
{
  "strategy": "recursive",
  "chunk_size": 1000,
  "chunk_overlap": 200,
  "separators": ["\n\n", "\n", ". ", " ", ""]
}
```

---

### 3. Semantic Chunking
**Description:** Use embeddings to group semantically similar sentences

**Pros:**
- Maximum semantic coherence
- Context-aware splitting
- Better retrieval quality

**Cons:**
- Computationally expensive
- Variable chunk sizes
- Complex implementation

**When to use:** High-quality RAG, research papers, complex documents

**Configuration:**
```json
{
  "strategy": "semantic",
  "similarity_threshold": 0.7,
  "min_chunk_size": 500,
  "max_chunk_size": 2000
}
```

---

### 4. Language-Aware (Code Chunking)
**Description:** Split code while preserving functions, classes

**Pros:**
- Preserves code structure
- Function-level granularity
- Better for code search

**Cons:**
- Language-specific
- Complex parsing
- Requires AST analysis

**When to use:** Code documentation, API references

**Configuration:**
```json
{
  "strategy": "language_aware",
  "language": "python",
  "preserve_functions": true,
  "preserve_classes": true,
  "chunk_size": 1500
}
```

---

## Chunk Size Guidelines

### Embedding Model Limits
```
text-embedding-3-small: 8,191 tokens
text-embedding-3-large: 8,191 tokens
all-MiniLM-L6-v2: 512 tokens
sentence-transformers: 512 tokens
```

**Recommended chunk sizes:**
```
Small models (512 token limit): 400-500 tokens
Medium models (2048 limit): 800-1000 tokens
Large models (8191 limit): 1000-1500 tokens
```

**Token to character ratio:** ~1 token = 4 characters (English)

---

## Chunk Overlap Strategy

### Why Overlap?
- Preserve context across chunks
- Avoid splitting sentences/ideas
- Improve retrieval recall

### Overlap Guidelines
```
Small chunks (< 500 tokens): 10-15% overlap (50-75 tokens)
Medium chunks (500-1000 tokens): 15-20% overlap (100-200 tokens)
Large chunks (> 1000 tokens): 20-25% overlap (200-300 tokens)
```

**Example:**
```
Chunk size: 1000 characters
Overlap: 200 characters

Chunk 1: [0-1000]
Chunk 2: [800-1800]  (overlaps last 200 chars of chunk 1)
Chunk 3: [1600-2600]
```

---

## Document Type Strategies

### PDF Documents
```json
{
  "extract_text": "PyPDF2 or pdfplumber",
  "preserve_layout": true,
  "extract_tables": true,
  "extract_images": false,
  "chunk_strategy": "recursive",
  "metadata": ["page_number", "title", "author"]
}
```

### Markdown Documents
```json
{
  "preserve_headers": true,
  "chunk_by_section": true,
  "code_block_handling": "preserve_intact",
  "chunk_strategy": "header_aware",
  "metadata": ["section", "subsection", "file_path"]
}
```

### HTML Documents
```json
{
  "remove_navigation": true,
  "extract_main_content": true,
  "preserve_links": false,
  "convert_to_markdown": true,
  "chunk_strategy": "recursive",
  "metadata": ["url", "title", "publish_date"]
}
```

### Code Files
```json
{
  "language": "python",
  "preserve_functions": true,
  "include_docstrings": true,
  "chunk_strategy": "language_aware",
  "metadata": ["file_path", "function_name", "class_name"]
}
```

---

## Examples

### Example 1: Documentation RAG System

**Input:**
```json
{
  "document_types": ["markdown", "html"],
  "embedding_model": "text-embedding-3-small",
  "max_tokens": 8191,
  "use_case": "documentation"
}
```

**Output:**
```json
{
  "chunking_strategy": {
    "strategy_type": "recursive_character_text_splitter",
    "configuration": {
      "chunk_size": 1000,
      "chunk_overlap": 200,
      "separators": ["\n\n", "\n", ". "]
    },
    "preprocessing": [
      "Convert HTML to markdown",
      "Extract code blocks",
      "Preserve headers",
      "Normalize whitespace"
    ],
    "metadata": {
      "document_title": "From H1 or <title>",
      "section": "From headers",
      "url": "Source URL",
      "last_updated": "Document timestamp"
    }
  }
}
```

---

### Example 2: Code Search RAG

**Input:**
```json
{
  "document_types": ["python", "javascript"],
  "embedding_model": "all-MiniLM-L6-v2",
  "max_tokens": 512,
  "use_case": "code_search"
}
```

**Output:**
```json
{
  "chunking_strategy": {
    "strategy_type": "language_aware",
    "configuration": {
      "chunk_size": 400,
      "preserve_functions": true,
      "preserve_classes": true,
      "include_docstrings": true
    },
    "metadata": {
      "file_path": "Source file",
      "function_name": "Function being chunked",
      "class_name": "Parent class",
      "language": "python/javascript"
    }
  }
}
```

---

## Best Practices

### DO:
✓ Choose chunk size based on embedding model limits
✓ Use 15-20% overlap for context preservation
✓ Preserve document structure (headers, sections)
✓ Extract rich metadata for filtering
✓ Test chunking strategy with sample documents
✓ Monitor chunk size distribution
✓ Deduplicate similar chunks

### DON'T:
✗ Exceed embedding model token limits
✗ Split mid-sentence (use semantic splitters)
✗ Use zero overlap (loses context)
✗ Ignore document structure
✗ Forget to extract metadata
✗ Use one strategy for all document types
✗ Skip preprocessing steps

---

## Metadata Extraction

### Essential Metadata
```json
{
  "document_id": "unique_identifier",
  "chunk_index": 0,
  "document_title": "User Guide",
  "chunk_text": "The actual chunk content...",
  "source": "docs/user-guide.md"
}
```

### Enhanced Metadata
```json
{
  "document_id": "doc_123",
  "chunk_index": 5,
  "document_title": "API Reference",
  "section": "Authentication",
  "subsection": "JWT Tokens",
  "chunk_text": "JWT tokens expire after...",
  "source": "docs/api/auth.md",
  "url": "https://docs.example.com/api/auth",
  "last_updated": "2025-12-31",
  "tags": ["auth", "jwt", "security"],
  "version": "v2.0"
}
```

---

## Testing Chunking Strategy

- [ ] Chunks stay within token limits
- [ ] No mid-sentence splits
- [ ] Overlap preserves context
- [ ] Metadata extracted correctly
- [ ] Code blocks preserved intact
- [ ] Tables formatted properly
- [ ] Deduplication removes duplicates
- [ ] Chunk distribution is balanced

---

## Changelog

### Version 1.0.0 (2025-12-31)
- Initial skill definition
- Chunking strategies (fixed, recursive, semantic, language-aware)
- Chunk size and overlap guidelines
- Document type strategies
- Metadata extraction patterns

---

**End of Skill Definition**
