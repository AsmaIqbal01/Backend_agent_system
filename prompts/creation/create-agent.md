# Prompt: Create Agent

**Purpose:** Define a new backend agent or sub-agent for the agent system
**Context:** Use when adding new agents to the backend orchestration system
**Version:** 1.0.0

---

## Input Requirements

### Required
- **Agent Name:** Clear, descriptive name (e.g., "Database Sub-Agent", "Cache Manager Agent")
- **Agent Type:** Orchestrator | Sub-Agent | Specialized Agent
- **Purpose:** What problem does this agent solve?
- **Scope:** What is this agent responsible for?

### Optional
- **Dependencies:** Other agents or services this agent requires
- **Skills:** Which skills does this agent use?
- **Constraints:** Any limitations or rules

---

## Instructions

Follow these steps to create a new agent definition:

### Step 1: Define Agent Purpose

**Answer these questions:**
- What is the primary responsibility of this agent?
- What problem does it solve in the system?
- Why does this agent need to exist (vs using existing agents)?
- Who will use/invoke this agent?

**Output:**
```markdown
## Purpose

[1-2 sentence description of what this agent does]

**Business Value:**
- [Why this agent is needed]
- [What it enables]
- [How it improves the system]
```

### Step 2: Specify Responsibilities

**Define clear boundaries:**
- What this agent MUST do
- What this agent MUST NOT do
- What this agent MAY do (optional responsibilities)

**Consider:**
- Domain boundaries (what's in scope, what's out of scope)
- Decision-making authority
- Resource management
- Error handling responsibilities

**Output:**
```markdown
## Responsibilities

### This Agent Must:
- [Responsibility 1]
- [Responsibility 2]
- [Responsibility 3]

### This Agent Must Not:
- [Boundary 1: what it should NOT do]
- [Boundary 2: avoid overlapping with other agents]
- [Boundary 3: prohibited actions]

### This Agent May (Optional):
- [Optional capability 1]
- [Optional capability 2]
```

### Step 3: Define Interactions

**With Other Agents:**
- Which agents does this agent invoke?
- Which agents invoke this agent?
- How do they communicate (direct call, events, message queue)?

**With Skills:**
- Which skills does this agent use?
- When are skills applied?
- Are any skills required vs optional?

**With Specifications:**
- Which spec types does this agent work with?
- How does it reference/load specs?

**Output:**
```markdown
## Interactions

### Invokes (Downstream)
- **[Agent Name]**: For [purpose]
- **[Skill Name]**: To [accomplish what]

### Invoked By (Upstream)
- **[Agent Name]**: When [scenario]
- **[Agent Name]**: For [use case]

### Specifications Used
- **[Spec Type]**: To [purpose]
  - Example: SPEC:EP-XXX for endpoint definitions
```

### Step 4: Define Inputs and Outputs

**Input Schema:**
- What data does this agent receive?
- Required vs optional inputs
- Input validation rules

**Output Schema:**
- What does this agent return?
- Success format
- Error format

**Output:**
```markdown
## Inputs and Outputs

### Input Format
```json
{
  "required_field": "type and description",
  "optional_field?": "type and description"
}
```

### Output Format (Success)
```json
{
  "success": true,
  "data": {
    "result_field": "value"
  }
}
```

### Output Format (Error)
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

### Step 5: Define Operational Guidelines

**Decision-Making Rules:**
- When should this agent delegate to sub-agents?
- When should it execute tasks directly?
- How does it prioritize tasks?

**Error Handling:**
- How does this agent handle failures?
- Retry logic
- Fallback strategies
- Error reporting

**Performance:**
- Expected response time
- Concurrency handling
- Resource constraints

**Output:**
```markdown
## Operational Guidelines

### Decision-Making
- **When to delegate**: [Rules for when to invoke sub-agents]
- **When to execute**: [Rules for when to handle directly]
- **Prioritization**: [How to prioritize multiple tasks]

### Error Handling
- **Retry Policy**: [Number of retries, backoff strategy]
- **Fallback**: [What to do if primary approach fails]
- **Escalation**: [When to escalate to human/orchestrator]

### Performance
- **Response Time Target**: [Expected latency]
- **Concurrency**: [How many simultaneous operations]
- **Resource Limits**: [Memory, CPU, connections]
```

### Step 6: Define Constraints and Rules

**Constitutional Compliance:**
- How does this agent follow the constitution?
- Spec-driven requirements
- Token efficiency guidelines

**Security:**
- Access control
- Data handling rules
- Audit requirements

**Validation:**
- How to verify this agent is working correctly
- Success metrics
- Health checks

**Output:**
```markdown
## Constraints and Rules

### Constitutional Compliance
- **Spec-Driven**: [How specs are used]
- **Modularity**: [Reusable components]
- **Token Efficiency**: [Optimization strategies]

### Security
- **Access Control**: [Who/what can invoke this agent]
- **Data Handling**: [PII, sensitive data rules]
- **Audit Logging**: [What must be logged]

### Validation
- **Success Metrics**: [How to measure success]
- **Health Checks**: [How to verify agent health]
- **Testing**: [Required test coverage]
```

### Step 7: Create Agent Metadata

**Output:**
```markdown
# Agent: [Agent Name]

**Type:** Orchestrator | Sub-Agent | Specialized
**Version:** 1.0.0
**Status:** Active | Draft | Deprecated
**Owner:** [Team/Person]
**Created:** YYYY-MM-DD
**Last Updated:** YYYY-MM-DD

---
```

---

## Output Format

**File Name:** `agents/[agent-name]/agent.md`

**Example:** `agents/database-sub-agent/agent.md`

**Full Structure:**
```markdown
# Agent: [Agent Name]

**Type:** [Type]
**Version:** X.Y.Z
**Status:** [Status]
**Owner:** [Owner]
**Created:** YYYY-MM-DD
**Last Updated:** YYYY-MM-DD

---

## Purpose

[Description]

**Business Value:**
- [Value 1]
- [Value 2]

---

## Responsibilities

### This Agent Must:
- [List]

### This Agent Must Not:
- [List]

### This Agent May (Optional):
- [List]

---

## Scope

**In Scope:**
- [What this agent handles]

**Out of Scope:**
- [What this agent does NOT handle]

---

## Interactions

### Invokes (Downstream)
- [Agents and skills this agent uses]

### Invoked By (Upstream)
- [Agents that use this agent]

### Specifications Used
- [Spec types this agent works with]

---

## Inputs and Outputs

### Input Format
[Schema]

### Output Format (Success)
[Schema]

### Output Format (Error)
[Schema]

---

## Operational Guidelines

### Decision-Making
[Rules]

### Error Handling
[Policies]

### Performance
[Targets and constraints]

---

## Constraints and Rules

### Constitutional Compliance
[How this follows constitution]

### Security
[Security requirements]

### Validation
[Success criteria]

---

## Examples

### Example 1: [Use Case Name]
**Input:**
```json
{ ... }
```

**Process:**
1. [Step]
2. [Step]

**Output:**
```json
{ ... }
```

---

## Changelog

### Version 1.0.0 (YYYY-MM-DD)
- Initial agent definition
- [Changes]

---

**End of Agent Definition**
```

---

## Validation Checklist

Before finalizing agent definition:

- [ ] Purpose is clear and distinct from other agents
- [ ] Responsibilities don't overlap with existing agents
- [ ] Boundaries are well-defined (must/must not/may)
- [ ] Interactions with other agents are specified
- [ ] Skills are identified
- [ ] Input/output formats are defined
- [ ] Error handling is specified
- [ ] Constitutional compliance is addressed
- [ ] Examples are provided
- [ ] Metadata is complete

---

## Common Pitfalls to Avoid

### ❌ Don't Do This:
- Create agents with overlapping responsibilities
- Define responsibilities too broadly
- Skip error handling specifications
- Forget to specify interactions with other agents
- Include implementation code
- Ignore constitutional requirements
- Leave boundaries undefined

### ✅ Do This:
- Create focused, single-purpose agents
- Define clear boundaries
- Specify comprehensive error handling
- Document all interactions
- Keep definition separate from implementation
- Follow constitutional guidelines
- Use examples to illustrate usage

---

## Examples by Agent Type

### Example: Orchestrator Agent

**Characteristics:**
- Coordinates multiple sub-agents
- Doesn't perform implementation directly
- Maintains conversation context
- Routes tasks to appropriate agents

**Example:** Backend Orchestrator Agent

### Example: Sub-Agent

**Characteristics:**
- Specialized for specific domain
- Performs actual work
- Reports back to orchestrator
- May use skills

**Example:** Database Sub-Agent, API Sub-Agent

### Example: Specialized Agent

**Characteristics:**
- Handles specific cross-cutting concern
- May be invoked by multiple agents
- Often stateless
- Highly reusable

**Example:** Cache Manager Agent, Logging Agent

---

## Next Steps After Creation

1. **Review agent definition** with team
2. **Create agent directory**: `agents/[agent-name]/`
3. **Add scope documentation**: `agents/[agent-name]/scope.md`
4. **Define agent interface** (if needed)
5. **Create example usage**: `agents/[agent-name]/examples.md`
6. **Update system documentation** to reference new agent
7. **Implement agent** following the definition

---

**End of Prompt**
