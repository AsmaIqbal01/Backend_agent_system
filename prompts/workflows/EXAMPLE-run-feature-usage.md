# Example: How to Use "Run Feature" Prompt

**Date:** 2025-12-31
**Purpose:** Demonstrate how to use the run-feature prompt with actual examples

---

## Method 1: Using the Full Prompt

### Step 1: Locate Feature Specification
```bash
# List available feature specs
ls specs/features/

# Output: FEAT-001-user-management.md
```

### Step 2: Read and Apply the Prompt

**Reference:** `prompts/workflows/run-feature.md`

**Input to Agent:**
```
I want to create an implementation plan for the User Management feature.

Use the prompt at: prompts/workflows/run-feature.md
Feature spec: specs/features/FEAT-001-user-management.md

Please execute the workflow and generate the implementation plan.
```

### Step 3: Agent Execution

The agent will:
1. Read `prompts/workflows/run-feature.md` (the prompt instructions)
2. Read `specs/features/FEAT-001-user-management.md` (the feature spec)
3. Follow the 7 steps in the prompt
4. Generate `plans/PLAN-FEAT-001-user-management.md`

### Step 4: Review Output

**Generated File:** `plans/PLAN-FEAT-001-user-management.md`

**Contains:**
- Executive summary
- 9 tasks broken down
- Sub-agent assignments
- Skills application matrix
- Implementation order
- Validation criteria

---

## Method 2: Using the Quick Prompt

### Step 1: Use Quick Reference

**Reference:** `prompts/workflows/run-feature-quick.md`

**Input to Agent:**
```
Execute run-feature-quick prompt on specs/features/FEAT-001-user-management.md
```

### Step 2: Agent Execution

The agent reads the quick prompt and executes the condensed workflow.

**Same output as Method 1, just faster to reference.**

---

## Method 3: Direct Execution (Inline)

### Copy the prompt content directly into your message:

```
You are the Backend Orchestrator Agent.

Task: Create implementation plan for specs/features/FEAT-001-user-management.md

Steps:
1. Read the feature spec
2. Extract: endpoints, services, database, skills
3. Create tasks for each component
4. Delegate to sub-agents (Database, API, Auth, Performance, Error Handling)
5. Apply skills (validate-email, hash-password, generate-jwt, db-transaction, etc.)
6. Generate plan in plans/PLAN-FEAT-001-user-management.md

Constraints:
- No implementation code
- Reference specs, don't duplicate
- Follow constitution.md
- Optimize for minimal tokens
```

---

## Example Output Breakdown

### From FEAT-001-user-management.md

**Feature Components Identified:**
- 5 API endpoints
- 2 services
- 1 database table
- 4 skills needed

**Tasks Created:**

#### TASK 1: Database Schema Setup
```markdown
**Delegated To:** Database Sub-Agent
**Skills Applied:** db-schema-normalization
**Priority:** Critical

Objectives:
- Create users table
- Add indexes for email, username
- Create migration scripts

Deliverables:
- 001_create_users_table.sql
- Up and down migrations

Validation:
- [ ] Table created with all columns
- [ ] Indexes verified
- [ ] Migration tested
```

#### TASK 2: User Management Service
```markdown
**Delegated To:** API + Database Sub-Agents
**Skills Applied:** validate-email, hash-password, db-transaction
**Priority:** Critical

Objectives:
- Implement 6 operations (create, get, update, delete, validate, etc.)
- Handle password hashing (bcrypt, cost 12)
- Implement caching (Redis, 5min TTL)

Operations:
1. createUser() - with email validation and password hashing
2. getUserById() - with caching
3. getUserByEmail() - for authentication
4. updateUser() - with cache invalidation
5. deleteUser() - soft delete
6. validateCredentials() - for login
```

#### TASK 3: Auth Service
```markdown
**Delegated To:** Auth Sub-Agent
**Skills Applied:** generate-jwt
**Priority:** Critical

Objectives:
- Generate JWT tokens (1 hour expiry)
- Verify JWT tokens
- Handle token expiration

Operations:
1. generateToken() - create JWT with user claims
2. verifyToken() - validate and decode JWT
```

#### TASK 4-6: API Endpoints
```markdown
**Delegated To:** API Sub-Agent
**Skills Applied:** endpoint-validation

Tasks:
- TASK 4: POST /api/v1/users/register
- TASK 5: POST /api/v1/users/login
- TASK 6: GET/PUT/DELETE /api/v1/users/:id
```

#### TASK 7: Performance Optimization
```markdown
**Delegated To:** Performance Sub-Agent
**Skills Applied:** caching-optimization

Objectives:
- Redis caching (5min TTL)
- Connection pooling (20-50 connections)
- Query optimization
- Meet targets: < 200ms registration, < 150ms login
```

#### TASK 8: Error Handling
```markdown
**Delegated To:** Error Handling Sub-Agent

Objectives:
- 9 error codes (USER_EXISTS, INVALID_CREDENTIALS, etc.)
- Standardized error format
- Rate limiting (5 login attempts/min)
- Retry logic (3 attempts for DB errors)
```

#### TASK 9: Testing
```markdown
**Delegated To:** All Sub-Agents

Test Types:
- Unit tests (> 80% coverage)
- Integration tests (all flows)
- Performance tests (1000 concurrent users)
- Security tests (SQL injection, XSS, etc.)
```

---

## Real-World Usage Scenarios

### Scenario 1: New Feature Development

**Situation:** Product team delivers new feature spec

**Workflow:**
```
1. Product → Creates FEAT-XXX-feature-name.md
2. Tech Lead → Reviews spec for completeness
3. Backend Orchestrator Agent → Runs "run-feature" prompt
4. Output → Implementation plan generated
5. Team → Reviews plan, assigns tasks
6. Development → Begins implementation
```

### Scenario 2: Existing Feature Refactoring

**Situation:** Need to refactor user management

**Workflow:**
```
1. Update FEAT-001-user-management.md (increment version)
2. Run "run-feature" prompt on updated spec
3. Generate new plan: PLAN-FEAT-001-user-management-v2.md
4. Compare with original plan
5. Identify changes needed
6. Execute refactoring tasks
```

### Scenario 3: Multi-Feature Project

**Situation:** Building a complete system

**Workflow:**
```
1. Create feature specs:
   - FEAT-001-user-management.md
   - FEAT-002-authentication.md
   - FEAT-003-blog-posts.md
   - FEAT-004-comments.md

2. Run prompt on each:
   - PLAN-FEAT-001-user-management.md
   - PLAN-FEAT-002-authentication.md
   - PLAN-FEAT-003-blog-posts.md
   - PLAN-FEAT-004-comments.md

3. Identify cross-feature dependencies
4. Create master implementation timeline
5. Execute in dependency order
```

---

## Tips for Best Results

### Before Running Prompt

✅ **Ensure feature spec is complete:**
- All sections filled out
- Dependencies identified
- Performance targets defined
- Success criteria clear

✅ **Check dependencies exist:**
- Referenced endpoint specs available (or will be created)
- Referenced service specs available (or will be created)
- Database infrastructure planned

✅ **Verify constitutional compliance:**
- Spec follows governance rules
- Version and status set correctly
- Skills identified

### During Execution

✅ **Provide context:**
```
Feature: User Management
Environment: Greenfield project (no existing code)
Timeline: 2 weeks for implementation
Team: 3 backend developers
Tech Stack: Node.js, PostgreSQL, Redis
```

✅ **Specify constraints:**
```
Constraints:
- Must use existing auth library (passport.js)
- Database schema cannot break existing tables
- Must maintain backward compatibility with v1 API
```

### After Plan Generation

✅ **Review for completeness:**
- All feature components have tasks
- Dependencies are accurate
- Timeline is realistic
- Resource allocation makes sense

✅ **Adapt as needed:**
- Add team-specific details
- Adjust for your tech stack
- Incorporate organizational patterns
- Update with discovered requirements

---

## Customization Examples

### Example 1: Microservices Architecture

**Modify task delegation:**
```markdown
TASK 2: User Service (Microservice)
**Delegated To:** User Service Team
**Deployment:** Separate container/service

Instead of single service, plan for:
- Service boundary definition
- API contract between services
- Service discovery integration
- Inter-service communication
```

### Example 2: GraphQL Instead of REST

**Modify endpoint tasks:**
```markdown
TASK 4: GraphQL Schema Definition
**Delegated To:** API Sub-Agent

Instead of REST endpoints:
- Define GraphQL types
- Create resolvers
- Plan mutations and queries
- Schema stitching if needed
```

### Example 3: Serverless Architecture

**Modify infrastructure tasks:**
```markdown
TASK 1: Lambda Function Setup
**Delegated To:** Infrastructure Team

Instead of traditional server:
- Function definitions
- API Gateway integration
- DynamoDB table design
- IAM roles and permissions
```

---

## Validation: How to Know It Worked

### ✅ Success Indicators

**Plan Quality:**
- Tasks are atomic and clear
- Dependencies form a valid DAG (no cycles)
- All feature components addressed
- Sub-agent assignments make sense
- Skills are appropriately applied

**Completeness:**
- Every endpoint has implementation task
- Every service has implementation task
- Database schema is planned
- Error handling is comprehensive
- Testing is included

**Practicality:**
- Implementation order is logical
- Tasks can be executed independently (where possible)
- Validation criteria are measurable
- Timeline is achievable

**Constitutional Compliance:**
- No implementation code in plan
- References specs instead of duplicating
- Follows modular principles
- Token-efficient format

### ❌ Red Flags (Need to Revise)

- Tasks are too broad ("Implement everything")
- Missing critical components (no error handling, no tests)
- Dependencies are circular
- Sub-agent assignments don't match expertise
- Skills not applied where needed
- Implementation code included in plan
- Duplicate spec content verbatim

---

## Troubleshooting

### Problem: Generated plan is too generic

**Solution:**
- Provide more context about tech stack
- Specify organizational constraints
- Include team structure in input
- Reference existing system patterns

### Problem: Tasks are too granular

**Solution:**
- Request higher-level task grouping
- Combine related tasks
- Focus on major components first
- Add sub-tasks within larger tasks

### Problem: Missing important considerations

**Solution:**
- Review feature spec for completeness
- Add missing sections to spec first
- Re-run prompt on updated spec
- Manually add missing tasks to plan

### Problem: Wrong sub-agent assignments

**Solution:**
- Clarify sub-agent responsibilities in context
- Update prompt with team structure
- Manually reassign in generated plan
- Create feedback for prompt improvement

---

## Next Steps After Using This Example

1. **Try it yourself:**
   - Choose a feature spec
   - Run the prompt
   - Review the output

2. **Customize for your team:**
   - Adapt task structure
   - Modify sub-agent assignments
   - Add team-specific sections

3. **Create your own prompts:**
   - Use run-feature.md as template
   - Add your organization's patterns
   - Incorporate lessons learned

4. **Build your workflow:**
   - Integrate with project management
   - Link to CI/CD pipeline
   - Track actual vs planned progress

---

**End of Example**
