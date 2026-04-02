---
name: supply-chain-check
description: Check package safety before adding or updating dependencies. Verifies download counts, maintenance status, known vulnerabilities, and typosquatting risks. Use when adding new packages or updating existing ones.
---

# Supply Chain Check

Run this skill before adding a new dependency or updating an existing one to assess supply chain attack risks.

## Background

AI coding tools may suggest packages that are:
- **Typosquatted**: A malicious package with a name similar to a popular one (e.g., `requets` instead of `requests`)
- **Abandoned**: No longer maintained, with known unpatched vulnerabilities
- **Compromised**: A legitimate package that has been taken over by an attacker
- **Unnecessary**: The functionality can be achieved with the standard library or existing dependencies

## Check Process

### Step 1: Package Identity Verification

For each package being added/updated:

1. **Name verification**: Check for typosquatting
   - Compare against the intended package name character by character
   - Search for the canonical/official package name
   - Flag if the package name is suspiciously similar to a popular package

2. **Publisher verification**:
   - Who publishes this package? Is it an organization or individual?
   - Is the publisher consistent with what you'd expect?

### Step 2: Health Metrics

Gather and evaluate:

| Metric | Green | Yellow | Red |
|--------|-------|--------|-----|
| Weekly downloads | >10,000 | 1,000-10,000 | <1,000 |
| Last published | <3 months | 3-12 months | >12 months |
| Open issues ratio | <20% | 20-50% | >50% |
| Contributors | >3 | 2-3 | 1 |
| License | OSI-approved | Custom | None/unclear |

### Step 3: Security Check

1. **Known vulnerabilities**: Check for CVEs or security advisories
   - For npm: `npm audit`
   - For Python: `pip-audit`, `safety check`
   - For .NET: `dotnet list package --vulnerable`

2. **Dependency depth**: How many transitive dependencies does this package pull in?
   - Each transitive dependency is an additional attack surface
   - Flag if >20 transitive dependencies for a simple utility

3. **Install scripts**: Does the package run scripts during installation?
   - npm: `preinstall`, `postinstall` scripts
   - Python: `setup.py` with system calls
   - Flag any package that executes code at install time

### Step 4: Necessity Check

Before approving the dependency:
- Can this functionality be achieved with the **standard library**?
- Is there an **existing dependency** in the project that already provides this?
- Is the package only used for a **single function** that could be inlined?

## Output Format

```
## Supply Chain Check Report

### Package: Newtonsoft.Json (13.0.3 → 14.0.1)
Status: ✅ SAFE

- Publisher: James Newton-King (verified, consistent)
- Weekly downloads: 28M+
- Last updated: 2 months ago
- Known CVEs: None
- Transitive dependencies: 0
- License: MIT

### Package: CsvHelper (31.0.0) — NEW
Status: ⚠️ REVIEW

- Publisher: Josh Close
- Weekly downloads: 1.2M
- Last updated: 4 months ago
- Known CVEs: None
- Transitive dependencies: 2
- License: MS-PL + Apache 2.0 (dual)
- Note: Consider if System.IO can handle your CSV parsing needs

### Package: SuperJsonParser (1.0.3) — NEW
Status: ❌ REJECT

- Publisher: unknown-user-123
- Weekly downloads: 47
- Last updated: 14 months ago
- Known CVEs: Not checked (too obscure)
- Risk: Name resembles popular packages — possible typosquatting
- Recommendation: Use System.Text.Json or Newtonsoft.Json instead
```

## Behavior Rules

- ALWAYS check for typosquatting before anything else — it is the most common attack vector
- ALWAYS suggest standard library alternatives when they exist
- DO run the language-specific vulnerability scanner if available
- DO flag packages with install scripts
- Do NOT approve packages with <100 downloads unless the user explicitly acknowledges the risk
- Do NOT just check the direct dependency — verify the health of major transitive dependencies too
- Do NOT block packages solely for being "small" — some niche packages are legitimate. Use the full picture.
