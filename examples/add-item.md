# 工作流示例：加物品

**目标**：根据自然语言描述，识别 + 创建 1 个或多个物品。

## 用户 prompt 模板

> 加个物品：[name]，数量 [N]，[可选：位置 / 分类 / 标签 / 过期时间 / 价格 / 单位]

例子：

> 加个物品：充电宝，2 个，书房
> 加：鲜牛奶 5 盒 厨房冰箱 7月5号过期
> 加三个东西：电池、螺丝刀、胶带

## agent 决策树

```
1. 用户给了 spaceId？
   - 是 → 继续
   - 否 → list_spaces 让用户确认

2. 用户给了位置名 / 分类名 / 标签名？
   - 是 → list_* 找 id
   - 否 → 跳过（创建时不传）

3. 用户没给必填字段 (name, quantity)？
   - name 必填 → 反问
   - quantity 必填 ≥1 → 反问（默认 1）

4. 调用 create_item
```

## agent 工具调用（例子）

```ts
// 用户："加个物品：充电宝，2 个，书房"
const spaces = await mcp.callTool("list_spaces", {})
//   → user confirms spaceId = 1

const locs = await mcp.callTool("list_locations", { spaceId: 1 })
//   → find "书房" location id = 5

const result = await mcp.callTool("create_item", {
  spaceId: 1,
  name: "充电宝",
  quantity: 2,
  locationId: 5,
})
//   → { id: 137 }

// 确认给用户
"已创建：充电宝（id 137），数量 2，位置 书房"
```

## 批量加

```
用户："加三个东西：电池、螺丝刀、胶带"
```

```ts
const items = ["电池", "螺丝刀", "胶带"]
const ids = []
for (const name of items) {
  const r = await mcp.callTool("create_item", { spaceId, name, quantity: 1 })
  ids.push(r.id)
  // 60 req/min 限速：3 个 OK；> 60 才需要分批
}
```

## 错误处理

- `name` 缺失 → 反问"物品叫什么？"
- `quantity` 缺失 → 默认 1，或反问
- `expiredAt` 格式非 ISO → 用 `new Date(text).toISOString()` 转换
- 位置名找不到 → 列出该空间所有位置让用户选
