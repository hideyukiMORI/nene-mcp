# 目录冒烟测试

在暴露写入工具前验证 MCP 的连接配置。

## 1. 仅 about

```bash
unset NENE_MCP_TOOLS_JSON
export NENE_MCP_API_BASE_URL=http://localhost:8080
printf '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}\n' | php vendor/bin/nene-mcp
```

预期：只返回一个工具 `nene_mcp_about`。

## 2. 带目录

```bash
export NENE_MCP_TOOLS_JSON=/ABS/PATH/docs/mcp/tools.json
printf '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"getHealthCheck","arguments":{}}}\n' \
  | php vendor/bin/nene-mcp
```

预期：结构化内容中包含 `statusCode` 和 JSON `body`。

## 2b. 工具数量检查清单（避免目录不完整）

执行 `tools/list` 后，确认团队预期的**每一个**业务工具都已列出，而不只是 health 工具：

```bash
printf '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}\n' | php vendor/bin/nene-mcp \
  | php -r '$d=json_decode(stream_get_contents(STDIN),true); foreach($d["result"]["tools"] as $t){ if($t["name"]!=="nene_mcp_about") echo $t["name"],PHP_EOL; }'
```

如果列表中缺少库存或写入工具，AI 代理就无法调用它们 — 请在宣布“MCP 已上线”之前修正 `tools.json` 并重新部署 MCP 配置。见 [原生 Bearer 桥接示例](/zh/howto/bearer-native-bridge-example)。

## 3. 自动化

在 nene-mcp 仓库中执行：

```bash
tools/ft-runner.sh smoke /path/to/tools.json
tools/ft-runner.sh write-failclosed /tmp/ft-write
```

## 常见失败

| 症状 | 可能原因 |
| --- | --- |
| 启动时 `tools/list` 报错 | 目录路径无效或目录文件缺失 |
| HTTP 连接被拒绝 | 应用未运行或基础 URL 错误 |
| 名称重复错误 | 两个工具使用了相同的 `name`（v0.1.3+） |
| 读取工具返回 HTTP 401 | GET 受 Bearer 保护 — 设置 `NENE_MCP_BEARER_TOKEN`（[原生 Bearer 桥接示例](/zh/howto/bearer-native-bridge-example)） |
| 变更类工具返回 HTTP 401，且没有 JSON-RPC Bearer 错误 | POST/PUT 被标为 `safety: read` — 改用 `write` 或设置 `NENE_MCP_BEARER_TOKEN`（[safety 与方法的关系](/zh/howto/write-tools-bearer#safety-label-vs-http-method)） |
| AI 代理报告“工具缺失” | 部署的目录不完整 — 执行工具数量检查（§2b） |
