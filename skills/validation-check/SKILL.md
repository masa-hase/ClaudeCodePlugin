---
name: validation-check
description: コードの品質とフォーマットをチェックするスキル。リント、型チェック、フォーマットを実行する。
---

# Validation Check スキル

## 指示

このスキルが呼び出されたら、以下の手順でバリデーションチェックを実行してください。

## 手順

### 1. プロジェクトタイプの検出

以下のファイルの存在を確認：
- `package.json` - Node.js/TypeScript プロジェクト
- `pyproject.toml` - Python プロジェクト
- `.terraform/` - Terraform プロジェクト

### 2. 各種チェックの実行

検出されたプロジェクトタイプに応じて適切なチェックを実行：

**TypeScript/JavaScript:**
```bash
# 型チェック
nr type-check
# または
tsc --noEmit

# リント
nr lint
# または
eslint .

# フォーマットチェック
nr format:check
# または
prettier --check .
```

**Python:**
```bash
# 型チェック
mypy .

# リント
ruff check .
# または
flake8 .

# フォーマットチェック
ruff format --check .
# または
black --check .
```

**Terraform:**
```bash
# フォーマットチェック
terraform fmt -check -recursive

# バリデーション
terraform validate

# セキュリティチェック（利用可能な場合）
tfsec .
```

### 3. 結果の統合レポート

すべてのチェック結果をまとめて報告：
- 各チェックの成功/失敗ステータス
- 検出された問題の一覧
- 問題の重要度（error, warning, info）

### 4. 自動修正の提案

修正可能な問題がある場合：
- 自動修正コマンドを提示
- ユーザーに実行の確認を取る

**例:**
```bash
# TypeScript/JavaScript
nr lint:fix
prettier --write .

# Python
ruff check --fix .
ruff format .

# Terraform
terraform fmt -recursive
```

## 注意事項

- チェックは並列実行可能なものは並列で実行
- エラーがあっても全てのチェックを完了させる
- CI/CD パイプラインとの互換性を考慮
- 設定ファイル（.eslintrc, pyproject.toml等）の存在を確認
