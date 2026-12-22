# Quality strategy

现场试验（FT）是一种**质量手段**。目标是提升产品质量并加强质量保证，而不只是追求 FT 的数量或自动化测试全部通过。

## Instruments

| 手段 | 产出 |
| --- | --- |
| 单项 FT 报告 | `docs/field-trials/YYYY-MM-field-trial-{N}.md` |
| GitHub Issue | 可着手解决的摩擦点 |
| PHPUnit + CI | 防止回归的安全网 |
| `tools/ft-runner.sh` | 可重复执行的冒烟测试 |

## FT complete means

- 报告已合并
- 摩擦点表格已填写；当 `N % 3 == 0`（N 为 FT 编号）时包含安全章节
- 可着手解决的 Issue 已关闭，或已在 `follow-ups.md` 中记录为延后处理
- 对于不允许回归的行为，已添加测试

## Source of truth

完整文档：`docs/field-trials/quality-strategy.md`（私有镜像）。

## Contributing

关于 Issue 驱动的工作流和 Conventional Commits，请参见 `docs/CONTRIBUTING.md` 和 `docs/workflow.md`。
