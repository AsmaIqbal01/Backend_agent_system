# Prompt: Review Backend

**Purpose:** Review backend features, plans, agents, and workflows for quality and compliance
**Context:** Use after generating implementation plans or completing backend work
**Version:** 1.0.0

---

## Input Requirements

### Required
- **Artifact to Review:** Plan, specification, or implementation
- **Artifact Path:** File location
- **Review Type:** Plan Review | Spec Review | Implementation Review

### Optional
- **Specific Concerns:** Areas to focus on
- **Standards:** Custom standards beyond constitution

---

## Instructions

### Step 1: Analyze the Artifact

**For Implementation Plans:**
- Review task breakdown and delegation
- Check skill applications
- Verify agent assignments
- Validate dependencies

**For Specifications:**
- Check completeness against template
- Verify constitutional compliance
- Validate versioning and metadata

**For Implementations:**
- Compare against specifications
- Check for deviations
- Validate error handling

---

## Review Checklist

### Constitutional Compliance
- [ ] Spec-driven (references specs, not duplicates)
- [ ] Modular (tasks are atomic and reusable)
- [ ] Token efficient (uses references)
- [ ] Follows governance rules

### Technical Quality
- [ ] All components addressed
- [ ] Dependencies correctly identified
- [ ] Error handling comprehensive
- [ ] Performance targets specified
- [ ] Testing requirements defined

### Agent & Skill Usage
- [ ] Tasks assigned to appropriate agents
- [ ] Skills properly applied
- [ ] No scope violations
- [ ] Delegation rules followed

---

## Output Format

```markdown
# Backend Review Report

**Artifact:** [Type and path]
**Review Date:** YYYY-MM-DD
**Status:** ✅ Approved | ⚠️ Needs Revision | ❌ Rejected

## Summary
[Overall assessment]

## Constitutional Compliance
✅ / ⚠️ / ❌ [Finding]

## Technical Quality
✅ / ⚠️ / ❌ [Finding]

## Agent & Skill Usage
✅ / ⚠️ / ❌ [Finding]

## Identified Issues
1. [Issue] - Severity: High/Medium/Low
2. [Issue] - Severity: High/Medium/Low

## Recommendations
1. [Recommendation]
2. [Recommendation]

## Optimization Opportunities
1. [Opportunity]
2. [Opportunity]

## Conclusion
[Final verdict and next steps]
```

---

**End of Prompt**
