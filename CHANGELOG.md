# 更新日志

所有对本 skill 仓库有显著影响的变更都记录在此。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。
本项目从 **v0.1** 起采用独立版本号（不再跟 [Nage 主项目](https://github.com/faninx/Nage) 同步）。

## [Unreleased]

### Added

- **OpenClaw skill 适配补全**：`platforms/openclaw/SKILL.md` 从占位文件升级为正式版（带 YAML frontmatter + OpenClaw 专属安装说明）。frontmatter 用 `metadata.openclaw.requires.env` 强制 `NAGE_MCP_TOKEN`，未设时 OpenClaw 拒绝加载 skill。`README.md` 新增「OpenClaw 详细步骤」子节（`mkdir` + `cp` + `openclaw mcp set` + `mcp status` 验证）。
- **HermesAgent skill 适配补全**：`platforms/hermes-agent/SKILL.md` 从占位文件升级为正式版（带 YAML frontmatter + HermesAgent 专属安装说明）。frontmatter 必填字段 `name` / `description` / `version`，用 `metadata.hermes.category = inventory` + `tags` 做分类。MCP server 配在 `~/.hermes/config.yaml` 的 `mcp_servers.nage` 块（不在 skill 内），token 通过 `~/.hermes/.env` 持久化后用 `${VAR}` 引用。`README.md` 新增「HermesAgent 详细步骤」子节。

### Changed

- 重命名 `skill.md` → `SKILL.md`（统一文件命名风格），同步更新 README / CLAUDE / cursor / claude-code 里的所有引用
- **`mcp.json` 改用环境变量**：`url` 读 `${NAGE_MCP_URL:-default}`，`Authorization` 读 `${NAGE_MCP_TOKEN}`，避免 token 写死在配置里。同步新增 `.env.example` 列出变量，更新 README / claude-code / cursor 文档说明用法
- **`NAGE_MCP_URL` 改必填**：去掉所有 `${NAGE_MCP_URL:-https://.../api/mcp}` 占位 fallback（占位域名 `your-nage.example.com` 是 RFC 2606 保留域，永远不可达，留着只会在用户不设环境变量时让 agent 报「连不上」而不是「配置缺失」）。改动波及：
  - `mcp.json` —— 改成 `${NAGE_MCP_URL}`（不带 `:-`），未设变量时 Claude Code 解析 config 失败直接报错
  - `.env.example` —— `NAGE_MCP_URL` 留空 + 加「必填」注释
  - `platforms/openclaw/SKILL.md` —— frontmatter `requires.env` 加 `NAGE_MCP_URL`，`openclaw mcp set` 命令去掉 shell 变量 fallback
  - `README.md` / `platforms/claude-code/README.md` / `platforms/cursor/rule.md` —— 所有文档示例里 URL 占位值从 `your-nage.example.com` 改成 `nage.example.com` + 加「← 替换成你的 Nage 实例地址」提示

### Notes

- 版本策略调整：skill 改为独立版本号。首个独立版本号定为 **0.1**（待完善后再正式发布）

## [1.4.0] - 2026-07-02

初次发布。配套 Nage v1.4.0（MCP Server 全套 18 工具 + 安全加固）。

### 新增

- `README.md` — 项目入口（30 秒接入 / 文件结构 / 平台支持）
- `SKILL.md` — 核心 system prompt（硬规则 8 条 + 4 个工作流 + 错误码速查）
- `mcp.json` — 标准 MCP server 配置
- `CLAUDE.md` — 给未来 Claude 会话读的项目背景
- `LICENSE` — GPL v3（与 Nage 主项目一致）
- `platforms/claude-code/README.md` — Claude Code 集成步骤
- `platforms/cursor/rule.md` — Cursor Rule 格式（frontmatter + 内容）
- `platforms/openclaw/SKILL.md` — **占位**（待用户补 OpenClaw skill 格式）
- `platforms/hermes-agent/SKILL.md` — **占位**（待用户补 HermesAgent skill 格式）
- `examples/audit-expiring.md` — 保质期审计工作流
- `examples/add-item.md` — 加物品工作流
- `examples/batch-update.md` — 批量更新（含 60 req/min 限速应对）

### 已知限制

- OpenClaw / HermesAgent 的具体 skill 文件格式未确认，对应目录是占位
- skill 没有独立版本号（暂时跟 Nage 同步）
- CI 未配（没有 GitHub Actions 跑 E2E）

### 升级指引

Nage 主项目升级到 v1.4.0 后，本仓库不用动——`mcp.json` 指向新 Nage 实例即可。

如果 Nage 工具签名有变化，agent 通过 `tools/list` 自动看到；但 `SKILL.md` 里的工作流和硬规则可能需要更新（视具体改动而定）。
