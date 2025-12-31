# Backend Skills Library

**Version:** 1.0.0
**Last Updated:** 2025-12-31
**Status:** Active

---

## Overview

This directory contains all reusable skills for the backend agent system. Skills are atomic, stateless units of intelligence that agents apply to accomplish specific tasks.

---

## Skill Catalog

### Validation Skills

#### 1. validate-email
**Path:** `skills/validate-email/skill.md`
**Purpose:** Validate email addresses against RFC 5322 standard
**Used By:** API Sub-Agent, Database Sub-Agent
**Category:** Validation

---

### Security Skills

#### 2. hash-password
**Path:** `skills/hash-password/skill.md`
**Purpose:** Hash passwords using bcrypt with configurable cost factor
**Used By:** Auth Sub-Agent, API Sub-Agent
**Category:** Security

#### 3. generate-jwt
**Path:** `skills/generate-jwt/skill.md`
**Purpose:** Generate JWT tokens with specified claims and expiration
**Used By:** Auth Sub-Agent
**Category:** Security

#### 4. auth-strategy
**Path:** `skills/auth-strategy/skill.md`
**Purpose:** Define comprehensive authentication and authorization strategies
**Used By:** Auth Sub-Agent
**Category:** Security

---

### Database Skills

#### 5. db-transaction
**Path:** `skills/db-transaction/skill.md`
**Purpose:** Define transaction boundaries for atomic database operations
**Used By:** Database Sub-Agent, API Sub-Agent
**Category:** Database

#### 6. db-schema-normalization
**Path:** `skills/db-schema-normalization/skill.md`
**Purpose:** Analyze and normalize database schemas to 3NF
**Used By:** Database Sub-Agent
**Category:** Database

---

### Performance Skills

#### 7. caching-optimization
**Path:** `skills/caching-optimization/skill.md`
**Purpose:** Design optimal caching strategies for data access patterns
**Used By:** Performance Sub-Agent
**Category:** Performance

---

### API Skills

#### 8. endpoint-validation
**Path:** `skills/endpoint-validation/skill.md`
**Purpose:** Define input validation rules for API endpoints
**Used By:** API Sub-Agent
**Category:** Validation

---

### Error Handling Skills

#### 9. error-standardization
**Path:** `skills/error-standardization/skill.md`
**Purpose:** Standardize error codes, formats, and responses
**Used By:** Error Handling Agent
**Category:** Error Handling

---

### Testing Skills

#### 10. test-case-generation
**Path:** `skills/test-case-generation/skill.md`
**Purpose:** Generate comprehensive test cases for backend systems
**Used By:** Testing Agent
**Category:** Testing

---

### Additional Security Skills

#### 11. security-validation
**Path:** `skills/security-validation/skill.md`
**Purpose:** Validate security requirements and identify vulnerabilities
**Used By:** Auth Agent
**Category:** Security

---

### RAG Skills

#### 12. rag-chunking-strategy
**Path:** `skills/rag-chunking-strategy/skill.md`
**Purpose:** Define optimal document chunking strategies for RAG systems
**Used By:** RAG Agent
**Category:** RAG

#### 13. embedding-lifecycle
**Path:** `skills/embedding-lifecycle/skill.md`
**Purpose:** Design embedding generation, storage, and management strategies
**Used By:** RAG Agent
**Category:** RAG

#### 14. retrieval-optimization
**Path:** `skills/retrieval-optimization/skill.md`
**Purpose:** Optimize retrieval strategies for RAG systems
**Used By:** RAG Agent
**Category:** RAG

---

## Skills by Category

### Validation (2 skills)
- `validate-email` - Email format validation
- `endpoint-validation` - API input validation

### Security (4 skills)
- `hash-password` - Password hashing
- `generate-jwt` - JWT token generation
- `auth-strategy` - Authentication strategy design
- `security-validation` - Security vulnerability detection

### Database (2 skills)
- `db-transaction` - Transaction management
- `db-schema-normalization` - Schema normalization

### Performance (1 skill)
- `caching-optimization` - Caching strategy design

### Error Handling (1 skill)
- `error-standardization` - Error response standardization

### Testing (1 skill)
- `test-case-generation` - Test case generation

### RAG (3 skills)
- `rag-chunking-strategy` - Document chunking for embeddings
- `embedding-lifecycle` - Embedding generation and management
- `retrieval-optimization` - Retrieval strategy optimization

---

## Skills by Agent

### API Agent Uses:
- `validate-email`
- `endpoint-validation`
- `db-transaction` (via collaboration with Database Agent)

### Auth Agent Uses:
- `hash-password`
- `generate-jwt`
- `auth-strategy`
- `security-validation`

### Database Agent Uses:
- `db-transaction`
- `db-schema-normalization`
- `validate-email` (for email column validation)

### Performance Agent Uses:
- `caching-optimization`

### Error Handling Agent Uses:
- `error-standardization`

### Testing Agent Uses:
- `test-case-generation`

### RAG Agent Uses:
- `rag-chunking-strategy`
- `embedding-lifecycle`
- `retrieval-optimization`

---

## How to Use Skills

### Pattern 1: Direct Application
```
Agent receives task
    ↓
Agent identifies required skill
    ↓
Agent applies skill with inputs
    ↓
Agent uses skill output in deliverable
```

### Pattern 2: Skill Composition
```
Agent chains multiple skills:
    validate-email → hash-password → db-transaction
```

### Pattern 3: Conditional Application
```
IF condition THEN apply skill-a ELSE apply skill-b
```

---

## Creating New Skills

**Step 1:** Use the create-skill prompt
```
Path: prompts/creation/create-skill.md
```

**Step 2:** Create skill directory
```bash
mkdir skills/new-skill-name
```

**Step 3:** Create skill definition
```
File: skills/new-skill-name/skill.md
```

**Step 4:** Optional: Add examples and tests
```
File: skills/new-skill-name/examples.md
File: skills/new-skill-name/tests.md
```

**Step 5:** Update this README

---

## Skill Principles

### Atomic
- Each skill does ONE thing well
- No business logic (belongs in services)
- Single responsibility

### Stateless
- No side effects beyond explicit outputs
- Same inputs → same outputs
- No global state dependencies

### Reusable
- Used by multiple agents
- Not feature-specific
- Parameterized for flexibility

### Composable
- Can be chained with other skills
- Clear input/output contracts
- No hidden dependencies

---

## Quick Reference

| Skill | Input | Output | Time |
|-------|-------|--------|------|
| `validate-email` | email (string) | valid (boolean) | ~1ms |
| `hash-password` | password (string), cost (number) | hash (string) | ~150ms |
| `generate-jwt` | user (object), expiry (number) | token (string) | ~10ms |
| `auth-strategy` | requirements (object) | strategy (object) | ~100ms |
| `db-transaction` | operations (array) | transaction (object) | ~10ms |
| `db-schema-normalization` | tables (array) | schema (object) | ~50ms |
| `caching-optimization` | access_patterns (object) | cache_strategy (object) | ~100ms |
| `endpoint-validation` | endpoint_spec (object) | validation_rules (object) | ~20ms |

---

**End of README**
