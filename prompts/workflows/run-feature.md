# Prompt: Run Feature Implementation

**Purpose:** Execute a backend feature specification by creating a structured implementation plan
**Context:** Use when you have a completed feature specification and need to plan implementation
**Version:** 1.0.0
**Agent:** Backend Orchestrator Agent

---

## Input Requirements

### Required
- **Feature Specification Path:** Path to the feature spec file (e.g., `specs/features/FEAT-XXX-name.md`)
- **Constitution:** Access to `constitution.md` for governance rules

### Optional
- **Target Environment:** Development, Staging, or Production
- **Timeline Constraints:** Any deadlines or milestones
- **Resource Constraints:** Team size, infrastructure limitations

---

## Instructions

### Step 1: Load and Validate Feature Specification

1. Read the feature specification from the provided path
2. Verify specification completeness:
   - [ ] Version and status are defined
   - [ ] Dependencies are listed
   - [ ] Success criteria are clear
   - [ ] Endpoints and services are identified
   - [ ] Performance targets are specified
3. Identify all referenced specs (endpoints, services)

### Step 2: Analyze Feature Components

Extract the following from the feature spec:

**Endpoints:**
- List all API endpoints referenced
- Note which are public vs protected
- Identify HTTP methods and paths

**Services:**
- List all backend services required
- Note service dependencies
- Identify service operations

**Skills:**
- Identify which skills are needed
- Map skills to specific tasks

**Database:**
- List tables required
- Note schema requirements
- Identify indexes needed

**Infrastructure:**
- Cache requirements (Redis, etc.)
- Authentication systems (JWT, etc.)
- External dependencies

### Step 3: Break Down into Tasks

Create atomic tasks following this structure:

**For each major component:**

```
TASK N: [Component Name]
Delegated To: [Sub-Agent Name]
Skills Applied: [Skill1, Skill2, ...]
Priority: Critical | High | Medium | Low
Estimated Effort: High | Medium | Low

Objectives:
- [Clear, measurable objective 1]
- [Clear, measurable objective 2]

Specifications Reference:
- [SPEC:XXX Section Y]

Deliverables:
[What will be produced]

Validation Checklist:
- [ ] [Validation criterion 1]
- [ ] [Validation criterion 2]

Dependencies:
- [Other task IDs or external dependencies]
```

**Typical Task Breakdown:**
1. **Database Schema Setup** → Database Sub-Agent
2. **Service Implementation** → API + Database Sub-Agents
3. **Authentication/Authorization** → Auth Sub-Agent
4. **API Endpoints** → API Sub-Agent
5. **Performance Optimization** → Performance Sub-Agent
6. **Error Handling** → Error Handling Sub-Agent
7. **Testing** → All Sub-Agents

### Step 4: Delegate to Sub-Agents

**Database Sub-Agent:**
- Database schema design
- Migrations
- Query optimization
- Transaction management
- Skills: `db-schema-normalization`, `db-transaction`

**API Sub-Agent:**
- Endpoint implementation
- Request/response handling
- Input validation
- Service orchestration
- Skills: `endpoint-validation`

**Auth Sub-Agent:**
- Authentication mechanisms
- Authorization rules
- Token generation/validation
- Session management
- Skills: `auth-strategy`, `generate-jwt`

**Performance Sub-Agent:**
- Caching strategies
- Query optimization
- Load balancing
- Scalability planning
- Skills: `caching-optimization`

**Error Handling Sub-Agent:**
- Error code standardization
- Logging and monitoring
- Retry logic
- Rate limiting

### Step 5: Apply Skills

Map skills to tasks:

**validate-email** → Input validation tasks
**hash-password** → User authentication tasks
**generate-jwt** → Token generation tasks
**db-transaction** → Database operation tasks
**db-schema-normalization** → Schema design tasks
**caching-optimization** → Performance tasks
**endpoint-validation** → API endpoint tasks
**auth-strategy** → Authorization tasks

### Step 6: Create Implementation Plan

Generate a structured Markdown document with:

**Required Sections:**

1. **Executive Summary**
   - Feature overview
   - Complexity assessment
   - Success criteria
   - Component count

2. **Implementation Strategy**
   - Phase breakdown
   - Critical path identification
   - Parallel work opportunities

3. **Task Breakdown**
   - Detailed tasks (see Step 3 format)
   - Each task with objectives, deliverables, validation

4. **Skills Application Matrix**
   - Table showing skill → task mapping
   - Sub-agent assignments

5. **Dependencies & Prerequisites**
   - Infrastructure requirements
   - Library dependencies
   - Specification references

6. **Implementation Order**
   - Critical path diagram
   - Parallel execution opportunities
   - Recommended sequence

7. **Monitoring & Validation**
   - Metrics to track
   - Success criteria validation
   - Performance benchmarks

8. **Risk Mitigation**
   - Potential risks
   - Mitigation strategies
   - Rollback plans

9. **Token Optimization Notes**
   - Use spec references (SPEC:XXX)
   - Avoid duplication
   - Structured formats

10. **Constitutional Compliance Checklist**
    - Verify spec-driven approach
    - Confirm modularity
    - Validate token efficiency

### Step 7: Validate Plan

Before finalizing, verify:

- [ ] All feature components have corresponding tasks
- [ ] Each task is assigned to appropriate sub-agent
- [ ] Skills are properly applied
- [ ] Dependencies are clear and ordered correctly
- [ ] No implementation code included (plan only)
- [ ] Performance targets are addressed
- [ ] Error handling is comprehensive
- [ ] Testing requirements are defined
- [ ] Constitutional rules are followed

---

## Output Format

**File Name:** `plans/PLAN-[SPEC-ID]-[feature-name].md`

**Example:** `plans/PLAN-FEAT-001-user-management.md`

**Structure:**
```markdown
# Backend Implementation Plan: [Feature Name]

**Feature Spec:** SPEC:[TYPE]-[NUMBER]
**Plan Version:** X.Y.Z
**Created:** YYYY-MM-DD
**Status:** Ready for Implementation | In Progress | Completed
**Orchestrator:** Backend Orchestrator Agent

## Executive Summary
[Overview]

## Implementation Strategy
[Phases and approach]

## Task Breakdown & Delegation

### TASK 1: [Name]
[Details as per Step 3 format]

### TASK 2: [Name]
[Details]

...

## Skills Application Matrix
[Table]

## Dependencies & Prerequisites
[Lists]

## Implementation Order
[Sequence and critical path]

## Monitoring & Validation
[Metrics and success criteria]

## Risk Mitigation
[Risks and mitigation]

## Token Optimization Notes
[Efficiency strategies]

## Constitutional Compliance Checklist
[Verification]

## Next Steps
[Immediate actions]
```

---

## Examples

### Example 1: Simple CRUD Feature

**Input:** `specs/features/FEAT-010-blog-posts.md`

**Output:** Plan with tasks for:
- Database schema (posts table)
- CRUD endpoints (5 endpoints)
- Simple service (basic operations)
- Standard error handling
- Basic tests

**Complexity:** Low
**Tasks:** ~6-7 tasks

### Example 2: Complex Feature with Auth

**Input:** `specs/features/FEAT-001-user-management.md`

**Output:** Plan with tasks for:
- Database schema (users table with indexes)
- User management service (6+ operations)
- Auth service (JWT generation/validation)
- Multiple endpoints (5 endpoints)
- Caching layer
- Performance optimization
- Comprehensive testing

**Complexity:** High
**Tasks:** ~9-10 tasks

### Example 3: Integration Feature

**Input:** `specs/features/FEAT-020-payment-processing.md`

**Output:** Plan with tasks for:
- Payment service integration
- Webhook endpoints
- Transaction management
- Security requirements
- External API communication
- Extensive error handling
- Compliance requirements

**Complexity:** Very High
**Tasks:** ~12-15 tasks

---

## Validation Checklist

Before marking plan as complete:

### Completeness
- [ ] All feature components addressed
- [ ] All endpoints have tasks
- [ ] All services have tasks
- [ ] Database requirements covered
- [ ] Authentication/authorization planned

### Quality
- [ ] Tasks are atomic and clear
- [ ] Deliverables are specific
- [ ] Validation criteria are measurable
- [ ] Dependencies are accurate
- [ ] Sub-agent assignments are appropriate

### Constitutional Compliance
- [ ] Spec-driven (references specs, not duplicates)
- [ ] Modular (tasks are reusable)
- [ ] No implementation code
- [ ] Token efficient (uses references)
- [ ] Skills properly applied
- [ ] Follows governance rules

### Practicality
- [ ] Implementation order is logical
- [ ] Critical path identified
- [ ] Risks addressed
- [ ] Testing included
- [ ] Performance targets specified

---

## Common Pitfalls to Avoid

### ❌ Don't Do This:
- Include actual implementation code
- Duplicate spec content verbatim
- Create overly broad tasks
- Skip error handling tasks
- Forget testing tasks
- Ignore performance requirements
- Miss dependencies
- Assign tasks to wrong sub-agents

### ✅ Do This:
- Reference specs (SPEC:XXX Section Y)
- Create atomic, focused tasks
- Include comprehensive error handling
- Plan for testing from the start
- Address performance proactively
- Map dependencies clearly
- Assign tasks based on sub-agent expertise
- Include validation checklists

---

## Troubleshooting

### Issue: Feature spec is incomplete
**Solution:** Return to spec and complete it before planning implementation

### Issue: Too many dependencies
**Solution:** Consider breaking feature into smaller features or phases

### Issue: Unclear performance requirements
**Solution:** Define performance targets before creating plan

### Issue: Sub-agent responsibilities overlap
**Solution:** Clarify ownership and create clear boundaries in task descriptions

### Issue: Can't determine implementation order
**Solution:** Create dependency graph and identify critical path

---

## Customization

This prompt can be adapted for:

**Different Frameworks:**
- Adjust service patterns for microservices vs monolith
- Modify endpoint structure for GraphQL vs REST
- Adapt database tasks for NoSQL vs SQL

**Different Team Sizes:**
- Larger teams: More granular tasks
- Smaller teams: Combine related tasks
- Solo developer: Prioritize critical path

**Different Timelines:**
- Tight deadline: Focus on MVP tasks first
- Ample time: Include all optimizations
- Phased approach: Break into releases

---

## Next Actions After Plan Creation

1. **Review with stakeholders**
   - Technical lead approval
   - Product owner validation
   - Security review if needed

2. **Assign tasks to teams/agents**
   - Match skills to team members
   - Consider workload distribution
   - Set deadlines per task

3. **Set up tracking**
   - Create tickets/issues for each task
   - Link to implementation plan
   - Track progress

4. **Begin execution**
   - Start with critical path
   - Follow dependencies
   - Validate at each milestone

5. **Update plan as needed**
   - Document deviations
   - Adjust for discovered requirements
   - Keep plan in sync with reality

---

**End of Prompt**
