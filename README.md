# Nage MCP Skill

让 AI agent（OpenClaw / HermesAgent / Claude Code / Cursor / 其他 MCP 兼容平台）能通过标准 MCP 协议读写你的 [Nage](https://github.com/faninx/Nage) 物品清单。

**版本**：配套 Nage v1.4.0+（MCP Server 全套 18 工具）

## 🎯 30 秒接入

1. **生成 MCP token**：登录 Nage → 顶栏头像 → **MCP 令牌** → **新建令牌**（选作用域：只读 / 可写）→ **复制完整 token**
2. **配置平台**（以 Claude Code 为例）：

   ```bash
   # 在你的项目根目录建 .mcp.json
   cat > .mcp.json <<'EOF'
   {
     "mcpServers": {
       "nage": {
         "type": "http",
         "url": "https://your-nage.example.com/api/mcp",
         "headers": { "Authorization": "Bearer nage_mcp_<你的 token>" }
       }
     }
   }
   EOF
   ```

3. **装 skill**：

   | 平台 | 装法 |
   |---|---|
   | Claude Code | 复制 `skill.md` 内容到 `.claude/skills/nage/SKILL.md` |
   | Cursor | Cursor → Settings → Rules → Add new rule → 粘贴 `skill.md` |
   | OpenClaw | 复制 `platforms/openclaw/skill.yaml` 到 OpenClaw 的 skills 目录 |
   | HermesAgent | 复制 `platforms/hermes-agent/skill.toml` 到 Hermes 的 skills 目录 |
   | 其他 MCP 客户端 | 只需要 `mcp.json` + `skill.md`（prompt 注入） |

4. **测试**：跟 agent 说 `"列出我的 Nage 空间"`，应该看到你的空间列表。

## 📦 文件结构

```
nage-skill/
├── README.md              ← 你正在读
├── skill.md               ← 核心：system prompt / agent 行为
├── mcp.json              ← 标准 MCP server 配置
├── CLAUDE.md             ← 未来 Claude 会话读这个了解项目背景
├── CHANGELOG.md
├── LICENSE                ← GPL v3（跟 Nage 同）
├── platforms/
│   ├── claude-code/      ← Claude Code 集成（.mcp.json + SKILL.md）
│   ├── cursor/           ← Cursor 集成（rule 格式）
│   ├── openclaw/         ← OpenClaw 集成（待补具体格式）
│   └── hermes-agent/     ← HermesAgent 集成（待补具体格式）
└── examples/
    ├── audit-expiring.md  ← 演示：保质期审计
    ├── add-item.md        ← 演示：加物品
    └── batch-update.md    ← 演示：批量操作
```

## 🔧 配置项

`mcp.json` 必填字段：

| 字段 | 说明 |
|---|---|
| `url` | 你的 Nage 实例地址，结尾 `/api/mcp` |
| `headers.Authorization` | `Bearer nage_mcp_<43 字符 token>`（在 Nage → MCP 令牌 页生成） |

`PUBLIC_URL`（在 Nage `.env` 里）必须正确配，否则反代后的 Origin 校验会拒绝请求。

## 🔐 鉴权与作用域

| 概念 | 说明 |
|---|---|
| **token 粒度** | per-user（一个 token 对应一个用户的所有空间访问权） |
| **scope 二档** | `reader`（只读）/ `editor`（可写）；reader 调写工具 → -32002 |
| **空间隔离** | 所有读/写工具都要传 `spaceId`；非空间成员 → -32001 |
| **速率限制** | 默认 60 req/min/token；超限 → -32003（带 `Retry-After` 头） |

agent 遇到 -32001 提示用户确认 spaceId；遇到 -32002 提示用户换 editor token。

## 📋 18 个工具速查

| 类别 | 工具 | 说明 |
|---|---|---|
| 空间 | `list_spaces` | 列出 caller 有访问权的所有空间 |
| 读 | `list_locations` / `list_categories` / `list_tags` / `search_items` / `get_item` | 各种读操作 |
| 物品写 | `create_item` / `update_item` / `delete_item` | 需要 editor scope |
| 位置写 | `create_location` / `update_location` / `delete_location` | 需要 editor scope |
| 分类写 | `create_category` / `update_category` / `delete_category` | 需要 editor scope |
| 标签写 | `create_tag` / `update_tag` / `delete_tag` | 需要 editor scope |

完整参数表见 [Nage 文档 `docs/mcp-integration.md`](https://github.com/faninx/Nage/blob/master/docs/mcp-integration.md)（本 skill 不重复，避免漂移）。

## 📝 写 agent system prompt 用的核心规则（节选自 `skill.md`）

```text
1. 先 list_spaces 拿 spaceId（其他工具都依赖它）
2. 不要假设 id 顺序，所有 ID 都通过 search / list 拿
3. 所有 update_* 是 partial update：缺字段=不变；显式 null=清空；显式值=改
4. 限速 60 req/min，批量超过 60 个要分多次（建议每次 50 个 + 1 秒 sleep）
5. 错误码：-32000 token / -32001 空间 / -32002 scope / -32003 限速 / -32602 入参 / -32603 内部
6. 图片 URL 也需 auth（fetch 时带 Bearer 或 cookie）
```

完整版见 `skill.md`。

## 🤝 与 Nage 同步

- Nage 主项目：[faninx/Nage](https://github.com/faninx/Nage)
- 工具定义在 Nage 仓库的 `src/lib/mcp/tools/*` 单一来源
- 当 Nage 加/改/删工具时，**本 skill 不需要改**（agent 通过 MCP `tools/list` 自动看到最新工具）
- **需要改 skill.md 的情况**：行为规则变化、错误处理改进、新的工作流

## 🛠️ 开发

```bash
# 1. 启一个 Nage 实例供测试
cd ../Nage
pnpm dev  # http://localhost:3000

# 2. 在 Nage → MCP 令牌 生成一个 token（scope: editor 方便测全）

# 3. 编辑 mcp.json 填 token，测试 skill 工作流
cd ../nage-skill
$EDITOR mcp.json

# 4. 提交
git add -A
git commit -m "..."
```

## 📜 License

GPL v3（与 Nage 主项目保持一致）。详见 [LICENSE](LICENSE)。
