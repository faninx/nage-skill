# CLAUDE.md

> 给未来 Claude 会话读的 nage-skill 项目背景。

## 项目定位

这是 [faninx/Nage](https://github.com/faninx/Nage) 的 **Skill 仓库**（独立 repo）。Nage 主项目是 MCP server 端；本仓库是给 AI agent 用的"使用说明 + 行为规则"。

**两者关系**：
- Nage 提供 MCP 工具
- 本 skill 告诉 agent 怎么用这些工具（行为规则 + 工作流 + 错误处理）
- 工具定义 / 参数是 MCP server 单一来源（`tools/list`），本仓库不重复
- 本仓库只负责**行为 / 上下文**层面的内容

## 文件结构

```
nage-skill/
├── README.md              # 入口（安装 / 接入 / 平台支持）
├── SKILL.md               # 核心：system prompt
├── mcp.json              # 标准 MCP server 配置
├── CLAUDE.md             # 本文件
├── CHANGELOG.md
├── LICENSE                # GPL v3
├── platforms/
│   ├── claude-code/      # Claude Code 集成
│   ├── cursor/           # Cursor 集成
│   ├── openclaw/         # OpenClaw 集成（带 frontmatter 的 SKILL.md）
│   └── hermes-agent/     # HermesAgent 集成（占位）
└── examples/
    ├── audit-expiring.md  # 保质期审计工作流
    ├── add-item.md        # 加物品工作流
    └── batch-update.md    # 批量更新工作流
```

## 编辑本仓库的常见场景

| 场景 | 改哪里 |
|---|---|
| 行为规则变化（新的硬规则） | `SKILL.md` |
| 错误处理改进 | `SKILL.md` 错误码速查段 |
| 新的工作流例子 | `examples/*.md` |
| 平台适配 | `platforms/<name>/` |
| 文档入口变化 | `README.md` |

## 改 Nage 仓库时（不归本仓管）

| Nage 改动 | 本 skill 怎么处理 |
|---|---|
| 加/改/删 MCP 工具 | 不动（agent 通过 `tools/list` 自动看到） |
| 工具签名 / 参数变化 | 不动 |
| 新增 scope / 资源 / prompt 类型 | 检查 `SKILL.md` 硬规则段是否要更新 |
| 新增 Nage 主版本 | 更新 README 配套版本号；可能需要更新 `SKILL.md` 工作流 |

## 重要约定

1. **本仓库不能脱离 Nage 单独使用**——必须有 Nage 实例在跑
2. **测试**需要真实 Nage 实例（CI 里跑 docker compose up）
3. **不能 mock MCP 工具**——test 必须是端到端
4. **GPL v3**——与 Nage 主项目一致
5. **不重复工具参数表**——避免两边漂移，引用 Nage 文档

## 已知坑

- **HermesAgent 的 skill 格式未确认**：`platforms/hermes-agent/SKILL.md` 当前是占位文件，等用户提供官方 example 才能补全
- **skill 版本号**当前跟 Nage 同步，但应该独立（待办：版本策略）
- **CI 未配**：还没有 GitHub Actions（待办：跑 E2E + 自动 build skill 产物）
- **OpenClaw / Claude Code / Cursor 三个平台的 SKILL.md body 内容高度重复**（platforms/openclaw/SKILL.md = 根 SKILL.md body + OpenClaw 安装说明），改根 SKILL.md 时需要手动同步 platforms/openclaw/SKILL.md；未来要么做 build script 自动生成，要么接受漂移

## 当前 Nage 上下文快照（v1.4.0）

- 18 MCP 工具（5 读 + 12 写 + 1 空间）
- 4 resources + 3 prompts
- 双轨鉴权（cookie + Bearer）
- Scope 二档（reader / editor）
- Per-token 速率限制（60 req/min）
- 所有 `update_*` 工具是 partial update
- 图片 URL 也需鉴权（M10 修复后）

完整 Nage 接入文档：https://github.com/faninx/Nage/blob/master/docs/mcp-integration.md

## 用户偏好

- 中文沟通
- "先确认再动手" 决策风格
- 增量开发，每完成一个 sub-phase 才 commit
- E2E 优先
- 一致性强（格式、命名、license 与 Nage 主项目对齐）
