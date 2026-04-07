---
name: supply-chain-check
description: Check package safety before adding or updating dependencies. Verifies download counts, maintenance status, known vulnerabilities, typosquatting, Trojan Source (BiDi), and homoglyph risks. Use when adding new packages or updating existing ones.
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

### Step 4: Source Code Integrity — Invisible Unicode & Trojan Source

Scan source files for invisible or deceptive Unicode characters that can hide malicious code.

1. **Invisible Unicode characters**: Detect zero-width characters, Private Use Area, and BiDi control characters:

   ```bash
   # Detect invisible Unicode: PUA (E000-F8FF, F0000-FFFFD), zero-width (200B-200F, 2060-206F, FEFF),
   # BiDi control (202A-202E, 2066-2069)
   grep -rnP '[\x{E000}-\x{F8FF}\x{200B}-\x{200F}\x{202A}-\x{202E}\x{2060}-\x{206F}\x{2066}-\x{2069}\x{FEFF}\x{F0000}-\x{FFFFD}]' \
     --include='*.py' --include='*.js' --include='*.ts' --include='*.go' --include='*.rs' \
     --include='*.c' --include='*.cpp' --include='*.cs' --include='*.java' . 2>/dev/null
   ```

2. **Trojan Source (CVE-2021-42574)**: BiDi control characters (`U+202A`–`U+202E`, `U+2066`–`U+2069`) can reorder displayed text, making code appear different from what actually executes. A single RLO (`U+202E`) can reverse the visual order of an entire line while the compiler reads it left-to-right.

   | Character | Codepoint | Effect |
   |-----------|-----------|--------|
   | LRO | U+202D | Left-to-right override |
   | RLO | U+202E | Right-to-left override (flips displayed code) |
   | LRI | U+2066 | Left-to-right isolate |
   | RLI | U+2067 | Right-to-left isolate |
   | FSI | U+2068 | First strong isolate |
   | PDI | U+2069 | Pop directional isolate |

3. **Homoglyph detection**: Detect visually identical characters from different scripts (e.g., Cyrillic `а` U+0430 vs Latin `a` U+0061) used to disguise malicious identifiers, package names, or URLs:

   ```bash
   # Detect Cyrillic characters in source files (common homoglyph source)
   grep -rnP '[\x{0400}-\x{04FF}\x{0500}-\x{052F}]' \
     --include='*.py' --include='*.js' --include='*.ts' --include='*.go' --include='*.rs' \
     --include='*.c' --include='*.cpp' --include='*.cs' --include='*.java' . 2>/dev/null
   ```

   - Homoglyphs in **variable names, imports, or URLs** = high risk
   - Homoglyphs in **comments or i18n strings** = likely legitimate — verify context

### Step 5: Necessity Check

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
- ALWAYS scan source files for invisible Unicode and BiDi control characters — Trojan Source attacks are undetectable by visual code review
- DO flag any homoglyphs found in identifiers, imports, or URLs — these are high-confidence indicators of an attack
