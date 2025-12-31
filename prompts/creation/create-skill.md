# Prompt: Create Skill

**Purpose:** Define a new reusable skill for the backend agent system
**Context:** Use when creating atomic, reusable units of intelligence for agents
**Version:** 1.0.0

---

## Input Requirements

### Required
- **Skill Name:** Clear, descriptive name (kebab-case)
- **Purpose:** What problem does this skill solve?
- **Agent(s):** Which agents will use this skill?

### Optional
- **Related Skills:** Skills that might be used together
- **Constraints:** Any limitations or requirements

---

## Instructions

### Step 1: Define Skill Name and Purpose

**Naming Conventions:**
- Use **kebab-case**: `validate-email`, `hash-password`
- Be **descriptive**: Name reflects the action
- Avoid **vague names**: No `helper`, `utility`, `process`
- Include **domain prefix** when appropriate: `db-normalize-schema`, `auth-generate-token`

**Purpose Statement:**
- 1-2 sentences describing what the skill does
- Focus on the "what" and "why"
- Be specific but concise

**Output:**
```markdown
# Skill: [skill-name]

**Purpose:** [1-2 sentence description]
**Category:** Validation | Security | Database | Performance | Integration
**Used By:** [Agent names]
```

### Step 2: Describe When and How to Apply

**When to Use:**
- Specific scenarios where this skill is needed
- Conditions that trigger skill application
- Context requirements

**How to Apply:**
- Step-by-step process
- Input → Processing → Output flow
- Any prerequisites or setup needed

**Output:**
```markdown
## When to Use

This skill should be applied when:
- [Scenario 1]
- [Scenario 2]
- [Scenario 3]

## How to Apply

1. [Step 1]
2. [Step 2]
3. [Step 3]

**Prerequisites:**
- [Requirement 1]
- [Requirement 2]
```

### Step 3: Specify Inputs and Outputs

**Input Schema:**
- What data does the skill need?
- Required vs optional inputs
- Input validation rules
- Expected data types

**Output Schema:**
- What does the skill produce?
- Success format
- Error format
- Edge cases

**Output:**
```markdown
## Inputs

### Required
| Parameter | Type | Description | Validation | Example |
|-----------|------|-------------|------------|---------|
| param1 | string | Description | Rules | "example" |

### Optional
| Parameter | Type | Default | Description | Example |
|-----------|------|---------|-------------|---------|
| param2 | boolean | false | Description | true |

## Outputs

### Success
```json
{
  "success": true,
  "result": {
    "field": "value"
  }
}
```

### Error
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Description"
  }
}
```
```

### Step 4: Ensure Reusability

**Check for reusability:**
- Can this skill be used by multiple agents?
- Is it atomic (does one thing well)?
- Is it stateless (no side effects)?
- Can it be composed with other skills?

**Avoid:**
- Feature-specific logic
- Hard-coded values
- Agent-specific assumptions
- Stateful operations

**Promote:**
- Generic, parameterized logic
- Configuration through inputs
- Clear, consistent interfaces
- Composability with other skills

**Output:**
```markdown
## Reusability

**Used By:**
- [Agent 1] for [purpose]
- [Agent 2] for [purpose]
- [Agent 3] for [purpose]

**Composability:**
- Often used with: [skill-1], [skill-2]
- Can be chained: [skill-a] → this-skill → [skill-b]

**Stateless:**
- No side effects beyond explicit outputs
- Same inputs always produce same outputs
- No global state dependencies
```

### Step 5: Add Examples

**Provide concrete examples:**
- Typical use case
- Edge case handling
- Error scenarios
- Integration with agents

**Output:**
```markdown
## Examples

### Example 1: [Typical Use Case]

**Input:**
```json
{
  "param": "value"
}
```

**Process:**
1. [What happens]
2. [Next step]

**Output:**
```json
{
  "success": true,
  "result": { ... }
}
```

### Example 2: [Edge Case]

**Input:**
```json
{
  "param": "edge_value"
}
```

**Output:**
```json
{
  "success": false,
  "error": { ... }
}
```

### Example 3: [Agent Integration]

**Agent:** API Sub-Agent
**Context:** Validating user registration input
**Usage:**
1. Receive registration request
2. Apply `this-skill` to email field
3. If valid, proceed to create user
4. If invalid, return 422 error
```

### Step 6: Define Configuration (if applicable)

If the skill requires configuration:

**Output:**
```markdown
## Configuration

### Parameters
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| config1 | string | "default" | What it does |
| config2 | number | 10 | What it does |

### Environment Variables (if any)
- `SKILL_CONFIG_VAR`: Description

### Constants
- MAX_VALUE: 100
- MIN_VALUE: 1
```

### Step 7: Add Testing Guidelines

**Output:**
```markdown
## Testing

### Unit Tests Required
- [ ] Valid input produces expected output
- [ ] Invalid input produces error
- [ ] Edge case: [describe]
- [ ] Edge case: [describe]

### Test Cases

**Test 1: Valid Input**
```
Input: { param: "valid_value" }
Expected: { success: true, result: ... }
```

**Test 2: Invalid Input**
```
Input: { param: "invalid_value" }
Expected: { success: false, error: ... }
```
```

---

## Output Format

**File Name:** `skills/[skill-name]/skill.md`

**Example:** `skills/validate-email/skill.md`

**Full Structure:**
```markdown
# Skill: [skill-name]

**Purpose:** [Description]
**Category:** [Category]
**Version:** 1.0.0
**Status:** Active | Draft | Deprecated
**Used By:** [Agent names]
**Created:** YYYY-MM-DD
**Last Updated:** YYYY-MM-DD

---

## When to Use

[Scenarios]

---

## How to Apply

[Steps]

---

## Inputs

[Input schema]

---

## Outputs

[Output schema]

---

## Reusability

[Reusability notes]

---

## Examples

[Concrete examples]

---

## Configuration

[Optional configuration]

---

## Testing

[Test cases]

---

## Implementation Notes

[Any important notes for implementers]

---

## Changelog

### Version 1.0.0 (YYYY-MM-DD)
- Initial skill definition

---

**End of Skill Definition**
```

---

## Validation Checklist

Before finalizing skill definition:

- [ ] Name follows kebab-case convention
- [ ] Purpose is clear and specific
- [ ] When/how to use is documented
- [ ] Inputs are fully specified
- [ ] Outputs cover success and error cases
- [ ] Skill is truly reusable (not feature-specific)
- [ ] Skill is atomic (does one thing well)
- [ ] Skill is stateless
- [ ] Examples are provided
- [ ] Test cases are defined
- [ ] Used by at least one agent

---

## Skill Categories

### Validation
Skills that validate data format, content, or rules
- Example: `validate-email`, `validate-phone`, `validate-json`

### Security
Skills related to authentication, authorization, encryption
- Example: `hash-password`, `generate-jwt`, `encrypt-data`

### Database
Skills for database operations and optimization
- Example: `db-transaction`, `db-normalize-schema`, `db-optimize-query`

### Performance
Skills for optimization and caching
- Example: `cache-optimize`, `compress-response`, `batch-requests`

### Integration
Skills for external service integration
- Example: `send-email`, `call-api`, `upload-file`

### Transformation
Skills that transform data from one format to another
- Example: `json-to-xml`, `sanitize-html`, `normalize-phone`

---

## Common Pitfalls to Avoid

### ❌ Don't Do This:
- Create feature-specific skills (`create-user-skill`)
- Include business logic (belongs in services)
- Make skills stateful
- Hard-code configuration values
- Create overlapping skills
- Make skills too complex (do multiple things)

### ✅ Do This:
- Create generic, reusable skills (`validate-email`)
- Keep skills atomic and focused
- Make skills stateless
- Parameterize configuration
- Search for existing skills first
- Compose simple skills for complex operations

---

## Examples by Category

### Example: Validation Skill

```markdown
# Skill: validate-email

**Purpose:** Validate email addresses against RFC 5322 standard
**Category:** Validation
**Used By:** API Sub-Agent, Database Sub-Agent

## When to Use
- Validating user registration input
- Validating profile update data
- Any form that accepts email addresses

## Inputs
- email (string): Email address to validate

## Outputs
- success (boolean)
- valid (boolean): true if email is valid
- error (object): Error details if invalid
```

### Example: Security Skill

```markdown
# Skill: hash-password

**Purpose:** Hash passwords using bcrypt with configurable cost factor
**Category:** Security
**Used By:** Auth Sub-Agent, API Sub-Agent

## When to Use
- Creating new user accounts
- Changing user passwords
- Any password storage operation

## Inputs
- password (string): Plaintext password to hash
- cost_factor (number, default: 12): Bcrypt cost factor

## Outputs
- success (boolean)
- hash (string): Bcrypt hash if successful
- error (object): Error details if failed
```

### Example: Database Skill

```markdown
# Skill: db-normalize-schema

**Purpose:** Analyze and normalize database schemas to 3NF
**Category:** Database
**Used By:** Database Sub-Agent

## When to Use
- Designing new database tables
- Refactoring existing schemas
- Auditing schema quality

## Inputs
- tables (array): Table definitions to normalize
- target_form (string, default: "3NF"): Target normal form

## Outputs
- success (boolean)
- normalized_schema (object): Normalized schema
- recommendations (array): Improvement suggestions
```

---

## Integration with Agents

### How Agents Use Skills

**Pattern:**
```
Agent receives task
    ↓
Agent determines which skills are needed
    ↓
Agent applies skills in order
    ↓
Agent uses skill outputs in deliverables
```

**Example:**
```
API Sub-Agent receives: "Create user registration endpoint"
    ↓
API Sub-Agent applies:
    1. endpoint-validation skill → defines validation rules
    2. Calls Auth Sub-Agent
       → Auth Sub-Agent applies hash-password skill
    3. Calls Database Sub-Agent
       → Database Sub-Agent applies db-transaction skill
    ↓
API Sub-Agent consolidates skill outputs into endpoint spec
```

---

## Skill Composition

Skills can be composed for complex operations:

**Example: User Registration**
```
validate-email (input: email)
    ↓
validate-password-strength (input: password)
    ↓
hash-password (input: validated_password)
    ↓
db-transaction (input: user_data_with_hash)
    ↓
generate-jwt (input: created_user)
```

---

## Next Steps After Creation

1. **Create skill directory**: `skills/[skill-name]/`
2. **Create skill definition**: `skills/[skill-name]/skill.md`
3. **Add examples**: `skills/[skill-name]/examples.md` (optional)
4. **Add tests**: `skills/[skill-name]/tests.md` (optional)
5. **Update agents** that will use this skill
6. **Update skills README**: `skills/README.md`
7. **Test skill** with example scenarios

---

**End of Prompt**
