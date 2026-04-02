---
name: skill-self-maintain
description: Review, update, and improve skills in this repository based on real usage patterns, missed issues, and evolving best practices. Run periodically or when a skill fails to catch an issue it should have caught.
---

# Skill Self-Maintenance

This skill reviews and improves the other skills in this repository. It acts as a feedback loop that keeps skills effective over time.

## When to Run

- **After a missed issue**: A bug, security flaw, or quality problem was found that a skill should have caught but didn't
- **Periodically**: Run monthly to review whether skills are still aligned with actual development patterns
- **After project changes**: When the tech stack, coding conventions, or team practices change significantly

## Maintenance Process

### Mode 1: Post-Incident Improvement

When a skill failed to catch something it should have, provide:
1. **Which skill** should have caught it (e.g., `pre-commit-gate`)
2. **What was missed** (e.g., "didn't flag missing null check on optional navigation property")
3. **Why it was missed** (e.g., "the skill only checks public method parameters, not property access chains")

Then:
1. Read the relevant SKILL.md
2. Identify the gap in the skill's instructions
3. Add a new check rule or refine an existing one
4. Add the missed case as an example in the skill's documentation
5. Verify the fix: re-run the updated skill against the original code to confirm it now catches the issue

### Mode 2: Periodic Review

Perform the following checks on all skills:

#### Relevance Check
- Are there rules that no longer apply to the current codebase?
- Are there rules that are too generic to be useful?
- Are there new patterns in the codebase that no skill covers?

#### Consistency Check
- Do skills contradict each other?
- Are severity levels (FAIL/WARN) consistent across skills?
- Do output formats follow the same structure?

#### Completeness Check
- Are there recurring issues in code reviews or QA that no skill addresses?
- Has the team adopted new tools or practices that skills should incorporate?
- Are there new security threats or attack vectors that supply-chain-check should cover?

#### Effectiveness Check
- Which skill produces the most false positives? → Tighten its rules
- Which skill is rarely triggered? → Either the code is clean or the rules are too narrow
- Which skill's findings are most often dismissed? → Rules may be too strict or irrelevant

### Mode 3: New Skill Proposal

Based on observed patterns, propose new skills when:
- The same type of issue is found repeatedly and no existing skill covers it
- A new tool or process is adopted that could benefit from automated checking
- Team feedback indicates a gap in the current skill set

## Output Format

### Post-Incident

```
## Skill Maintenance: Post-Incident Update

### Incident
pre-commit-gate did not flag missing null check on User.Profile.DisplayName

### Root Cause
The skill checks null on method parameters but not on navigation property chains.

### Changes Made
- Updated pre-commit-gate SKILL.md:
  - Added rule: "Check for null-safety on navigation properties (e.g., user.Profile?.DisplayName)"
  - Added example to Guard Clauses section

### Verification
Re-ran updated skill against the original code → now correctly flags as WARN.
```

### Periodic Review

```
## Skill Maintenance: Periodic Review

### Skills Reviewed: 4
Date: 2026-04-03

### Findings

#### pre-commit-gate
- Status: ✅ Effective
- False positive rate: Low
- Suggestion: Add check for async/await misuse (seen 3x in recent PRs)

#### test-quality-audit
- Status: ⚠️ Needs update
- Issue: Tautology detection misses tests that use `Assert.Equal(method(), method())`
- Action: Add this pattern to tautology detection rules

#### bug-lateral-check
- Status: ✅ Effective
- No changes needed

#### supply-chain-check
- Status: ⚠️ Needs update
- Issue: Does not check for deprecated packages (only abandoned)
- Action: Add deprecation notice check

### New Skill Proposal
- **api-contract-check**: Verify that API response types match documented contracts.
  Reason: 2 incidents in last month where API changes broke clients silently.
```

## Behavior Rules

- ALWAYS read the current SKILL.md before suggesting changes — do not propose adding rules that already exist
- ALWAYS show the specific diff (before/after) when updating a skill
- DO preserve the existing structure and tone of each skill
- DO add concrete examples from real incidents, not hypothetical scenarios
- Do NOT remove existing rules unless they are demonstrably harmful (causing false positives)
- Do NOT add rules that overlap with other skills' responsibilities
- Do NOT make skills overly complex — each skill should remain focused on its core purpose
- When proposing a new skill, provide a complete SKILL.md draft, not just a description
