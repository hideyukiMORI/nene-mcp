---
layout: home
hero:
  name: 'nene-mcp'
  text: 'NeNe 与 HTTP API 的 MCP 桥接器'
  tagline: 独立的 Composer stdio MCP 服务器——兼容 NENE2 的工具目录、写入工具默认 fail-closed、可直接从 Packagist 安装。
  actions:
    - theme: brand
      text: 入门 →
      link: /zh/tutorial/getting-started
    - theme: alt
      text: Packagist
      link: https://packagist.org/packages/hideyukimori/nene-mcp
    - theme: alt
      text: NENE2 (PHP)
      link: https://hideyukimori.github.io/NENE2/
features:
  - icon: 📦
    title: 通过 Composer 安装
    details: composer require hideyukimori/nene-mcp——无需 fork NeNe。vendor/bin/nene-mcp 通过 stdio 启动，供 Cursor、Claude Desktop 和其他 MCP 主机使用。
  - icon: 🔌
    title: 兼容 NENE2 的目录
    details: 提交到仓库的 docs/mcp/tools.json 将 OpenAPI 操作映射为 MCP 工具。支持 NENE2_LOCAL_* 环境变量别名，便于快速对齐。
  - icon: 🛡️
    title: 安全的默认值
    details: 没有 Bearer 时写入工具 fail-closed（失败即拒绝）。不跟随 HTTP 重定向。加载时拒绝目录中的重复名称。
  - icon: ⚡
    title: 最小化的接口面
    details: 内置 nene_mcp_about，可用于第一天的冒烟测试。HTTP 工具就绪后再添加目录——在此之前无需设置 TOOLS_JSON。
  - icon: 🔗
    title: 融入生态系统
    details: PHP 运行时在 NENE2/NeNe 中，TypeScript 客户端在 nene2-js 中，MCP 留在本包中——不是框架的 fork。
  - icon: 🔬
    title: 由 Field Trial 驱动
    details: 质量优先的 FT 方法论，包含独立报告、PHPUnit、CI 回归测试，以及由 Issue 驱动的修复。
---
