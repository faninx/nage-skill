# 工作流示例：保质期审计

**目标**：找出 N 天内即将过期的物品，输出汇总表 + 处理建议。

## 用户 prompt 模板

> 帮我审计 Nage 空间 [空间名] 里 7 天内过期的物品

## agent 执行的工具调用

```ts
// 1. 确认 space
const spaces = await mcp.callTool("list_spaces", {})
//   → 让用户确认是哪个 spaceId

// 2. 拿结构和即将过期物品
const tags = await mcp.callTool("list_tags", { spaceId })
const cats = await mcp.callTool("list_categories", { spaceId })
const items = await mcp.callTool("search_items", { spaceId, exp: "7d" })
//   → items[] 全部是 7 天内过期

// 3. 逐个 get_item 拿完整信息
for (const item of items) {
  const detail = await mcp.callTool("get_item", { spaceId, itemId: item.id })
  // 输出汇总行
}
```

## agent 输出格式

```markdown
## Nage 空间「<name>」—— 7 天内过期物品（共 N 件）

| 名称 | 分类 | 位置 | 标签 | 数量 | 过期日期 | 距今 |
|---|---|---|---|---|---|---|
| 鲜牛奶 | 食品 | 厨房-冰箱 | / | 1 | 2026-07-05 | 3 天 |
| 面包 | 食品 | 厨房-冰箱 | / | 2 | 2026-07-08 | 6 天 |

### 建议
- 鲜牛奶：尽快吃掉
- 面包：3 天内吃完或冷冻
```

## 利用 `audit_expiring_soon` Prompt

agent 也可以调 Nage 的预定义 prompt：

```ts
const { messages } = await mcp.getPrompt({
  name: "audit_expiring_soon",
  arguments: { spaceId, days: 7 },
})
// messages[0].content.text 是结构化提示词
// agent 拿这个当 todo 清单
```
