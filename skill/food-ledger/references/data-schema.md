# 数据结构与字段说明

页面状态存在 `localStorage['foodledger.v1']`，结构由 `normalizeState()` 兜底补全。助手只通过源码里的 `PENDING*` 数组写入。

## state

```js
{
  batches: [ { id, name, qty, remaining, unit, unitPrice, amount, date, time } ],  // 采购批次（先买先扣按 date 升序；展示按 date+time 新到旧，用完沉底）
  meals:   [ { id, date, slot, time, dish, people, members:[memberId], total, perPerson, items:[{name,qty,unit,cost,price}] } ],
  waste:   [ { date, name, qty, unit, cost } ],        // 报废，不计入餐费
  standards: [ { id, name, alias, units:{ '个':4, '颗':45 }, note } ],  // 换算标准
  recipes: [ { id, name, people, note, items:[{name,qty,unit}] } ],     // 菜谱（1 份的量）
  members: [ { id:'me', name:'我', me:true }, { id:'m1', name:'室友', me:false } ],  // 成员；me 是付钱方
  payments:[ { id, memberId, amount, date, note } ],     // 收款记录（按 date 先后冲抵餐次）
  applied: [ 'block-id-1', 'block-id-2' ],               // 已应用的 PENDING block
  settings:{ people: 2 },
  demo: false                                            // true 表示还是示例数据
}
```

## PENDING（采购入库）

| 字段 | 必填 | 说明 |
|---|---|---|
| id | 是 | 唯一 block id，建议 `来源-日期-序号`，如 `hema-20261228b` |
| items[].name | 是 | 食材名，尽量与库存已有名对齐 |
| items[].qty | 是 | > 0 |
| items[].unit | 是 | 克 / 千克 / 个 / 只 / 盒 / 袋 / 瓶 … |
| items[].amount | 二选一 | 实付小计（推荐） |
| items[].unitPrice | 二选一 | 单价，amount = qty × unitPrice |
| items[].date | 否 | 入库日期，缺省今天 |
| items[].time | 否 | 入库时分，`HH:MM`，如 `13:25`；只用于展示和排序，缺省为空 |

## PENDING_MEALS（一餐）

| 字段 | 必填 | 说明 |
|---|---|---|
| id | 是 | 唯一 block id |
| date | 否 | 缺省今天 |
| slot | 否 | 餐次时段：早餐 / 午餐 / 下午 / 晚餐，缺省为空 |
| time | 否 | 进餐时分，`HH:MM`，如 `19:30`；只用于展示，缺省为空 |
| dish | 是 | 菜名（也是「存菜谱」时的默认名） |
| people | 否 | 参与人数，缺省 1；实际以 `members` 勾选的成员数为准 |
| members | 否 | 参与这餐分摊的成员 id 列表；缺省只含「我」。成员从全局名单里按餐勾选，可在成员管理里增改 |
| items[].name/qty/unit | 是 | 用量；库存里有的食材由库存单价自动算成本 |
| items[].price | 否 | 库外食材（外面吃、不在库存里）的单价（元/单位）；填了就按 `price × qty` 计入这餐成本，缺省或 0 则按 0 记 |

## PENDING_RECIPES（菜谱）

| 字段 | 必填 | 说明 |
|---|---|---|
| id | 是 | 唯一 block id |
| name | 是 | 菜名，同名不会重复创建 |
| people | 否 | 默认份数对应人数，缺省 2 |
| items[].name/qty/unit | 是 | 1 份的用量，单位可写 个/颗/瓣/克 |

## PENDING_PAYMENTS（收款）

| 字段 | 必填 | 说明 |
|---|---|---|
| id | 是 | 唯一 block id |
| member | 是 | 成员名字（与 `members[].name` 对齐，模糊可匹配） |
| amount | 是 | **这次实际收到的钱**，不是待收总额 |
| date | 否 | 收款日期，缺省今天 |
| note | 否 | 备注，如「微信转了」 |

冲抵规则：收款按 `date` 升序，依次抵掉最早那几餐里对方尚未结清的部分；某餐抵满即视为「已结清」，移到历史里。

## 欠款相关函数（源码内，便于核对）

- `debtLedger()` → 每个非我成员 `{ owes, paid, rest, items:[{mealId,date,dish,share,settled}] }`
- `settleMap()` → 每餐 `{ owes, rest, settled, who }`（谁还欠这一餐）
- `totalRest()` → 全部待收合计
- `mealMembers(meal)` → 该餐参与成员 id 列表（缺省时按 people 取前几位）

## 换算函数（源码内，便于核对）

- `toStock(name, qty, unit)` → 把配方用量折算成库存单位（`{qty, unit, note}`）
- `gramsFor(name, unit)` → 该食材该计数单位的单件克重
- `recipeCost(recipe, factor)` → 按当前库存价估算成本，返回 `{total, missing}`
- `cookRecipeById(id, factor, people, date)` → 按菜谱记一餐

## 备份格式

「导出备份」产出 `{ batches, meals, waste, standards, recipes, settings }`，「导入录入」可整份恢复；也能只贴一组数组或单个 `{meal}`。
