# Security model

nene-mcp 假定自己被用作连接到受信任的基础 URL 的**本地开发 MCP 桥接器**。威胁模型主要关注配置错误和目录编写错误。

## Defaults

| 控制项 | 行为 |
| --- | --- |
| 写入工具 | 未设置 `NENE_MCP_BEARER_TOKEN` 时 fail-closed |
| HTTP 重定向 | 禁用（`follow_location = 0`）— 防止经由重定向对内部主机发起 SSRF |
| 重复的工具名称 | 在加载目录时拒绝（v0.1.3+） |
| 密钥 | Bearer 令牌只放在 env 中；绝不出现在目录或 `nene_mcp_about` 中 |
| JSON-RPC 错误 | 消息不泄露敏感信息；stdout 中不输出堆栈跟踪 |

## SSRF considerations

- 目录路径会追加到所配置的基础 URL 之后
- 如果目录路径中写入绝对 URL，只会向基础主机发出格式错误的请求，而不会访问任意主机
- 根据现场试验 3（FT3）的发现，已禁用重定向跟随

## Operator responsibilities

- 不要将 Bearer 令牌放入 git 或目录 JSON
- 进行接近生产环境的试验时，固定本包的版本
- 共享 MCP 配置之前，先审查 `safety: write` 条目

## Reporting

参见仓库中的 `SECURITY.md`；实现者还应阅读[安全政策](https://github.com/hideyukiMORI/nene-mcp/blob/main/docs/development/security-policy.md)。

每三次现场试验包含一次安全审查（`N % 3 == 0`，N 为 FT 编号）。

## Related

- [写入工具与 Bearer](/howto/write-tools-bearer)
- [现场试验](/contributing/field-trials)
