# Backend Prompts Library

**Version:** 1.0.0
**Last Updated:** 2025-12-31
**Status:** Complete

---

## Overview

This directory contains all prompts for the backend agent system. Prompts guide workflows, creation, and review processes.

---

## Prompt Categories

### 1. Workflow Prompts (`/workflows`)
Guide multi-step processes and feature execution

### 2. Creation Prompts (`/creation`)
Templates for creating new artifacts

### 3. Review Prompts (`/review`)
Quality assurance and validation

---

## Prompt Catalog

### Workflow Prompts

#### run-feature.md
**Purpose:** Execute a backend feature specification by creating implementation plans
**When to use:** After feature spec is complete, ready for implementation planning
**Outputs:** Structured implementation plan (plans/PLAN-XXX.md)
**Complexity:** Full detailed guide

#### run-feature-quick.md
**Purpose:** Quick reference for running features
**When to use:** When you're familiar with the process
**Outputs:** Same as run-feature.md
**Complexity:** Condensed reference

#### EXAMPLE-run-feature-usage.md
**Purpose:** Demonstrate how to use run-feature prompts
**When to use:** Learning the system, need examples
**Outputs:** Understanding of workflow
**Complexity:** Educational examples

---

### Creation Prompts

#### create-agent.md
**Purpose:** Create new backend agent definitions
**When to use:** Adding new specialized agents to the system
**Outputs:** Agent definition file (agents/agent-name/agent.md)
**Process:** 7-step agent creation workflow

#### create-skill.md
**Purpose:** Create new reusable skills
**When to use:** Adding atomic capabilities for agents to use
**Outputs:** Skill definition file (skills/skill-name/skill.md)
**Process:** 7-step skill creation workflow

#### generate-migration.md
**Purpose:** Generate database migration steps
**When to use:** Database schema changes needed
**Outputs:** Migration documentation (up and down steps)
**Process:** Schema comparison and migration planning

#### generate-test-plan.md
**Purpose:** Create comprehensive test plans
**When to use:** After specifications complete, before testing
**Outputs:** Test plan documentation with test cases
**Process:** Test case generation for all test types

---

### Review Prompts

#### review-backend.md
**Purpose:** Review backend plans, specs, and implementations
**When to use:** After generating plans or completing work
**Outputs:** Review report with findings and recommendations
**Focus:** Constitutional compliance, technical quality, agent usage

#### review-security.md
**Purpose:** Security-focused review of backend systems
**When to use:** During or after implementation planning
**Outputs:** Security review report with vulnerabilities and recommendations
**Focus:** Authentication, authorization, data security, OWASP Top 10

---

## Quick Usage Guide

### Running a Feature
```
1. Locate feature spec: specs/features/FEAT-XXX-name.md
2. Apply prompt: prompts/workflows/run-feature.md
3. Output generated: plans/PLAN-FEAT-XXX-name.md
```

### Creating an Agent
```
1. Apply prompt: prompts/creation/create-agent.md
2. Follow 7 steps to define agent
3. Output generated: agents/new-agent/agent.md
```

### Creating a Skill
```
1. Apply prompt: prompts/creation/create-skill.md
2. Follow 7 steps to define skill
3. Output generated: skills/new-skill/skill.md
```

### Reviewing Work
```
1. Choose review type: backend or security
2. Apply appropriate prompt
3. Output generated: Review report with findings
```

---

## Prompt Structure

All prompts follow this structure:

```markdown
# Prompt: [Name]

**Purpose:** [What it does]
**Context:** [When to use]
**Version:** X.Y.Z

---

## Input Requirements
[What you need to provide]

---

## Instructions
[Step-by-step process]

---

## Output Format
[What you'll get]

---

## Examples
[Concrete examples]

---

## Validation Checklist
[How to verify success]
```

---

## Prompts by Use Case

### Starting a New Feature
1. `workflows/run-feature.md` - Generate implementation plan
2. `review/review-backend.md` - Review the plan
3. `review/review-security.md` - Security review

### Extending the System
1. `creation/create-agent.md` - Add new agent
2. `creation/create-skill.md` - Add new skill
3. `review/review-backend.md` - Review definitions

### Database Changes
1. `creation/generate-migration.md` - Plan migrations
2. `review/review-backend.md` - Review migration plan

### Testing
1. `creation/generate-test-plan.md` - Create test plan
2. Execute tests
3. `review/review-backend.md` - Review test coverage

---

## Best Practices

### Using Prompts

**DO:**
✓ Read the entire prompt before using
✓ Provide all required inputs
✓ Follow the step-by-step instructions
✓ Use examples as reference
✓ Validate output against checklist

**DON'T:**
✗ Skip steps in the process
✗ Modify prompts inline (create new versions)
✗ Ignore validation checklists
✗ Use outdated prompt versions

### Creating New Prompts

**When to create:**
- Repeatable workflow identified
- Pattern used multiple times
- Complex process needs documentation
- Quality checks needed

**Template:**
1. Define clear purpose
2. Document input requirements
3. Provide step-by-step instructions
4. Show output format
5. Include examples
6. Add validation checklist

---

## Prompt Versioning

Prompts follow semantic versioning (MAJOR.MINOR.PATCH):

**PATCH (X.Y.1):** Typo fixes, clarifications
**MINOR (X.1.0):** New examples, additional guidance
**MAJOR (1.0.0):** Significant changes to process or output

---

## Directory Structure

```
prompts/
├── README.md                          # This file
│
├── workflows/
│   ├── run-feature.md                 # Full feature execution
│   ├── run-feature-quick.md           # Quick reference
│   └── EXAMPLE-run-feature-usage.md   # Usage examples
│
├── creation/
│   ├── create-agent.md                # Agent creation
│   ├── create-skill.md                # Skill creation
│   ├── generate-migration.md          # Database migrations
│   └── generate-test-plan.md          # Test planning
│
└── review/
    ├── review-backend.md              # Backend review
    └── review-security.md             # Security review
```

---

## Customization

Prompts can be customized for:
- **Organization-specific patterns**
- **Technology stack requirements**
- **Team workflows**
- **Quality standards**

To customize:
1. Copy prompt to new file (e.g., `run-feature-custom.md`)
2. Modify as needed
3. Update version to 1.0.0-custom
4. Document changes in changelog

---

**End of README**
