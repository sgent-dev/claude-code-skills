# claude-code-skills

[日本語版 README はこちら](README.ja.md)

A collection of Claude Code skills focused on **code quality, testing, and security** — the areas where AI-assisted development needs the most guardrails.

## Why these skills?

AI coding tools dramatically accelerate implementation, but speed creates new risks:
- **Review burden** increases as code volume grows
- **Test blind spots** persist even with hundreds of test cases
- **Bug lateral spread** goes undetected across the codebase
- **Supply chain attacks** exploit AI-suggested dependencies

These skills address the gap between "fast implementation" and "quality assurance" in AI-assisted development.

## Skills

| Skill | Description | When to use |
|-------|-------------|-------------|
| [pre-commit-gate](skills/pre-commit-gate/) | Quality gate before committing code | Before every commit |
| [test-quality-audit](skills/test-quality-audit/) | Detect meaningless passing tests and blind spots | After writing tests |
| [bug-lateral-check](skills/bug-lateral-check/) | Find similar bug patterns across the codebase | When a bug is found |
| [supply-chain-check](skills/supply-chain-check/) | Check package safety before adding dependencies | When adding/updating packages |
| [skill-self-maintain](skills/skill-self-maintain/) | Review and improve skills based on usage | Periodically |

## Installation

```bash
# Install a single skill
claude install-skill /path/to/claude-code-skills/skills/pre-commit-gate

# Or copy SKILL.md to your project's .claude/skills/ directory
```

## Recommended Setup with GitHub Actions

These skills work **before commit** (local). For PR-level checks, combine with:
- [claude-code-action](https://github.com/anthropics/claude-code-action) — General code review on PRs
- [claude-code-security-review](https://github.com/anthropics/claude-code-security-review) — Security vulnerability detection on PRs

```
Local (pre-commit)              PR (GitHub Actions)
──────────────────              ───────────────────
pre-commit-gate                 claude-code-action
test-quality-audit              claude-code-security-review
bug-lateral-check
supply-chain-check
```

## Related Blog Post

- [Claude/Copilot時代の開発リアル──爆速実装の代償と品質担保の仕組み](https://sgent.jp/ai-coding-speed-and-quality/)

## License

MIT
