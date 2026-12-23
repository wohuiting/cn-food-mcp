# cn-food-mcp

中国食物营养数据 MCP server：收录约 1725 种食物，每种提供 25 项营养素（每 100g）。

> **上游状态（2026-12-23）**：原仓库 `ruffood/cn-food-mcp` 已被作者删除，npm 包 `cn-food-mcp` 已于
> 2026-11-26 撤包（unpublish）。本仓库是从 iflow-mcp 的 fork 镜像保全下来的源码备份
> （提交历史始于 2026-04-13），MIT 许可证。

## 安装

npm 渠道已失效，**只能从源码构建**。依赖 Node.js 18+：

```bash
git clone https://github.com/wohuiting/cn-food-mcp.git
cd cn-food-mcp
npm install
npm run build   # 产物输出到 dist/
node dist/index.js
```

### Hermes / Claude Desktop / Cursor

配置中将 `command` 指向构建产物即可（**不要**再写 `npx -y cn-food-mcp`，会 404）：

```json
{
  "mcpServers": {
    "cn-food": {
      "command": "node",
      "args": ["/绝对路径/cn-food-mcp/dist/index.js"]
    }
  }
}
```

## 工具

### `list_nutrients`

列出全部可查询的营养素字段，含中英文名称与单位。

**参数：** 无

**示例：** `{}`

```json
{
  "per_100g": true,
  "nutrients": [
    { "field": "energy", "name_cn": "能量", "name_en": "Energy", "unit": "kcal" },
    { "field": "protein", "name_cn": "蛋白质", "name_en": "Protein", "unit": "g" },
    { "field": "carbohydrate", "name_cn": "糖类", "name_en": "Carbohydrate", "unit": "g" },
    { "field": "fat", "name_cn": "脂肪", "name_en": "Fat", "unit": "g" },
    { "field": "vitamin_a", "name_cn": "维生素A", "name_en": "Vitamin A", "unit": "μg" },
    { "field": "calcium", "name_cn": "钙", "name_en": "Calcium", "unit": "mg" },
    "... 共 25 项"
  ]
}
```

### `search_food`

按名称搜索食物。

**参数：**
- `query` (string) — 食物名称关键词

**示例：** `{ "query": "豆腐" }`

```json
{
  "count": 20,
  "foods": [
    {
      "id": 285,
      "name": "豆腐",
      "energy_kcal": 81,
      "protein_g": 8.1,
      "fat_g": 3.7,
      "carbohydrate_g": 3.8
    },
    {
      "id": 286,
      "name": "豆腐(北)",
      "energy_kcal": 98,
      "protein_g": 12.2,
      "fat_g": 4.8,
      "carbohydrate_g": 1.5
    }
  ]
}
```

### `get_nutrition`

按 ID 获取某种食物的完整营养数据（ID 来自 `search_food`）。

**参数：**
- `food_id` (number) — 食物 ID

**示例：** `{ "food_id": 579 }`

```json
{
  "id": 579,
  "name": "鸡蛋(白皮)",
  "energy": 138,
  "protein": 12.7,
  "carbohydrate": 1.5,
  "fat": 9,
  "water": 75.8,
  "fiber": 0,
  "ash": 1,
  "vitamin_a": 310,
  "carotene": 0,
  "retinol_equivalent": 310,
  "vitamin_b1": 0.09,
  "vitamin_b2": 0.31,
  "niacin": 0.2,
  "vitamin_c": 0,
  "vitamin_e": 1.23,
  "potassium": 98,
  "sodium": 94.7,
  "calcium": 48,
  "magnesium": 14,
  "iron": 2,
  "manganese": 0.03,
  "zinc": 1,
  "copper": 0.06,
  "phosphorus": 176,
  "selenium": 16.55,
  "unit": 100
}
```

### `compare_foods`

对比 2–5 种食物的营养成分（并排展示，每 100g）。

**参数：**
- `food_ids` (number[]) — 2–5 个食物 ID 数组

**示例：** `{ "food_ids": [579, 580, 586] }`

```json
{
  "unit": 100,
  "foods": [
    { "id": 579, "name": "鸡蛋(白皮)", "energy": 138, "protein": 12.7, "fat": 9, "..." : "..." },
    { "id": 580, "name": "鸡蛋(红皮)", "energy": 156, "protein": 12.8, "fat": 11.1, "..." : "..." },
    { "id": 586, "name": "鸡蛋黄", "energy": 328, "protein": 15.2, "fat": 28.2, "..." : "..." }
  ]
}
```

### `filter_by_nutrient`

按营养素数值范围筛选食物（如找高蛋白、低脂肪）。

**参数：**
- `nutrient` (string) — 以下之一：`energy`、`protein`、`carbohydrate`、`fat`、`water`、`fiber`、`ash`、`vitamin_a`、`carotene`、`retinol_equivalent`、`vitamin_b1`、`vitamin_b2`、`niacin`、`vitamin_c`、`vitamin_e`、`potassium`、`sodium`、`calcium`、`magnesium`、`iron`、`manganese`、`zinc`、`copper`、`phosphorus`、`selenium`
- `min` (number, 可选) — 最小值（含）
- `max` (number, 可选) — 最大值（含）
- `limit` (number, 可选) — 返回上限，默认 20
- `sort` (`"asc"` | `"desc"`, 可选) — 排序方向，默认 `"desc"`

**示例：** `{ "nutrient": "protein", "min": 30, "sort": "desc", "limit": 3 }`

```json
{
  "nutrient": "protein",
  "count": 3,
  "foods": [
    { "id": 875, "name": "骆驼掌", "protein": 72.8 },
    { "id": 899, "name": "曼氏无针乌贼", "protein": 65.3 },
    { "id": 959, "name": "墨鱼(干)", "protein": 65.3 }
  ]
}
```

## 许可证

MIT
