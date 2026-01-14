---
name: validation-check
description: コードの品質とフォーマットをチェックするスキル。リント、型チェック、フォーマットを実行する。
---

# Validation Check スキル

このスキルが呼び出されたら、以下の手順でバリデーションチェックを実行してください。

## 1. プロジェクトタイプの検出

| ファイル | プロジェクトタイプ |
|----------|-------------------|
| package.json | Node.js/TypeScript |
| pyproject.toml | Python |
| .terraform/ | Terraform |

## 2. チェックの実行

### TypeScript/JavaScript

| チェック | コマンド |
|---------|---------|
| 型チェック | `nr type-check` または `tsc --noEmit` |
| リント | `nr lint` または `eslint .` |
| フォーマット | `nr format:check` または `prettier --check .` |

### Python

| チェック | コマンド |
|---------|---------|
| 型チェック | `mypy .` |
| リント | `ruff check .` または `flake8 .` |
| フォーマット | `ruff format --check .` または `black --check .` |

### Terraform

| チェック | コマンド |
|---------|---------|
| フォーマット | `terraform fmt -check -recursive` |
| バリデーション | `terraform validate` |
| セキュリティ | `tfsec .`（利用可能な場合） |

## 3. 結果レポート

- 各チェックの成功/失敗ステータス
- 検出された問題の一覧と重要度（error, warning, info）

## 4. 自動修正

修正可能な問題がある場合、以下のコマンドを提示:

| プロジェクト | コマンド |
|-------------|---------|
| TypeScript/JavaScript | `nr lint:fix && prettier --write .` |
| Python | `ruff check --fix . && ruff format .` |
| Terraform | `terraform fmt -recursive` |

## 注意事項

- 並列実行可能なチェックは並列で実行
- エラーがあっても全チェックを完了させる
- 設定ファイル（.eslintrc, pyproject.toml等）の存在を確認
