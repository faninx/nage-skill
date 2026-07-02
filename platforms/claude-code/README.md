# Claude Code 集成

## 1. 配 MCP server（项目根目录）

直接复制仓库里的 `mcp.json`（已用 `${VAR}` 形式，token 走环境变量）：

```bash
cp ../nage-skill/mcp.json .mcp.json
```

> 也可以手写一个，但建议用仓库里的版本，配置格式统一。

## 1.5. 设置环境变量

`mcp.json` 用 `${NAGE_MCP_URL}` 和 `${NAGE_MCP_TOKEN}` 两个变量，在启动 Claude Code 之前 export：

```bash
export NAGE_MCP_URL='https://nage.example.com/api/mcp'   # ← 替换成你的 Nage 实例地址
export NAGE_MCP_TOKEN=nage_mcp_xxxxxxxx...
```

或者用 `.env` + direnv 方案（见根 README）。

> 验证：`claude mcp list` 应该看到 `nage: ${NAGE_MCP_URL} - ✓ Connected`

## 2. 装 skill（可选但强烈推荐）

Claude Code 1.0+ 支持 Skills 目录布局：

```bash
mkdir -p ~/.claude/skills/nage
cp ../nage-skill/SKILL.md ~/.claude/skills/nage/SKILL.md
```

或者项目级：

```bash
mkdir -p .claude/skills/nage
cp ../nage-skill/SKILL.md .claude/skills/nage/SKILL.md
```

## 3. 测试

跟 Claude Code 说：

> 列出我的 Nage 空间

应该看到 `list_spaces` 调用和你的空间列表。
