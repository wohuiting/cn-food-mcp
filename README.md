# cn-food-mcp

中国食物营养数据 MCP server：收录 2387 种食物，其中 1344 条为《中国食物成分表·标准版（第 6 版）》官方最新数据，另有 1043 条旧版成分表条目补遗（标记 `source: legacy`）。

> **上游状态（2026-12-23）**：原仓库 `ruffood/cn-food-mcp` 已被作者删除，npm 包 `cn-food-mcp` 已于
> 2026-11-26 撤包（unpublish）。本仓库是从 iflow-mcp 的 fork 镜像保全下来的源码备份
> （提交历史始于 2026-04-13），MIT 许可证。数据已于 2026-12-23 更新至官方最新版。

## 数据源与版本

| 来源 | 条目数 | 口径 | 标记 |
|---|---|---|---|
| 国家食品安全风险评估中心公众查询平台（nlc.chinanutri.cn/fq/，中国疾控中心营养与健康所） | 1344 | 《中国食物成分表》标准版第 6 版（第一册 2018 / 第二册 2019，现行最新版） | `source: "cnfct6"` |
| 原作者打包数据（旧版成分表条目，第 6 版未收录） | 1043 | 旧版口径，未再更新 | `source: "legacy"` |

说明：

- 能量：官方平台仅提供 kJ，已按 1 kcal = 4.184 kJ 换算为 kcal（`energy` 字段，保留 1 位小数）。
- 维生素 A：第 6 版修订了表达方式，官方数据直接对应 `vitamin_a`；`retinol_equivalent` 仅 legacy 条目有值。
- 第 6 版新增字段：`edible_part`（食部，%）、`cholesterol`（胆固醇，mg）、`iodine`（碘，μg）——legacy 条目无这三项。
- 部分官方条目命名为"均值"形式（如"酱油(均值)"），旧版同名条目已被官方数据覆盖。
- 数据为静态快照（抓取于 2026-12-23），不随官方平台自动更新。

## 安装

npm 渠道已失效，**只能从源码构建**。依赖 Node.js 18+：

```bash
git clone https://github.com/wohuiting/cn-food-mcp.git
cd cn-food-mcp
npm install
npm run convert-data   # data2027.csv → src/data/foods.json
npm run build          # 产物输出到 dist/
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
    { "field": "cholesterol", "name_cn": "胆固醇", "name_en": "Cholesterol", "unit": "mg" },
    { "field": "iodine", "name_cn": "碘", "name_en": "Iodine", "unit": "μg" },
    "... 共 28 项"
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
      "id": 75,
      "name": "豆腐(均值)",
      "energy_kcal": 81.7,
      "protein_g": 8.1,
      "fat_g": 3.7,
      "carbohydrate_g": 4.2
    },
    {
      "id": 76,
      "name": "豆腐(北)",
      "energy_kcal": 99.2,
      "protein_g": 12.2,
      "fat_g": 4.8,
      "carbohydrate_g": 2
    }
  ]
}
```

### `get_nutrition`

按 ID 获取某种食物的完整营养数据（ID 来自 `search_food`）。

**参数：**
- `food_id` (number) — 食物 ID

**示例：** `{ "food_id": 721 }`

```json
{
  "id": 721,
  "name": "鸡蛋(白皮)",
  "energy": 137.2,
  "protein": 12.7,
  "carbohydrate": 1.5,
  "fat": 9,
  "water": 75.8,
  "fiber": null,
  "ash": 1,
  "vitamin_a": null,
  "carotene": null,
  "retinol_equivalent": null,
  "vitamin_b1": 0.09,
  "vitamin_b2": 0.31,
  "niacin": 0.2,
  "vitamin_c": null,
  "vitamin_e": null,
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
  "edible_part": 87,
  "cholesterol": 585,
  "iodine": null,
  "source": "cnfct6",
  "unit": 100
}
```

### `compare_foods`

对比 2–5 种食物的营养成分（并排展示，每 100g）。

**参数：**
- `food_ids` (number[]) — 2–5 个食物 ID 数组

**示例：** `{ "food_ids": [721, 722, 726] }`

```json
{
  "unit": 100,
  "foods": [
    { "id": 721, "name": "鸡蛋(白皮)", "energy": 137.2, "protein": 12.7, "fat": 9, "..." : "..." },
    { "id": 722, "name": "鸡蛋(红皮)", "energy": 155.4, "protein": 12.8, "fat": 11.1, "..." : "..." },
    { "id": 726, "name": "蛋黄（鸡蛋黄）", "energy": 325, "protein": 15.2, "fat": 28.2, "..." : "..." }
  ]
}
```

### `filter_by_nutrient`

按营养素数值范围筛选食物（如找高蛋白、低脂肪）。

**参数：**
- `nutrient` (string) — 以下之一：`energy`、`protein`、`carbohydrate`、`fat`、`water`、`fiber`、`ash`、`vitamin_a`、`carotene`、`retinol_equivalent`、`vitamin_b1`、`vitamin_b2`、`niacin`、`vitamin_c`、`vitamin_e`、`potassium`、`sodium`、`calcium`、`magnesium`、`iron`、`manganese`、`zinc`、`copper`、`phosphorus`、`selenium`、`edible_part`、`cholesterol`、`iodine`
- `min` (number, 可选) — 最小值（含）
- `max` (number, 可选) — 最大值（含）
- `limit` (number, 可选) — 返回上限，默认 20
- `sort` (`"asc"` | `"desc"`, 可选) — 排序方向，默认 `"desc"`

**示例：** `{ "nutrient": "protein", "min": 60, "sort": "desc", "limit": 3 }`

```json
{
  "nutrient": "protein",
  "count": 3,
  "foods": [
    { "id": 796, "name": "金鲨鱼翅(干)", "protein": 84.1 },
    { "id": 1875, "name": "骆驼掌", "protein": 72.8 },
    { "id": 1892, "name": "曼氏无针乌贼", "protein": 65.3 }
  ]
}
```

## 许可证

MIT
