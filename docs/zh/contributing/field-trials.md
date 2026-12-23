# Field Trial

nene-mcp 的**Field Trial**（Field Trial，FT）方法论沿袭自 NeNe、NENE2 和 nene2-python。

## 目的

Field Trial 是从全新环境开始、限定时间的小型集成练习。每个摩擦点都会成为一个 GitHub Issue，推动对包或文档的改进。

**目标：** 提升产品质量，而不是发布试验应用。

## 质量优先（FT9+）

- **一次 FT → 一个报告文件**
- 自动化（`ft-runner.sh`）是对 FT 的补充，不能替代单项报告
- PHPUnit + CI 负责捕获两次试验之间的回归

## 面向贡献者

完整的方法论和计划存放在私有镜像中；报告模板保留在本仓库中：

- 私有文件 `nene-origin/internal-docs/mcp/field-trials/README.md`
- 私有文件 `nene-origin/internal-docs/mcp/field-trials/quality-strategy.md`
- `docs/templates/field-trial-report.md`

## 状态

FT1–FT779 的单项报告存放在私有镜像中。FT10–FT200 的索引参见私有文件 `nene-origin/internal-docs/mcp/field-trials/index-ft10-200.md`。

## 在本地运行自动化脚本

```bash
tools/ft-individual.sh 42
tools/ft-range.sh 10 20
tools/ft-runner.sh smoke /path/to/tools.json
```
