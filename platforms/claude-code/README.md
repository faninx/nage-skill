# Claude Code 集成

## 1. 配 MCP server（项目根目录）

```bash
# 在你的项目根目录
cat > .mcp.json <<EOF
{
  "mcpServers": {
    "nage": {
      "type": "http",
      "url": "https://your-nage.example.com/api/mcp",
      "headers": { "Authorization": "Bearer nage_mcp_<your-token>" }
    }
  }
}
EOF
```

> 验证：`claude mcp list` 应该看到 `nage: https://your-nage.example.com/api/mcp - ✓ Connected`

## 2. 装 skill（可选但强烈推荐）

Claude Code 1.0+ 支持 Skills 目录布局：

```bash
mkdir -p ~/.claude/skills/nage
cp ../nage-skill/skill.md ~/.claude/skills/nage/SKILL.md
```

或者项目级：

```bash
mkdir -p .claude/skills/nage
cp ../nage-skill/skill.md .claude/skills/nage/SKILL.md
```

## 3. 测试

跟 Claude Code 说：

> 列出我的 Nage 空间

应该看到 `list_spaces` 调用和你的空间列表。
