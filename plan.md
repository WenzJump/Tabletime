# 食刻 · 第一版实施计划

> **依据**：`design.md`（已确认）、`pdr.md`（105 条需求）
> **范围**：最小闭环——菜谱库（含预置示例）+ 今晚怎么做（生成/执行人/冲突/调整）+ 打印 + 备份
> **第二版再做**：首页、三餐安排、库存管理、月视图
> **交付形态**：单文件 `shike.html`，双击用浏览器打开

---

## 技术选型

| 项 | 选择 | 理由 |
| --- | --- | --- |
| 形态 | 单个 HTML（内联 CSS/JS，无外部依赖） | 无网络、无安装、双击即用 |
| 存储 | localStorage，键 `shike.data.v1` | 刷新/关机不丢，符合无云数据库要求 |
| 备份 | 导出/导入 JSON（含 version） | 对应 BK-001～006 |
| 时间 | 相对分钟数 + 绝对钟点显示 | 对应 GA-001 |
| 拖拽 | 原生 mouse 事件，整块平移 | 无第三方库 |
| 测试 | 页面内「自检」按钮运行断言 | 小白可自行验证 |

---

## 数据结构

```
DB = {
  version: 1,
  recipes: [{
    id, name, servings, nutrition:{kcal,protein,fat,carbs},
    ingredients:[{name, qty, unit, form}],
    steps:[{
      id, order, stage, type, waitSub, tool, resource,
      needsPerson, minLevel, duration, note
    }]
  }],
  schedule: {
    date, mealType, dinnerTime,
    selectedRecipeIds: [],
    chefs: [{id, name, level}],   // 主厨固定 id='chef'
    generated: [{stepId, recipeId, start, end, resource, chefId, isCritical, isDelayed}],
    manual: {stepId: {start, end, resource, chefId}}
  }
}
```

**枚举**：
- stage: `thaw / wash / cut / marinate / precook / cook / plate`（顺序即硬约束）
- type: `prep / cook / wait / serve`
- waitSub: `away / watch / overnight`
- resource: `none / stove / prep / appliance:<name>`
- minLevel: `L1 / L2 / L3 / chef`（主厨等级最高）

---

## 任务拆解

### T1 骨架与存储（约 10 分钟）
- 文件：`shike.html` 的 `<style>` + `Storage` 对象
- 函数：`loadDB()`, `saveDB()`, `exportJSON()`, `importJSON(file)`
- 验证：新增一道菜后刷新仍在；导出再导入数据一致

### T2 预置示例菜（约 5 分钟）
- 函数：`seedRecipes()`
- 内容：番茄炒蛋（8 步）、红烧肉（10 步，含跨天/静置/慢炖）
- 验证：首次打开自动出现两道菜；可编辑、可删除

### T3 菜谱库 CRUD（约 25 分钟）
- 函数：`renderRecipes()`, `openRecipeForm(id)`, `saveRecipe()`, `deleteRecipe(id)`
- 步骤编辑器：增删行、上下移动、字段下拉（阶段/类型/子类/资源/等级）
- 动作模板：7 个内置模板，选择后展开原子步骤（TM-001～005）
- 验证：新建菜谱含全部字段；删除有确认框；模板展开正确

### T4 提前准备清单（约 10 分钟）
- 函数：`buildAheadList(selectedRecipes, dinnerTime)`
- 规则：跨天步骤按 `最晚启动 = 开餐 − 时长` 倒推（AH-001～005）
- 验证：红烧肉解冻 8 小时 → 显示前一日 10:30

### T5 生成算法（约 40 分钟，核心）
- 函数：`generateTimeline(schedule, recipes)`
- 步骤：
  1. 过滤跨天步骤 → 提前清单
  2. 每菜步骤按 `(stageIdx, order)` 排序
  3. 倒推每步 `latestEnd = dinner − 后续步骤时长之和`
  4. 按 `latestEnd` 升序排所有步骤（紧急优先）
  5. 每步在 `[max(T0, 前驱结束), latestEnd − duration]` 内找最早满足资源与执行人空闲的位置
  6. 执行人分配：等级满足者中最早空闲优先，主厨兜底（AS-004）
  7. 资源分配：stove → stoveA/stoveB 择空；prep 容量 1；电器按名生成泳道
  8. 找不到空窗 → 放到最早可用位置并标记 `isDelayed`，触发人手不足提示（GA-008）
- 验证：番茄炒蛋不产生并行；红烧肉+番茄炒蛋在慢炖窗口内并行；无资源冲突

### T6 时间线 UI（约 30 分钟）
- 函数：`renderTimeline()`, `renderLanes()`, `renderChefRows()`
- 泳道：灶眼 A → 灶眼 B → 切配区 → 电器（按需）；下方按执行人分组
- 步骤块：类型配色 + 阶段角标 + 菜名 + 执行人 + 时长；冲突块红框
- 冲突检测：同资源重叠标红；人手冲突显示为"人手不足"提示条（SC-011 / GA-007 / GA-008）
- 验证：与番茄炒蛋结构一致；卡点步骤块显示"卡点"

### T7 手动调整（约 20 分钟）
- 函数：`bindDrag()`, `onDropStep(stepId, newStart, newResource, newChef)`
- 左右拖动改时间，下拉改资源/执行人；实时重算冲突；保存到 `schedule.manual`
- 重新生成前弹确认框覆盖手动调整（GA-009）
- 验证：调整后刷新仍在；换泳道后冲突按新资源重算

### T8 备料合并与打印（约 15 分钟）
- 函数：`buildMiseEnPlace()`, `printPlan()`
- 按 `食材名 + 形态` 汇总（SC-017/018）
- `@media print` 打印时间线 + 执行人任务 + 备料 + 提前清单
- 验证：两道菜都有蒜末时合并；形态不同分开

### T9 自检与修复（约 15 分钟）
- 页面内「自检」按钮：运行上述验证断言，显示通过/失败
- 验证：全部通过

---

## 验收对照

| 需求组 | 覆盖方式 |
| --- | --- |
| UR-001/002 | 本地 HTML + localStorage + 备份导入导出 |
| RC-001～018 | 菜谱库 CRUD + 步骤字段 + 模板 |
| SC-001～028 | 选菜/生成/泳道/冲突/手动调整/打印 |
| TM-001～005 | 7 个内置模板 |
| AH-001～005 | 提前清单 |
| AS-001～006 | 执行人配置与自动分配 |
| GA-001～010 | 生成算法 |
| BK-001～006 | 导出/导入/提醒 |

---

## 不做（第二版）

首页聚合、三餐安排（日/周/月）、库存管理、切配区容量配置界面、用户自定义模板、自动备份。
