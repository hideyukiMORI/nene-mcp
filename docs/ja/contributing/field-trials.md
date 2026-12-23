# Field Trial

nene-mcp の**Field Trial**（FT）の方法論は、NeNe、NENE2、nene2-python から受け継いだものです。

## 目的

Field Trial は、まっさらな環境から始める、時間を区切った小さな統合演習です。つまずいた点はすべて GitHub Issue にし、パッケージやドキュメントの改善につなげます。

**目標:** Field Trial 用アプリのリリースではなく、製品の品質向上です。

## 品質優先（FT9 以降）

- **1 FT = 1 レポートファイル**
- 自動化（`ft-runner.sh`）は FT を補うもので、個別レポートの代わりにはならない
- Field Trial の合間のリグレッションは、PHPUnit と CI で検出する

## コントリビューター向け

方法論の全文とスケジュールは非公開ミラーにあります。レポートのテンプレートはこのリポジトリにあります:

- 非公開 `nene-origin/internal-docs/mcp/field-trials/README.md`
- 非公開 `nene-origin/internal-docs/mcp/field-trials/quality-strategy.md`
- `docs/templates/field-trial-report.md`

## 状況

FT1〜FT779 の個別レポートは非公開ミラーにあります。FT10〜FT200 の索引は、非公開ファイル `nene-origin/internal-docs/mcp/field-trials/index-ft10-200.md` を参照してください。

## ローカルで自動化を実行する

```bash
tools/ft-individual.sh 42
tools/ft-range.sh 10 20
tools/ft-runner.sh smoke /path/to/tools.json
```
