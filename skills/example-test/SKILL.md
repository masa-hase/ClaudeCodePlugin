---
name: example-test
description: テスト実行を支援。プロジェクトのテストを実行し、結果を報告する。
---

# Example Test スキル

## 1. プロジェクト検出とテスト実行

| ファイル | タイプ | コマンド |
|----------|--------|---------|
| package.json | Node.js/TypeScript | `nr test` |
| pyproject.toml / setup.py | Python | `pytest` |
| Cargo.toml | Rust | `cargo test` |
| go.mod | Go | `go test ./...` |

## 2. 結果報告

- 成功/失敗ステータス
- 失敗時のエラー詳細
- カバレッジ情報（存在する場合）

## 3. 改善提案

- 失敗テストの修正方法
- カバレッジ向上の提案
- 追加すべきテストケース

## 注意事項

- 実行前に依存関係のインストールを確認
- テストタイムアウトに注意
