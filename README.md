# ClaudeCodePlugin

Claude Codeスキルのテスト用プラグイン

## スキル一覧

| スキル | 説明 |
|--------|------|
| example-test | テスト実行と結果報告 |
| validation-check | リント、型チェック、フォーマット検証 |

## インストール

`.claude/config.yaml`:

```yaml
skills:
  - path: /path/to/ClaudeCodePlugin/skills  # ローカル
  # または
  - git: https://github.com/your-username/ClaudeCodePlugin.git
    path: skills
```

## 新規スキル追加

`skills/<name>/SKILL.md` を作成し、フロントマター（name, description）と指示を記述

## ライセンス

MIT
