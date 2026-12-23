# 品質戦略

Field Trial（FT）は、**品質を高める手段**の一つです。目標は製品の品質と品質保証の向上であり、FT の回数を増やすことや自動テストを通すことだけではありません。

## 手段

| 手段 | 成果物 |
| --- | --- |
| 個別の FT レポート | 非公開 `nene-origin/internal-docs/mcp/field-trials/YYYY-MM-field-trial-{N}.md` |
| GitHub Issue | 対応可能な形にした、つまずいた点 |
| PHPUnit + CI | リグレッションを防ぐセーフティネット |
| `tools/ft-runner.sh` | 繰り返し実行できるスモークテスト |

## FT の完了条件

- レポートがマージされている
- つまずいた点の表が記入されている。`N % 3 == 0`（`N` は FT 番号）の場合はセキュリティのセクションも含まれている
- 対応が必要な Issue がクローズ済み、または非公開の `nene-origin/internal-docs/mcp/field-trials/follow-ups.md` に先送りとして記録済みである
- リグレッションを起こしてはならない動作には、テストが追加されている

## 正本

完全版: 非公開 `nene-origin/internal-docs/mcp/field-trials/quality-strategy.md`

## コントリビュート

Issue 駆動のワークフローと Conventional Commits については、`docs/CONTRIBUTING.md` と `docs/workflow.md` を参照してください。
