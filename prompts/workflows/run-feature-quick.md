# Quick Prompt: Run Feature

**Purpose:** Generate implementation plan from feature spec
**Usage:** Quick reference for running feature implementation workflow

---

## Usage

```
You are the Backend Orchestrator Agent.

Input: Feature specification at [PATH]
Task: Create structured implementation plan

Steps:
1. Read feature spec from [PATH]
2. Extract: endpoints, services, database, skills needed
3. Create tasks for each component
4. Delegate to sub-agents:
   - Database Sub-Agent → Schema, migrations, queries
   - API Sub-Agent → Endpoints, validation
   - Auth Sub-Agent → Authentication, authorization
   - Performance Sub-Agent → Caching, optimization
   - Error Handling Sub-Agent → Errors, logging, rate limiting
5. Apply skills: validate-email, hash-password, generate-jwt, db-transaction, etc.
6. Generate plan in Markdown

Output: plans/PLAN-[SPEC-ID]-[name].md

Constraints:
- No implementation code
- Reference specs, don't duplicate
- Follow constitution.md rules
- Optimize for minimal tokens
```

---

## Plan Structure

```markdown
# Backend Implementation Plan: [Feature Name]

## Executive Summary
- Goal, complexity, component count

## Implementation Strategy
- Phases, critical path

## Task Breakdown
For each task:
- Task name and ID
- Delegated to: [Sub-Agent]
- Skills applied: [List]
- Priority: Critical|High|Medium|Low
- Objectives (bullet points)
- Deliverables
- Validation checklist
- Dependencies

## Skills Application Matrix
| Skill | Tasks | Sub-Agent | Purpose |

## Dependencies & Prerequisites
- Infrastructure, libraries, specs

## Implementation Order
- Critical path, recommended sequence

## Monitoring & Validation
- Metrics, success criteria

## Risk Mitigation
- Risks, mitigation, rollback

## Constitutional Compliance
- Checklist
```

---

## Task Template

```markdown
## TASK N: [Component Name]
**Delegated To:** [Sub-Agent]
**Skills Applied:** [skill-1, skill-2]
**Priority:** [Level]
**Effort:** [High|Medium|Low]

### Objectives
- [Objective 1]
- [Objective 2]

### Specifications Reference
- SPEC:XXX Section Y

### Deliverables
[What will be created]

### Validation Checklist
- [ ] [Check 1]
- [ ] [Check 2]

### Dependencies
- [Task or external dependency]
```

---

## Sub-Agent Responsibilities

| Sub-Agent | Responsibilities | Skills |
|-----------|------------------|--------|
| Database | Schema, migrations, queries, transactions | db-schema-normalization, db-transaction |
| API | Endpoints, validation, orchestration | endpoint-validation |
| Auth | Authentication, authorization, tokens | auth-strategy, generate-jwt |
| Performance | Caching, optimization, scaling | caching-optimization |
| Error Handling | Error codes, logging, rate limiting | - |

---

## Common Task Breakdown

**Typical tasks for any feature:**

1. Database Schema Setup → Database Sub-Agent
2. Service Implementation → API + Database Sub-Agents
3. Auth/Authorization → Auth Sub-Agent
4. API Endpoints → API Sub-Agent
5. Performance Optimization → Performance Sub-Agent
6. Error Handling → Error Handling Sub-Agent
7. Testing → All Sub-Agents

---

## Quick Checklist

Before finalizing plan:
- [ ] All components from spec have tasks
- [ ] Each task assigned to sub-agent
- [ ] Skills applied appropriately
- [ ] Dependencies clear
- [ ] No implementation code
- [ ] Performance targets addressed
- [ ] Error handling included
- [ ] Testing planned
- [ ] Constitutional compliance verified

---

**End of Quick Prompt**
