---
name: test-quality-audit
description: Audit test quality to detect meaningless passing tests, blind spots, and missing edge cases. Use after writing tests or when test count is high but confidence is low.
---

# Test Quality Audit

Run this skill to evaluate whether existing tests actually catch bugs, or just confirm that the implementation "works as the author intended."

## The Core Problem

AI-generated tests share the same blind spots as the implementation. A test suite with 300+ tests can still miss critical bugs if every test was written from the same perspective. This skill identifies those gaps.

## Audit Process

### Step 1: Classify Each Test

Read the test files and classify each test into one of these categories:

| Category | Description | Value |
|----------|-------------|-------|
| **Behavior test** | Tests a requirement/specification independent of implementation | HIGH |
| **Example test** | Tests one specific input/output pair | MEDIUM |
| **Tautology test** | Mirrors the implementation logic (tests that the code does what the code does) | LOW — flag for review |
| **Smoke test** | Only tests that code runs without exceptions | LOW — acceptable for integration |

### Step 2: Identify Missing Test Dimensions

For each public method/function under test, check whether the following dimensions are covered:

- **Boundary values**: min, max, zero, empty, null, off-by-one
- **State transitions**: initial → active → completed → archived (verify illegal transitions are rejected)
- **Data combinations**: when multiple inputs interact (e.g., quantity=0 AND discount=100%)
- **Temporal aspects**: order-dependent operations, race conditions, timeout behavior
- **Error paths**: invalid input, network failure, permission denied, disk full

### Step 3: Mutation Check (Conceptual)

For the most critical business logic (up to 5 methods), mentally "mutate" the code:
- What if this `>` were `>=`?
- What if this `&&` were `||`?
- What if this list were empty?
- What if this returned null instead of throwing?

Ask: **Would any existing test fail?** If not, that mutation represents an undetected bug class.

### Step 4: Data Realism Check

Examine test data/fixtures:
- Are test values realistic? (e.g., testing with age=1, age=2 instead of age=25, age=67)
- Do tests use only "happy path" data?
- Are there tests with production-like data complexity? (e.g., Unicode, special characters, large payloads)

## Output Format

```
## Test Quality Audit Report

### Overview
Total tests: 312
- Behavior tests: 89 (29%)
- Example tests: 156 (50%)
- Tautology tests: 52 (17%) ⚠️
- Smoke tests: 15 (5%)

### Tautology Tests (should rewrite or remove)
- MissionServiceTest.CalculateReward_ReturnsExpected (line 45)
  → This test reimplements the reward formula and checks the result matches.
     It will never catch a bug in the formula itself.
  → Rewrite as: test against known expected values from the specification.

### Missing Coverage (high risk)
1. MissionService.Complete()
   - Missing: boundary (level=0, level=max)
   - Missing: state transition (already completed mission)
   - Missing: data combination (expired mission + bonus active)

2. RewardCalculator.Apply()
   - Missing: mutation would survive (changing > to >= on line 23)
   - Missing: negative reward scenario

### Data Realism Issues
- All test users have ASCII-only names — no Unicode testing
- All dates are in 2024 — no leap year or timezone edge cases
- No tests with empty collections

### Recommendations
1. Rewrite 52 tautology tests as specification-based tests
2. Add boundary tests for MissionService.Complete() (highest risk)
3. Add a property-based test for RewardCalculator to cover input combinations
4. Add one integration test with production-sampled data
```

## Behavior Rules

- Do NOT recommend adding tests for every possible edge case — prioritize by business risk
- Do NOT count lines or coverage percentage as a quality metric — focus on mutation survivability
- DO identify the top 3-5 highest-risk gaps, not an exhaustive list
- DO suggest specific test cases to add, not just "add more tests"
- DO flag tautology tests with concrete explanation of why they provide false confidence
- DO consider the project's domain when assessing what "realistic data" means
