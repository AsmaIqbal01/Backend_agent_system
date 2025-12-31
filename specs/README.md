# Backend Specifications - Quick Reference

**Version:** 1.0.0
**Last Updated:** 2025-12-31

---

## Overview

This directory contains all backend specifications following the constitutional spec-driven workflow. All implementations must be based on approved specifications.

---

## Directory Structure

```
specs/
├── README.md                      # This file
├── TEMPLATE-BACKEND-SPEC.md       # Universal specification template
├── features/                      # Feature specifications
│   └── FEAT-XXX-name.md
├── endpoints/                     # API endpoint specifications
│   └── EP-XXX-name.md
└── services/                      # Service specifications
    └── SVC-XXX-name.md
```

---

## Specification Types

### 1. Feature Specifications (`/specs/features/`)
**Purpose:** Define user-facing features and capabilities

**When to use:**
- New user-facing functionality
- Major system features
- Multi-component features

**Key sections to focus on:**
- Goal / Purpose (Section 1)
- Success Criteria (Section 1.3)
- Dependencies (Section 8)
- Use Cases (Appendix C)

**Example:** `FEAT-001-user-registration.md`

---

### 2. Endpoint Specifications (`/specs/endpoints/`)
**Purpose:** Define individual API endpoints

**When to use:**
- New REST API endpoints
- GraphQL queries/mutations
- WebSocket events

**Key sections to focus on:**
- API Contract (Section 3)
- Authentication & Authorization (Section 5)
- Error Handling (Section 7)
- Testing Requirements (Section 9)

**Example:** `EP-001-create-user.md`

---

### 3. Service Specifications (`/specs/services/`)
**Purpose:** Define backend services and business logic

**When to use:**
- Business logic components
- Data processing services
- Background jobs
- Integration services

**Key sections to focus on:**
- Inputs and Outputs (Section 2)
- Database Interactions (Section 4)
- Performance Considerations (Section 6)
- Dependencies (Section 8)

**Example:** `SVC-001-user-management.md`

---

## How to Create a New Specification

### Step 1: Choose the Right Type
- **Feature:** User-facing capability → Use Feature Spec
- **API Endpoint:** HTTP/REST endpoint → Use Endpoint Spec
- **Service/Logic:** Backend processing → Use Service Spec

### Step 2: Copy the Template
```bash
cp TEMPLATE-BACKEND-SPEC.md features/FEAT-XXX-your-feature.md
```

### Step 3: Fill Required Metadata
- Update version (start at 0.1.0 for drafts)
- Set status to "Draft"
- Assign owner (agent/team)
- Generate Spec ID (SPEC:FEAT-XXX, SPEC:EP-XXX, or SPEC:SVC-XXX)

### Step 4: Complete Relevant Sections
**For Features:**
- Focus on: 1 (Goal), 2 (Inputs/Outputs), 8 (Dependencies), Appendix C (Use Cases)
- Optional: 3 (if has direct API), 4 (if has direct DB access)

**For Endpoints:**
- Focus on: 1 (Goal), 2 (I/O), 3 (API Contract), 5 (Auth), 7 (Errors)
- Optional: 4 (if direct DB queries), 6 (if performance critical)

**For Services:**
- Focus on: 1 (Goal), 2 (I/O), 4 (Database), 6 (Performance), 8 (Dependencies)
- Optional: 3 (if exposes API), 5 (if has auth logic)

### Step 5: Remove Irrelevant Sections
- Mark sections as "N/A" or remove them if not applicable
- Keep the structure clean and focused

### Step 6: Add Examples
- Always include concrete examples in Section 3.4 (API) or Appendix C (Use Cases)
- Use realistic data

### Step 7: Review Against Constitution
Use the Constitutional Checklist (constitution.md, Appendix A):
- [ ] Version number present and correct?
- [ ] Status clearly indicated?
- [ ] Dependencies documented?
- [ ] Examples provided?
- [ ] Error cases defined?

---

## Specification ID Conventions

### Format
`SPEC:{TYPE}-{NUMBER}`

### Types
- **FEAT:** Feature specification
- **EP:** Endpoint specification
- **SVC:** Service specification

### Numbering
- Start at 001
- Increment sequentially
- Zero-pad to 3 digits

### Examples
- `SPEC:FEAT-001` - First feature spec
- `SPEC:EP-042` - 42nd endpoint spec
- `SPEC:SVC-015` - 15th service spec

---

## Versioning Rules

### Semantic Versioning: MAJOR.MINOR.PATCH

**PATCH (0.0.X):** Backward-compatible fixes
- Typo corrections
- Clarifications
- Additional examples
- **Action:** Update spec, increment patch

**MINOR (0.X.0):** Backward-compatible additions
- New optional fields
- Additional endpoints (for features)
- New error codes
- Performance improvements
- **Action:** Update spec, increment minor, reset patch

**MAJOR (X.0.0):** Breaking changes
- Removed fields
- Changed data types
- Changed behavior
- Renamed endpoints
- **Action:** Create new spec or increment major, reset minor/patch, add migration guide

### Status Transitions
```
Draft (0.x.x) → Review → Active (1.0.0) → Deprecated → Removed
```

---

## Cross-Referencing Specifications

### In Markdown
```markdown
See SPEC:FEAT-001 for the overall feature definition.
This endpoint implements SPEC:EP-042 v2.3.0.
Depends on SPEC:SVC-015 for user validation.
```

### In Code Comments
```javascript
// Implements SPEC:EP-042 v2.3.0
// See: /specs/endpoints/EP-042-create-user.md
```

### In Dependencies Section
```markdown
## 8. Dependencies

### 8.1 Upstream Dependencies
| Dependency | Type | Spec Reference | Version |
|------------|------|----------------|---------|
| User Service | Internal | SPEC:SVC-015 | v1.2.0 |
```

---

## Quick Reference: Section Guide

| Section | Feature Spec | Endpoint Spec | Service Spec |
|---------|--------------|---------------|--------------|
| 1. Goal/Purpose | ✓ Required | ✓ Required | ✓ Required |
| 2. Inputs/Outputs | ✓ Required | ✓ Required | ✓ Required |
| 3. API Contract | Optional | ✓ Required | Optional |
| 4. Database | Optional | Optional | ✓ Required |
| 5. Auth | If applicable | ✓ Required | If applicable |
| 6. Performance | If critical | If critical | ✓ Recommended |
| 7. Error Handling | ✓ Recommended | ✓ Required | ✓ Required |
| 8. Dependencies | ✓ Required | ✓ Recommended | ✓ Required |
| 9. Testing | ✓ Required | ✓ Required | ✓ Required |

---

## Common Patterns

### Pattern 1: Simple CRUD Endpoint
**Template sections to use:**
- Metadata
- 1. Goal (brief)
- 2. Inputs/Outputs
- 3. API Contract (focus on 3.1-3.3)
- 5. Auth (basic role check)
- 7. Error Handling (standard errors)

### Pattern 2: Complex Business Logic Service
**Template sections to use:**
- Metadata
- 1. Goal (detailed)
- 2. Inputs/Outputs (complex schemas)
- 4. Database (multiple queries, transactions)
- 6. Performance (optimization strategies)
- 7. Error Handling (detailed error scenarios)
- 8. Dependencies (multiple services)

### Pattern 3: User-Facing Feature
**Template sections to use:**
- Metadata
- 1. Goal (user perspective)
- 2. Inputs/Outputs
- 8. Dependencies (list all endpoint/service specs)
- Appendix C. Use Cases (detailed user flows)

---

## Best Practices

### DO
✓ Start with a clear, concise goal
✓ Provide concrete examples for all schemas
✓ Define all error cases
✓ Document all dependencies
✓ Keep specs up-to-date with implementation
✓ Version specs appropriately
✓ Remove or mark irrelevant sections as N/A

### DON'T
✗ Include implementation code
✗ Make specs overly verbose
✗ Skip error handling definitions
✗ Forget to update version numbers
✗ Leave outdated information
✗ Create specs without examples
✗ Deviate from template structure

---

## Validation Checklist

Before marking a spec as "Active", verify:

- [ ] All required sections completed
- [ ] Version set to 1.0.0 or higher
- [ ] Status set to "Active"
- [ ] All examples use realistic data
- [ ] All error cases documented
- [ ] All dependencies listed
- [ ] Testing requirements defined
- [ ] Changelog includes this version
- [ ] Cross-references are valid
- [ ] Constitutional compliance checked

---

## Getting Help

**For questions about:**
- **Spec structure:** See TEMPLATE-BACKEND-SPEC.md
- **Constitutional rules:** See /constitution.md
- **Existing patterns:** Review /examples directory
- **Agent usage:** See /agents documentation

---

**End of README**
