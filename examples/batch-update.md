# 工作流示例：批量更新

**目标**：对多个物品做同样的修改（加标签、改分类、清空位置等）。

## ⚠️ 限速风险

- 单 token 默认 60 req/min
- 批量 ≥ 60 必须分批，每批后 sleep

## 通用模板

```ts
async function batchUpdate(
  itemIds: number[],
  patch: Record<string, unknown>,
  spaceId: number
) {
  const BATCH_SIZE = 50
  const BATCH_DELAY_MS = 1100 // 略 > 60/min 速率

  for (let i = 0; i < itemIds.length; i += BATCH_SIZE) {
    const batch = itemIds.slice(i, i + BATCH_SIZE)
    await Promise.all(
      batch.map((id) =>
        mcp.callTool("update_item", { spaceId, id, ...patch })
      )
    )
    if (i + BATCH_SIZE < itemIds.length) {
      await sleep(BATCH_DELAY_MS)
    }
  }
}
```

## 例子：给 100 个物品加同一个标签

```ts
// 1. 创建标签（如不存在）
const tag = await mcp.callTool("create_tag", {
  spaceId,
  name: "Q3-盘库",
  color: "#ff8800",
})

// 2. 拿要打标的物品 id
const allItems = []
for (let page = 1; ; page++) {
  const r = await mcp.callTool("search_items", { spaceId, page })
  allItems.push(...r.items)
  if (page >= r.totalPages) break
}

// 3. 分批更新（每批 50，间隔 1.1 秒）
await batchUpdate(
  allItems.map((i) => i.id),
  { tagIds: [tag.id] }, // partial：tagIds 数组会替换全部 tag
  spaceId
)
```

## 例子：清空所有物品的位置

```ts
const allItems = []
for (let page = 1; ; page++) {
  const r = await mcp.callTool("search_items", { spaceId, page })
  allItems.push(...r.items)
  if (page >= r.totalPages) break
}

await batchUpdate(
  allItems.map((i) => i.id),
  { locationId: null }, // partial：传 null = 清空
  spaceId
)
```

## 例子：统一延长 30 天到期

```ts
const allItems = []
for (let page = 1; ; page++) {
  const r = await mcp.callTool("search_items", { spaceId, page })
  allItems.push(...r.items)
  if (page >= r.totalPages) break
}

const newExpiry = new Date()
newExpiry.setDate(newExpiry.getDate() + 30)
const newExpiryIso = newExpiry.toISOString()

await batchUpdate(
  allItems.map((i) => i.id),
  { expiredAt: newExpiryIso },
  spaceId
)
```

## 错误处理

- `-32003`（限速）→ 读 `Retry-After` 头，等够秒数再重试该批
- `-32602`（入参错）→ 可能是 `tagIds` 数组里有无效 id（`update_item` 不校验 tag 属于哪个空间，agent 需自检）
- 用户中断 → 记下进度，下次可以"继续刚才的批次"（用游标分页）

## ⚠️ `tagIds` 的坑

`update_item` 的 `tagIds` 是 **替换语义**（不是追加）：

```ts
// 当前 tags: [1, 2]
{ id, tagIds: [3] }
//   → tags 变成 [3]，1 和 2 没了！
```

要"追加"标签：先 `get_item` 拿当前 tagIds，merge，再 `update_item`。
要"删除单个标签"：同上。
要"清空所有标签"：`{ id, tagIds: [] }`。
