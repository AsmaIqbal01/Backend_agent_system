# Prompt: Generate Test Plan

**Purpose:** Create comprehensive test plans for backend features
**Context:** Use after specifications are complete
**Version:** 1.0.0

---

## Input Requirements

- **Feature/Endpoint/Service:** What to test
- **Specification Reference:** SPEC:XXX
- **Test Types:** Unit, Integration, Performance, Security

---

## Output Format

```markdown
# Test Plan: [Feature Name]

## Unit Tests
- [ ] Test case 1
- [ ] Test case 2

## Integration Tests
- [ ] Test case 1
- [ ] Test case 2

## Performance Tests
- [ ] Test case 1

## Security Tests
- [ ] Test case 1

## Test Cases

### Test Case 1: [Name]
**Input:** { ... }
**Expected:** { ... }
**Actual:** [To be filled during execution]
**Status:** Pass/Fail
```

---

**End of Prompt**
