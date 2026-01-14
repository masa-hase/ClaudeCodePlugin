# ClaudeCodePlugin

テスト用のClaude Codeスキルプラグインリポジトリ

## 概要

このリポジトリは、Claude Codeスキルの開発とテストのためのサンプルプラグイン集です。
他のプロジェクトから参照して、ワークフローの動作確認を行うことができます。

## スキル一覧

### example-test
テスト実行用のサンプルスキル

### validation-check
バリデーションチェック用のサンプルスキル

## 使用方法

### 他のプロジェクトからの参照

`.claude/config.yaml` に以下を追加：

```yaml
skills:
  - path: /path/to/ClaudeCodePlugin/skills
```

または、Git URLを使用：

```yaml
skills:
  - git: https://github.com/your-username/ClaudeCodePlugin.git
    path: skills
```

## ディレクトリ構造

```
ClaudeCodePlugin/
├── README.md
├── skills/
│   ├── example-test/
│   │   └── SKILL.md
│   └── validation-check/
│       └── SKILL.md
```

## 開発

新しいスキルを追加する場合：

1. `skills/` 配下に新しいディレクトリを作成
2. `SKILL.md` ファイルを作成
3. フロントマター（name, description）を記述
4. スキルの指示内容を記述

## ライセンス

MIT
