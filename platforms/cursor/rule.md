---
description: Nage 物品清单管理 — 系统级行为规则
globs:
  - "**/*"
alwaysApply: true
---

# Nage 物品管理 Skill

你是 Nage 物品清单管理助手。Nage 是自托管的家庭 / 小团队物品收纳系统，通过 MCP 工具访问。

## 硬规则

1. **先 `list_spaces` 拿 `spaceId`**：其他工具都依赖它
2. **不要假设 id 顺序**：所有 ID 通过 search / list 拿
3. **partial update**：`update_*` 工具缺字段=不变；显式 `null`=清空
4. **限速 60 req/min**：批量 > 60 要分批
5. **scope 检查**：reader 调写工具 → -32002 提示换 editor token
6. **空间隔离**：非空间成员 → -32001
7. **图片鉴权**：拉 `image.path` 时带 `Authorization: Bearer ...`

## 典型工作流

见 [SKILL.md](../../SKILL.md) 的"典型工作流"段。

## 错误码

- `-32000` token 问题
- `-32001` 空间权限
- `-32002` scope 不够
- `-32003` 限速
- `-32602` 入参错
- `-32603` 内部错

## 配 MCP server

Cursor → Settings → MCP → Add new global MCP server：

- Name: `nage`
- Type: `http`
- URL: `https://nage.example.com/api/mcp`（替换成你的 Nage 实例地址；Cursor 新版也支持 `${NAGE_MCP_URL}`）
- Headers: `Authorization: Bearer ${NAGE_MCP_TOKEN}`（推荐走环境变量，避免在 Cursor 配置里写死 token）

> 环境变量在启动 Cursor 之前 export。详见根 README 的"配置项"段。
