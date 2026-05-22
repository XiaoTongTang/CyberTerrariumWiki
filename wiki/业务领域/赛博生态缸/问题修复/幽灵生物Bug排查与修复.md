---
title: 幽灵生物Bug排查与修复
created: 2026-05-22
updated: 2026-05-22
sources: []
tags: [Bug修复, 繁殖, 人口统计, entity_grid, population_pool]
type: 代码
module: 赛博生态缸
---

# 幽灵生物Bug排查与修复

繁殖阶段多亲本抢占同一空位，后出生的子代覆盖前一个子代在entity_grid中的位置，被覆盖者成为"幽灵生物"——pool中alive=True但grid中不可见，且会级联破坏同位置的其他活体生物。

## 症状

用户观察到三个异常现象：

1. **屏幕上可见的活体生物越来越少** — 实体网格中的生物持续减少
2. **人口统计数字仍然非常高** — `population.alive_count` 与 entity_grid 中的实际生物数不一致
3. **已经死亡的生物的代码似乎仍然在继续运行** — 被攻击致死的生物在同Tick内仍能执行指令

## 根因分析

### 核心Bug：Phase Repro繁殖碰撞 → 幽灵生物

**涉及代码**：`controller.py:131-166`（`execute_phase_repro`）、`controller.py:168-185`（`execute_phase_3`）

**Bug机制分三步**：

**步骤1：多个亲本预约同一个空位**

Phase Repro 中，每个亲本独立扫描自身3×3邻域的空位。如果两个亲本距离≤2格，它们的邻域重叠，可能同时选中同一个空位加入 `spawn_queue`：

```
亲本A在(5,5)，扫描到(5,6)为空 → 加入队列
亲本B在(5,7)，也扫描到(5,6)为空 → 也加入队列
```

此时 `spawn_queue` 中有两个请求都指向 (5,6)。

**步骤2：Phase 3 无冲突检测，后出生者覆盖前出生者**

Phase 3 依次处理 spawn_queue，不做任何位置冲突检测：

```python
for req in self._spawn_queue:
    org_id = self.population.spawn(...)     # 两个子代都成功创建
    if org_id >= 0:
        org = self.population.pool[org_id]
        self.world.set_entity(req["x"], req["y"], org)  # ← 盲目覆盖
```

第一个子代A被放入 `entity_grid[5][6]`，第二个子代B也放入 `entity_grid[5][6]`，**直接覆盖了A**。

**步骤3：子代A成为"幽灵生物"**

子代A现在：
- `alive=True`（在 population.pool 中，被 alive_count 计数）
- `DP_X=5, DP_Y=6`（正确的出生坐标）
- 但 `entity_grid[5][6]` 指向子代B（A被覆盖）
- 屏幕渲染只看 entity_grid → A不可见
- Phase 2 仍会遍历到A并执行其指令 → "死亡的代码仍在运行"

### 级联危害

幽灵生物在后续Tick的Phase 2中仍然被遍历和执行指令，导致级联破坏：

1. **幽灵执行MOVE时**：`world.set_entity(DP_X, DP_Y, None)` 清除的是entity_grid中位于同位置的合法生物 → 合法生物也变成幽灵
2. **幽灵死亡时**：`_kill_and_corpse` 用 DP_X/DP_Y 清除entity_grid → 可能清除位于该位置的另一个活体生物
3. **幽灵执行EAT时**：可以正常进食（EAT只读material网格不看entity_grid）

一个幽灵可以创造更多幽灵，导致人口统计持续虚高，屏幕上可见生物持续减少——这精确匹配了用户报告的全部三个症状。

### 次要问题：Phase 2无alive守卫

**涉及代码**：`controller.py:105-128`（`execute_phase_2`）

Phase 2 在开始时通过 `get_alive_list()` 快照存活列表，然后遍历执行。如果生物A攻击生物B致死，B仍然存在于快照中，会在后续迭代中被处理（扣税→判死→跳过执行）。但在扣税之前的指令执行阶段，被攻击致死的生物仍可能被执行。

### 排除的假因

- **DATA_REG_COUNT误写DP_X/DP_Y**：DATA_REG_COUNT=4，`_data_reg()` 将索引≥4的寄存器映射回R0，VM指令无法直接修改DP_X/DP_Y ✓
- **set_entity/get_entity坐标错误**：模运算环形包裹实现正确 ✓
- **population.recycle未生效**：逻辑正确，pool[id]=None + free_ids.append ✓

## 修复方案

### 修复1（核心）：Phase 3添加位置冲突检测

在 `execute_phase_3` 中，spawn 前检查位置是否已被占用：

```python
def execute_phase_3(self) -> None:
    for req in self._spawn_queue:
        # 位置已被先处理的子代占用则跳过，防止覆盖产生幽灵生物
        if self.world.get_entity(req["x"], req["y"]) is not None:
            continue
        org_id = self.population.spawn(...)
        ...
```

O(1)开销，仅一行 `get_entity` 检查。如果位置已被占用，跳过该请求，子代不会出生也不会占用池槽位。

### 修复2（防御）：Phase 2添加alive守卫

```python
for org in alive_list:
    if not org.alive:
        continue  # 已在本Tick中被杀死的生物跳过
    ...
```

防止同Tick中被攻击致死的生物继续执行指令。防御性措施，影响有限（最多避免1个Tick的"僵尸执行"），但消除了级联风险。

## 验证

- 新增 `TestSpawnCollision` 测试类：验证碰撞场景下只有一个子代出生、无幽灵生物残留
- 新增 `TestPhase2AliveGuard` 测试类：验证被杀死的生物被跳过
- 全量229个测试通过

## 交叉引用

- [[业务领域/赛博生态缸/需求/赛博生态缸虚拟机运行循环设计文档|运行循环设计文档]] — 四阶段Tick架构定义
- [[业务领域/赛博生态缸/需求/实体网格需求文档|实体网格需求文档]] — entity_grid设计
- [[业务领域/赛博生态缸/设计/系统架构与模块划分|系统架构与模块划分]] — Population对象池设计
