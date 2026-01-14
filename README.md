# ClaudeCodePlugin

Claude Codeスキルのテスト用プラグイン

## スキル一覧

| スキル | 説明 |
|--------|------|
| example-test | テスト実行と結果報告 |
| validation-check | リント、型チェック、フォーマット検証 |

## 使用方法

`.claude/config.yaml` に追加:

```yaml
# ローカルパス
skills:
  - path: /path/to/ClaudeCodePlugin/skills

# Git URL
skills:
  - git: https://github.com/your-username/ClaudeCodePlugin.git
    path: skills
```

## ディレクトリ構造

```
ClaudeCodePlugin/
├── README.md
└── skills/
    ├── example-test/
    │   └── SKILL.md
    └── validation-check/
        └── SKILL.md
```

## 新規スキルの追加

1. `skills/<skill-name>/SKILL.md` を作成
2. フロントマター（name, description）を記述
3. スキルの指示内容を記述

## ライセンス

MIT
