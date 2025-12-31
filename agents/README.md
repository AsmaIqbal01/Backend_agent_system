# Backend Agent System

**Version:** 1.0.0
**Last Updated:** 2025-12-31
**Status:** Active

---

## Overview

This directory contains all agent definitions for the backend agent system. The system follows a hierarchical orchestration model with one orchestrator agent and multiple specialized sub-agents.

---

## Agent Hierarchy

```
Backend Orchestrator Agent
│
├── Database Sub-Agent
│   └── Skills: db-schema-normalization, db-transaction
│
├── API Sub-Agent
│   └── Skills: endpoint-validation
│
├── Auth Sub-Agent
│   └── Skills: auth-strategy, generate-jwt, hash-password
│
├── Performance Sub-Agent
│   └── Skills: caching-optimization
│
└── Error Handling Sub-Agent
    └── Skills: (uses standard patterns)
```

---

## Agent Catalog

### 1. Backend Orchestrator Agent
**Type:** Orchestrator
**Path:** `agents/backend-orchestrator/agent.md`
**Purpose:** Primary coordination agent that receives user requests, delegates to sub-agents, and consolidates results

**Responsibilities:**
- Parse user intent
- Load and analyze feature specifications
- Delegate tasks to specialized sub-agents
- Coordinate multi-step workflows
- Consolidate results
- Ensure constitutional compliance

**When to Use:**
- Starting any backend development workflow
- Running feature implementation plans
- Coordinating multiple sub-agents
- High-level task orchestration

---

### 2. Database Sub-Agent
**Type:** Sub-Agent
**Path:** `agents/database/agent.md`
**Purpose:** Handles all database-related operations including schema design, migrations, and query optimization

**Responsibilities:**
- Design database schemas (tables, columns, types)
- Create database migrations (up and down)
- Define indexes for performance
- Specify database constraints
- Design queries for CRUD operations
- Plan transaction boundaries

**Skills Applied:**
- `db-schema-normalization`: Ensure normalized schema design
- `db-transaction`: Manage atomic database operations

**When to Use:**
- Creating new database tables
- Designing database schema
- Writing migration scripts
- Optimizing database queries
- Planning transaction logic

---

### 3. API Sub-Agent
**Type:** Sub-Agent
**Path:** `agents/api/agent.md`
**Purpose:** Handles API endpoint design, request/response schemas, and input validation

**Responsibilities:**
- Design API endpoint routes
- Define request/response schemas
- Specify input validation rules
- Plan endpoint implementation flow
- Orchestrate service layer calls

**Skills Applied:**
- `endpoint-validation`: Define input validation logic

**When to Use:**
- Creating new API endpoints
- Defining request/response formats
- Specifying validation rules
- Planning endpoint implementation

---

### 4. Auth Sub-Agent
**Type:** Sub-Agent
**Path:** `agents/auth/agent.md`
**Purpose:** Handles authentication, authorization, password security, and security strategy

**Responsibilities:**
- Design authentication mechanisms (JWT, sessions)
- Define authorization rules (RBAC, ACL)
- Plan password hashing strategies
- Specify token generation/validation
- Define security controls

**Skills Applied:**
- `auth-strategy`: Define authentication approach
- `generate-jwt`: Create JWT specifications
- `hash-password`: Define password hashing requirements

**When to Use:**
- Implementing authentication
- Defining authorization rules
- Securing endpoints
- Planning token strategies
- Implementing security controls

---

### 5. Performance Sub-Agent
**Type:** Sub-Agent
**Path:** `agents/performance/agent.md`
**Purpose:** Handles performance optimization including caching, query optimization, and scalability

**Responsibilities:**
- Design caching strategies
- Define cache keys, TTLs, invalidation
- Optimize database queries
- Plan for scaling (horizontal/vertical)
- Define performance targets

**Skills Applied:**
- `caching-optimization`: Design optimal caching strategies

**When to Use:**
- Implementing caching layers
- Optimizing slow queries
- Planning for scalability
- Meeting performance SLAs
- Reducing infrastructure costs

---

### 6. Error Handling Sub-Agent
**Type:** Sub-Agent
**Path:** `agents/error-handling/agent.md`
**Purpose:** Handles error code standardization, logging, monitoring, retry logic, and rate limiting

**Responsibilities:**
- Define standardized error codes
- Specify logging requirements
- Design retry logic
- Plan rate limiting
- Define monitoring and alerts

**Skills Applied:**
- (Uses standard error handling patterns)

**When to Use:**
- Defining error responses
- Implementing logging
- Setting up rate limiting
- Planning retry logic
- Creating monitoring alerts

---

## Delegation Rules

### Backend Orchestrator Delegates To:

| Task Type | Delegate To | Reason |
|-----------|-------------|--------|
| Database schema | Database Sub-Agent | Specialized in data layer |
| API endpoints | API Sub-Agent | Specialized in API design |
| Authentication | Auth Sub-Agent | Specialized in security |
| Caching | Performance Sub-Agent | Specialized in optimization |
| Error codes | Error Handling Sub-Agent | Specialized in error strategy |

### Sub-Agents May Collaborate:

- **API + Database**: For service implementation that needs both API and database expertise
- **API + Auth**: For endpoints that require authentication/authorization
- **Database + Performance**: For query optimization with caching

### Sub-Agents Must NOT:

- Invoke other sub-agents directly (only Orchestrator can do this)
- Operate outside their defined scope
- Bypass specification requirements
- Write implementation code (specs and plans only)

---

## Communication Format

### Request Format (To Agent)
```json
{
  "task": "task-type",
  "spec_reference": "SPEC:XXX Section Y",
  "requirements": {
    "key": "value"
  }
}
```

### Response Format (From Agent)
```json
{
  "success": true | false,
  "deliverables": { ... } | null,
  "error": { ... } | null
}
```

---

## Skills Matrix

| Skill | Sub-Agent(s) | Purpose |
|-------|--------------|---------|
| `db-schema-normalization` | Database | Ensure normalized database schemas |
| `db-transaction` | Database | Define transaction boundaries |
| `endpoint-validation` | API | Validate API request inputs |
| `auth-strategy` | Auth | Define authentication approach |
| `generate-jwt` | Auth | Specify JWT token structure |
| `hash-password` | Auth | Define password hashing |
| `caching-optimization` | Performance | Design caching strategies |

---

## Usage Examples

### Example 1: Running a Feature

**Workflow:**
```
User Request
    ↓
Backend Orchestrator
    ↓
Load Feature Spec (SPEC:FEAT-001)
    ↓
Delegate to Sub-Agents:
    → Database Sub-Agent (schema + queries)
    → API Sub-Agent (endpoints)
    → Auth Sub-Agent (authentication)
    → Performance Sub-Agent (caching)
    → Error Handling Sub-Agent (error codes)
    ↓
Consolidate Results
    ↓
Generate Implementation Plan
```

### Example 2: Creating a New Endpoint

**Workflow:**
```
Backend Orchestrator
    ↓
API Sub-Agent
    → Design endpoint route
    → Define request/response schemas
    → Specify validation rules
    → Apply endpoint-validation skill
    ↓
Auth Sub-Agent (if protected endpoint)
    → Define authorization rules
    → Specify token requirements
    ↓
Error Handling Sub-Agent
    → Define error codes for this endpoint
    ↓
Backend Orchestrator
    → Consolidate into endpoint specification
```

---

## Creating New Agents

To create a new agent, follow these steps:

1. **Use the Create Agent Prompt:**
   - Path: `prompts/creation/create-agent.md`
   - Follow the 7-step process

2. **Create Agent Directory:**
   ```bash
   mkdir agents/new-agent-name
   ```

3. **Create Agent Definition:**
   - File: `agents/new-agent-name/agent.md`
   - Use the template from create-agent prompt

4. **Define Agent Scope:**
   - File: `agents/new-agent-name/scope.md` (optional)
   - Document detailed scope boundaries

5. **Add Examples:**
   - File: `agents/new-agent-name/examples.md` (optional)
   - Provide usage examples

6. **Update This README:**
   - Add new agent to catalog
   - Update hierarchy diagram
   - Update delegation rules if needed

---

## Agent Governance

### Constitutional Compliance

All agents must:
- ✅ Follow spec-driven workflow
- ✅ Operate within defined scope
- ✅ Reference specifications (not duplicate)
- ✅ Be modular and reusable
- ✅ Optimize for token efficiency
- ✅ Not write implementation code

### Quality Standards

All agent definitions must include:
- ✅ Clear purpose statement
- ✅ Defined responsibilities (must/must not/may)
- ✅ Interaction specifications
- ✅ Input/output formats
- ✅ Operational guidelines
- ✅ Examples
- ✅ Changelog

### Review Process

Before activating an agent:
1. Verify no overlap with existing agents
2. Confirm scope is clear and bounded
3. Validate interactions are well-defined
4. Ensure constitutional compliance
5. Test with example scenarios

---

## Troubleshooting

### Problem: Task assigned to wrong agent

**Solution:** Review delegation rules and scope boundaries. May need to clarify agent responsibilities.

### Problem: Agents' scopes overlap

**Solution:** Refine scope definitions. Consider if one agent should be absorbed into another or split differently.

### Problem: Agent needs capabilities outside its scope

**Solution:** Either expand scope (with justification) or delegate to appropriate agent.

### Problem: New task doesn't fit any agent

**Solution:** Create new specialized agent or expand existing agent's scope if closely related.

---

## Directory Structure

```
agents/
├── README.md                          # This file
│
├── backend-orchestrator/
│   └── agent.md                       # Orchestrator definition
│
├── database/
│   └── agent.md                       # Database agent definition
│
├── api/
│   └── agent.md                       # API agent definition
│
├── auth/
│   └── agent.md                       # Auth agent definition
│
├── performance/
│   └── agent.md                       # Performance agent definition
│
└── error-handling/
    └── agent.md                       # Error handling agent definition
```

---

## Next Steps

1. **Review agent definitions** to understand each agent's role
2. **Follow delegation rules** when orchestrating workflows
3. **Use create-agent prompt** to add new agents as needed
4. **Maintain scope boundaries** to prevent overlap
5. **Update documentation** when agents evolve

---

**End of README**
