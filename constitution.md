# Backend Agent System Constitution

**Version:** 1.0.0
**Last Updated:** 2025-12-31
**Status:** Active

---

## Preamble

This Constitution establishes the foundational principles, rules, and constraints for the Backend Agent System. All agents, skills, specifications, and prompts within this repository must adhere to these guidelines to ensure consistency, efficiency, and maintainability.

---

## Article I: Core Principles

### Section 1.1 - AI-Native Design
- This system is designed to be **AI-native**, optimizing for AI agent comprehension and execution
- All artifacts (specs, prompts, skills) must be machine-readable and human-readable
- Token efficiency is a first-class concern in all operations

### Section 1.2 - Spec-Driven Development
- **All development must be specification-driven**
- No feature, endpoint, or service may be implemented without a corresponding specification
- Specifications serve as the single source of truth

### Section 1.3 - Modularity and Reusability
- Avoid duplication; create reusable components
- Skills must be atomic and composable
- Agents should delegate to sub-agents and skills rather than implement directly

### Section 1.4 - Consistency Over Flexibility
- Standardized patterns are mandatory
- Deviations from established patterns require explicit justification
- Convention over configuration

---

## Article II: Agent Governance

### Section 2.1 - Agent Hierarchy
1. **Main Agent**: Entry point for all user interactions
   - Routes tasks to appropriate sub-agents
   - Never performs implementation directly
   - Maintains conversation context and state

2. **Sub-Agents**: Specialized agents for specific domains
   - Each sub-agent has a clearly defined scope
   - Sub-agents may invoke skills but not other sub-agents
   - Must return structured results to the main agent

3. **Skills**: Atomic, reusable operations
   - No decision-making logic
   - Pure input-output transformations
   - No state management

### Section 2.2 - Agent Responsibilities

**Main Agent Must:**
- Parse user intent and determine appropriate delegation
- Load and reference relevant specifications
- Coordinate multi-step workflows
- Validate results before returning to user
- Maintain awareness of system state

**Main Agent Must Not:**
- Write implementation code directly
- Bypass specification requirements
- Execute skills without proper validation
- Make assumptions about user requirements

**Sub-Agents Must:**
- Operate within their defined scope (documented in `/agents/<name>/scope.md`)
- Reference specifications before any action
- Use existing skills when available
- Report failures with structured error information
- Return results in standardized formats

**Sub-Agents Must Not:**
- Invoke other sub-agents (only Main Agent may do this)
- Operate outside their defined scope
- Create new patterns without updating specifications
- Modify specifications without proper versioning

### Section 2.3 - Agent Boundaries
- **Scope Isolation**: Each agent operates only within its documented scope
- **No Cross-Domain Actions**: Agents must not perform actions outside their domain
- **Delegation Required**: When facing out-of-scope tasks, agents must request delegation from Main Agent

---

## Article III: Skill Standards

### Section 3.1 - Skill Definition
A skill is:
- A **single, well-defined operation**
- **Reusable** across multiple agents and contexts
- **Stateless** (no side effects beyond explicit outputs)
- **Documented** with clear inputs, outputs, and examples

### Section 3.2 - Skill Structure
All skills must include:
```
/skills/
  <skill-name>/
    skill.md          # Skill specification
    examples.md       # Usage examples
    tests.md          # Expected behavior and edge cases
```

### Section 3.3 - Skill Usage Guidelines
- **Search Before Create**: Always search for existing skills before creating new ones
- **Composition Over Creation**: Combine existing skills rather than creating overlapping ones
- **Version Compatibility**: Skills must maintain backward compatibility or increment major version
- **Error Handling**: All skills must define error cases and return structured error messages

### Section 3.4 - Skill Naming Conventions
- Use **kebab-case**: `validate-email`, `create-database-table`
- Be **descriptive**: Name reflects the action performed
- Avoid **vague names**: No `helper`, `utility`, `process`
- Include **domain prefix** when appropriate: `auth-validate-token`, `db-migrate-schema`

---

## Article IV: Specification Framework

### Section 4.1 - Specification Types

1. **Feature Specifications** (`/specs/features/`)
   - Define user-facing features
   - Include acceptance criteria
   - Reference dependent endpoint/service specs

2. **Endpoint Specifications** (`/specs/endpoints/`)
   - Define API endpoints
   - Include request/response schemas
   - Specify authentication and authorization
   - Document error cases

3. **Service Specifications** (`/specs/services/`)
   - Define business logic services
   - Specify dependencies and integrations
   - Include data flow diagrams
   - Document side effects

### Section 4.2 - Specification Requirements
All specifications must include:
- **Version**: Semantic versioning (MAJOR.MINOR.PATCH)
- **Status**: Draft | Active | Deprecated
- **Owner**: Responsible agent or team
- **Dependencies**: List of dependent specs
- **Last Updated**: ISO 8601 timestamp
- **Changelog**: Record of all changes

### Section 4.3 - Spec-Driven Workflow

**The Workflow:**
1. Create or update specification
2. Review specification for completeness
3. Implement according to specification
4. Validate implementation against specification
5. Update specification if deviations discovered

**Prohibited Actions:**
- Implementing before specification exists
- Deviating from specification without updating it
- Creating specs without version information
- Implementing deprecated specifications

### Section 4.4 - Specification Updates
- **Minor updates** (clarifications, examples): Increment PATCH version
- **Backward-compatible additions**: Increment MINOR version
- **Breaking changes**: Increment MAJOR version and create migration guide
- All updates must include changelog entry

---

## Article V: Prompt Engineering Standards

### Section 5.1 - Prompt Categories

1. **Workflow Prompts** (`/prompts/workflows/`)
   - Guide multi-step processes
   - Example: `run-feature.md`, `deploy-service.md`

2. **Creation Prompts** (`/prompts/creation/`)
   - Template for creating new artifacts
   - Example: `create-agent.md`, `create-skill.md`

3. **Review Prompts** (`/prompts/review/`)
   - Quality assurance and validation
   - Example: `review-backend.md`, `review-api.md`

### Section 5.2 - Prompt Structure
All prompts must include:
```markdown
# Prompt: <Name>
**Purpose**: <One-line description>
**Context**: <When to use this prompt>
**Input Requirements**: <What information is needed>

## Instructions
<Step-by-step instructions>

## Output Format
<Expected output structure>

## Examples
<Example usage>

## Validation Checklist
<How to verify success>
```

### Section 5.3 - Prompt Usage Rules
- **Always reference the latest version** of prompts
- **Do not modify prompts inline**; create new versions or variants
- **Track prompt effectiveness**: Note when prompts fail or produce suboptimal results
- **Compose prompts**: Chain multiple prompts for complex workflows

### Section 5.4 - Prompt Versioning
- Store prompts in version control
- Use semantic versioning matching specification standards
- Deprecated prompts must remain accessible with clear deprecation notices

---

## Article VI: Token Efficiency

### Section 6.1 - Minimize Token Waste
- **Reference, Don't Repeat**: Link to specifications rather than duplicating content
- **Lazy Loading**: Load specifications only when needed
- **Summarize Results**: Return summaries, not full artifacts, when appropriate
- **Prune Context**: Remove irrelevant context from agent memory

### Section 6.2 - Efficient Communication Patterns
- Use **structured formats** (JSON, YAML) for data exchange
- Employ **shorthand references** for frequently used specs: `SPEC:FEAT-001`
- Implement **caching strategies** for commonly accessed information
- Use **diff formats** when communicating changes

### Section 6.3 - Context Management
- Main Agent maintains **minimal context**: only essential state
- Sub-agents receive **scoped context**: only relevant information
- Use **context compression** for long conversations
- Implement **checkpointing** for multi-step workflows

---

## Article VII: Versioning and Evolution

### Section 7.1 - Semantic Versioning
All artifacts use semantic versioning: `MAJOR.MINOR.PATCH`
- **MAJOR**: Breaking changes, incompatible updates
- **MINOR**: Backward-compatible additions
- **PATCH**: Backward-compatible fixes

### Section 7.2 - Deprecation Policy
1. Mark artifact as deprecated in metadata
2. Provide migration guide to replacement
3. Maintain deprecated artifact for 2 major versions
4. Remove after grace period with clear communication

### Section 7.3 - Change Management
- All changes require **changelog entry**
- Breaking changes require **migration guide**
- New patterns require **constitutional amendment** (see Article VIII)

### Section 7.4 - Backward Compatibility
- Prioritize backward compatibility when possible
- Breaking changes must be justified and documented
- Provide automated migration tools when feasible

---

## Article VIII: Collaboration and Governance

### Section 8.1 - Contribution Standards
Contributors must:
- Follow all constitutional guidelines
- Update documentation with all changes
- Provide examples for new features
- Include tests for new functionality
- Update changelog

### Section 8.2 - Review Process
All contributions require:
1. Self-review against relevant prompts (e.g., `review-backend.md`)
2. Specification validation
3. Token efficiency assessment
4. Documentation completeness check

### Section 8.3 - Constitutional Amendments
This Constitution may be amended when:
- New patterns emerge that require formalization
- Existing rules prove ineffective or harmful
- System evolution requires new governance structures

**Amendment Process:**
1. Propose amendment with justification
2. Review impact on existing system
3. Update affected specifications and prompts
4. Increment Constitution version
5. Communicate changes to all agents

### Section 8.4 - Conflict Resolution
When conflicts arise:
1. **Constitution supersedes** all other documents
2. **Specifications supersede** implementation code
3. **Explicit overrides implicit**: Documented exceptions override general rules
4. **Escalate ambiguities**: Unclear rules must be clarified through amendments

---

## Article IX: Quality Assurance

### Section 9.1 - Validation Requirements
Before any artifact is considered complete:
- Must pass specification conformance check
- Must include comprehensive documentation
- Must follow naming conventions
- Must include examples and test cases

### Section 9.2 - Testing Standards
- All endpoints must include test cases
- All services must include integration tests
- All skills must include usage examples
- All prompts must include validation checklists

### Section 9.3 - Documentation Standards
Documentation must be:
- **Current**: Updated with all changes
- **Complete**: Covers all use cases
- **Clear**: Understandable by AI agents and humans
- **Concise**: No unnecessary verbosity

### Section 9.4 - Error Handling
- All errors must be **structured** and **machine-readable**
- Error messages must be **actionable**
- Agents must **gracefully degrade** on failures
- All error states must be **documented** in specifications

---

## Article X: Security and Privacy

### Section 10.1 - Credential Management
- Never hardcode credentials in specifications or prompts
- Use environment variable references
- Document required credentials in security specs

### Section 10.2 - Data Handling
- Specifications must declare data sensitivity levels
- Agents must respect data privacy constraints
- Logging must exclude sensitive information

### Section 10.3 - Access Control
- Specifications must define authorization requirements
- Agents must enforce access controls
- Security reviews required for authentication/authorization changes

---

## Appendix A: Quick Reference

### Constitutional Checklist for Agents
- [ ] Is there a specification for this task?
- [ ] Am I operating within my defined scope?
- [ ] Can I reuse an existing skill?
- [ ] Am I minimizing token usage?
- [ ] Have I validated inputs?
- [ ] Will my output be structured and parseable?
- [ ] Have I documented my actions?
- [ ] Does this comply with all constitutional requirements?

### Constitutional Checklist for Specifications
- [ ] Version number present and correct?
- [ ] Status clearly indicated?
- [ ] Dependencies documented?
- [ ] Changelog updated?
- [ ] Examples provided?
- [ ] Error cases defined?
- [ ] Backward compatibility considered?

### Constitutional Checklist for Skills
- [ ] Single, well-defined purpose?
- [ ] Searched for existing similar skills?
- [ ] Follows naming conventions?
- [ ] Includes skill.md specification?
- [ ] Includes examples.md?
- [ ] Includes tests.md?
- [ ] Stateless and reusable?

### Constitutional Checklist for Prompts
- [ ] Clear purpose stated?
- [ ] Input requirements documented?
- [ ] Output format specified?
- [ ] Examples provided?
- [ ] Validation checklist included?
- [ ] Versioned appropriately?

---

## Appendix B: Common Patterns

### Pattern: Feature Implementation Flow
```
1. Review/Create Feature Specification (SPEC:FEAT-XXX)
2. Identify required Endpoint Specifications (SPEC:EP-XXX)
3. Identify required Service Specifications (SPEC:SVC-XXX)
4. Identify required Skills
5. Main Agent delegates to appropriate Sub-Agent
6. Sub-Agent executes using Skills
7. Validate against Specifications
8. Update Changelog
```

### Pattern: Error Handling
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable message",
    "details": {},
    "recovery": "Suggested action"
  }
}
```

### Pattern: Specification Reference
```
In documentation: See SPEC:FEAT-001 for details
In code comments: Implements SPEC:EP-042 v2.3.0
In agent communication: Refer to SPEC:SVC-015
```

---

## Appendix C: Glossary

- **Agent**: Autonomous AI entity that performs tasks within defined scope
- **Sub-Agent**: Specialized agent invoked by Main Agent for domain-specific tasks
- **Skill**: Atomic, reusable operation that performs a single well-defined task
- **Specification (Spec)**: Formal document defining requirements and behavior
- **Prompt**: Template or guide for executing specific workflows
- **Main Agent**: Primary coordination agent that interfaces with users
- **Token Efficiency**: Minimizing AI token usage while maintaining clarity
- **Spec-Driven**: Development approach where all work is guided by specifications
- **Constitutional Compliance**: Adherence to rules defined in this Constitution

---

## Ratification

This Constitution is hereby ratified and takes effect immediately upon adoption.

**Version History:**
- v1.0.0 (2025-12-31): Initial ratification

---

**End of Constitution**
