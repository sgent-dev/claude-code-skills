---
name: pre-commit-gate
description: Quality gate that checks code before committing. Verifies domain validation, guard clauses, error handling, and test coverage for changed files. Use this before every commit to catch quality issues early.
---

# Pre-Commit Quality Gate

Run this skill before committing code to verify that quality standards are met.

## What to Check

Analyze all staged/changed files and verify each of the following:

### 1. Domain Validation
- Value objects and domain entities enforce constraints at construction time
- Numeric ranges, string formats, date relationships are validated where data enters the system
- No "primitive obsession" — domain concepts are not passed as raw strings/ints without validation

### 2. Guard Clauses
- Public methods validate their preconditions at entry
- Critical business logic has invariant assertions (e.g., `Debug.Assert`, `Guard.Against`, or language equivalent)
- Post-conditions are checked for calculations that must stay within bounds

### 3. Error Handling
- External boundaries (user input, API calls, file I/O) have explicit error handling
- Error messages do not leak sensitive information
- No empty catch blocks that silently swallow exceptions

### 4. Test Presence
- New public methods have corresponding tests
- Bug fixes include a regression test that reproduces the original bug
- If no tests exist for changed code, flag it with a recommendation

### 5. Code Consistency
- Naming conventions match the existing codebase
- No duplicated logic that should be extracted
- No commented-out code or TODO comments without associated issue/ticket references

## Output Format

```
## Pre-Commit Quality Report

### PASS
- [x] Domain validation: Order.Quantity enforces positive value
- [x] Guard clauses: CalculateReward checks level > 0

### WARN (review recommended)
- [ ] No tests found for MissionService.Complete()
- [ ] TODO on line 42 has no issue reference

### FAIL (fix before committing)
- [ ] UserInput.Email is passed as raw string without format validation
- [ ] Empty catch block in PaymentProcessor.Process() (line 87)

### Summary
Pass: 5 | Warn: 2 | Fail: 2
Recommendation: Fix FAIL items before committing. WARN items should be addressed in a follow-up.
```

## Behavior Rules

- Do NOT suggest adding validation to internal/private methods that are already guarded by their callers
- Do NOT flag missing tests for trivial getters/setters or auto-generated code
- Do NOT require 100% coverage — focus on business logic and public API surface
- DO respect the existing code style of the project
- DO provide specific file paths and line numbers for every finding
- DO distinguish between FAIL (must fix) and WARN (should review) severity
