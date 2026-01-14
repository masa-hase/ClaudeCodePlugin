---
name: validation-check
description: コード品質チェック。リント、型チェック、フォーマット検証を実行する。
---

# Validation Check スキル

## 1. プロジェクト検出

| ファイル | タイプ |
|----------|--------|
| package.json | TypeScript/JavaScript |
| pyproject.toml | Python |
| .terraform/ | Terraform |

## 2. チェック実行

### TypeScript/JavaScript

| チェック | コマンド |
|---------|---------|
| 型 | `nr type-check` / `tsc --noEmit` |
| リント | `nr lint` / `eslint .` |
| フォーマット | `nr format:check` / `prettier --check .` |

### Python

| チェック | コマンド |
|---------|---------|
| 型 | `mypy .` |
| リント | `ruff check .` / `flake8 .` |
| フォーマット | `ruff format --check .` / `black --check .` |

### Terraform

| チェック | コマンド |
|---------|---------|
| フォーマット | `terraform fmt -check -recursive` |
| バリデーション | `terraform validate` |
| セキュリティ | `tfsec .` |

## 3. 結果レポート

- 各チェックの成功/失敗
- 問題一覧と重要度（error, warning, info）

## 4. 自動修正コマンド

| タイプ | コマンド |
|--------|---------|
| TS/JS | `nr lint:fix && prettier --write .` |
| Python | `ruff check --fix . && ruff format .` |
| Terraform | `terraform fmt -recursive` |

## 注意事項

- 並列実行可能なチェックは並列で実行
- エラーがあっても全チェックを完了
