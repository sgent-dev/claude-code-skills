---
name: bug-lateral-check
description: When a bug is found, search the entire codebase for the same pattern to prevent similar issues elsewhere. Use this after fixing a bug to check for lateral spread.
---

# Bug Lateral Check

When a bug is found and fixed, this skill searches the entire codebase for the same or similar patterns that might contain the same type of bug.

## Why This Matters

AI coding tools have a critical weakness: they struggle with lateral investigation across files. When a human finds a bug, they instinctively ask "does this same mistake exist elsewhere?" AI tools, limited by context window and file reference methods, often miss this step. This skill explicitly fills that gap.

## How to Use

Provide the following information:
1. **The bug**: What was wrong? (e.g., "off-by-one error in pagination", "missing null check before accessing user.Email")
2. **The fix**: What did the fix look like? (e.g., "changed `< count` to `<= count`", "added null check")
3. **The file**: Where was the bug found?

If not provided, the skill will ask for this information before proceeding.

## Investigation Process

### Step 1: Extract the Bug Pattern

From the bug description and fix, identify the abstract pattern:

Examples:
- Bug: "Pagination returned one fewer item than expected" → Pattern: **off-by-one in loop/slice boundaries**
- Bug: "NullReferenceException when user has no email" → Pattern: **missing null check on optional properties**
- Bug: "Discount applied twice on retry" → Pattern: **non-idempotent operation without guard**
- Bug: "Date comparison wrong across timezones" → Pattern: **timezone-unaware date comparison**

### Step 2: Search Strategy

Execute multiple search passes:

1. **Exact pattern search**: Grep for the exact code pattern that was buggy
   - If the bug was `items.Take(count)` → search for all `.Take(` usages
   - If the bug was `if (user.Email.Contains(` → search for all property access without null check

2. **Structural similarity search**: Find code with the same logical structure
   - Same method calls, same data flow, same conditional structure
   - Look in files that handle the same domain concept

3. **Copy-paste sibling search**: Find code that was likely copied from the buggy code
   - Similar variable names, similar comments, similar structure
   - Files in the same directory or module

4. **Interface/contract search**: If the bug was in an implementation of an interface, check all other implementations
   - All classes implementing the same interface
   - All handlers of the same event/message type

### Step 3: Triage Findings

For each potential match, classify:

| Severity | Meaning |
|----------|---------|
| **CONFIRMED** | Same bug pattern, will produce same type of failure |
| **LIKELY** | Very similar pattern, high probability of same issue |
| **REVIEW** | Similar structure but context differs — human should verify |
| **FALSE POSITIVE** | Looks similar but is actually safe (explain why) |

## Output Format

```
## Bug Lateral Check Report

### Bug Pattern
Off-by-one error in pagination: `Take(count)` should be `Take(count + 1)` to include boundary item.
Original bug: src/Services/MissionService.cs:142

### Findings

#### CONFIRMED (2)
1. **src/Services/QuestService.cs:87**
   ```csharp
   var quests = allQuests.Skip(page * size).Take(size);
   ```
   Same pagination pattern. Will return one fewer item on the last page.

2. **src/Services/RewardHistoryService.cs:203**
   ```csharp
   return history.OrderByDescending(h => h.Date).Take(limit);
   ```
   Same boundary issue when limit equals total count.

#### LIKELY (1)
3. **src/Api/Controllers/LeaderboardController.cs:55**
   Similar Take/Skip pattern but with different offset calculation — verify boundary behavior.

#### FALSE POSITIVE (1)
4. **src/Services/NotificationService.cs:92**
   Uses `.Take(5)` with hardcoded value — not a dynamic boundary, safe.

### Summary
- Confirmed: 2 (fix immediately)
- Likely: 1 (review and verify)
- False positives: 1
- Files scanned: 147
- Pattern matches found: 4
```

## Behavior Rules

- ALWAYS search broadly first, then narrow down — do not assume the bug is isolated
- ALWAYS check all implementations of the same interface/base class
- DO use multiple search strategies (exact, structural, copy-paste, interface)
- DO provide the exact file path and line number for every finding
- DO explain why each finding is or is not affected
- Do NOT stop at the first match — exhaustively search the codebase
- Do NOT report only file names — show the actual code that matches
- Do NOT assume the developer knows about all the affected files — that is the whole point of this skill
