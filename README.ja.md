# claude-code-skills

AI開発の「速さ」と「品質」のギャップを埋める、Claude Code用スキル集です。

## なぜこのスキルが必要か

AIコーディングツールは実装を劇的に加速させますが、速さは新たなリスクを生みます。

- **レビュー負荷の増大** — コード量が増えてもレビューする人は増えない
- **テストの盲点** — 数百件のテストを書いても同じ盲点の中で「無意味なパスするテスト」が量産される
- **不具合の横展開漏れ** — AIはコンテキスト保持の制限から、コードベース全体を横断した調査が苦手
- **サプライチェーン攻撃** — AIが提案するパッケージが安全とは限らない

これらの課題に対して、**コミット前の段階で早期検知する**ためのスキル群です。

## スキル一覧

| スキル | 説明 | 使うタイミング |
|--------|------|---------------|
| [pre-commit-gate](skills/pre-commit-gate/) | コミット前の品質チェック（バリデーション、Guard句、テスト有無） | コミットの前に毎回 |
| [test-quality-audit](skills/test-quality-audit/) | テストの盲点検出（トートロジーテスト、境界値漏れ、データの現実性） | テスト作成後 |
| [bug-lateral-check](skills/bug-lateral-check/) | バグの横展開チェック（同じパターンがコードベース全体にないか検索） | バグ修正後 |
| [supply-chain-check](skills/supply-chain-check/) | パッケージの安全性チェック（タイポスクワッティング、脆弱性、メンテナンス状況） | 依存パッケージの追加・更新時 |
| [skill-self-maintain](skills/skill-self-maintain/) | スキル自体の自己改善（見逃し事例の反映、定期レビュー、新規スキル提案） | 定期的に、またはスキルが問題を見逃したとき |

## インストール

```bash
# スキルを個別にインストール
claude install-skill /path/to/claude-code-skills/skills/pre-commit-gate

# または SKILL.md をプロジェクトの .claude/skills/ ディレクトリにコピー
```

## GitHub Actionsとの併用（推奨構成）

これらのスキルは**ローカル（コミット前）**で動作します。PR時のチェックには、Anthropic公式のGitHub Actionsと組み合わせることで、2段構えの品質保証が実現できます。

```
ローカル（コミット前）             PR時（GitHub Actions）
──────────────────             ──────────────────────
pre-commit-gate                claude-code-action
test-quality-audit             claude-code-security-review
bug-lateral-check
supply-chain-check
```

- [claude-code-action](https://github.com/anthropics/claude-code-action) — PR時の汎用コードレビュー
- [claude-code-security-review](https://github.com/anthropics/claude-code-security-review) — PR時のセキュリティ脆弱性検出

## 関連記事

- [Claude/Copilot時代の開発リアル──爆速実装の代償と品質担保の仕組み](https://sgent.jp/ai-coding-speed-and-quality/)

## ライセンス

MIT
