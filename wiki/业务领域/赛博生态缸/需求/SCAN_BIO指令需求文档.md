---
title: 生物感知与选择性攻击指令需求文档
created: 2026-05-21
updated: 2026-05-22
sources: [raw/需求文档/SCAN_BIO指令需求文档.md]
tags: [赛博生态缸, 指令集, 位图映射, Winnowing, 攻击, 需求]
type: 设计
module: 赛博生态缸
---

## 一句话摘要

SCAN_BIO_G / SCAN_BIO_L 指令用于感知周边生物的基因血缘相似度，ATTACK_L / ATTACK_G 指令在此基础上实现选择性攻击——仅对满足相似度条件的生物造成伤害。四条指令共享 Winnowing 指纹与 Jaccard 比对机制，为演化出合作、避让、寄生、掠食等社群行为提供底层感知与行动能力。

---

## 1. 指令定义

| 指令助记符 | 操作码 | 功能描述 |
|:---|:---|:---|
| **`SCAN_BIO_G Rx, Imm`** | `0x2A` | 扫描 5×5 范围内，除自身外，相似度**大于 (>)** 阈值的生物，结果写入 Rx 位图 |
| **`SCAN_BIO_L Rx, Imm`** | `0x2B` | 扫描 5×5 范围内，除自身外，相似度**小于 (<)** 阈值的生物，结果写入 Rx 位图 |
| **`ATTACK_L Rx, Imm`** | `0x2C` | 攻击 5×5 范围内相似度**小于 (<)** 阈值的生物（异种攻击），等效于 SCAN_BIO_L + ATTACK_BMAP |
| **`ATTACK_G Rx, Imm`** | `0x2D` | 攻击 5×5 范围内相似度**大于 (>)** 阈值的生物（同种攻击），等效于 SCAN_BIO_G + ATTACK_BMAP |

**指令编码**：4字节定长 `[Opcode][P1][P2][P3]`，即 `[0x2A~0x2D][Rx][Imm][0x00]`，P3 保留为 0。

**操作数说明：**

* **Rx**：目标寄存器，用于存储扫描/攻击结果位图。arith_target=True，INV/DP_X/DP_Y 作为目标时归一化为 R0。
* **Imm**：相似度阈值，范围 `0 - 255`。
  * 归一化规则：参与计算前，自动将 `Imm` 除以 `255.0`，映射到 `0.0 - 1.0` 的浮点数范围（与 Jaccard 相似度取值范围一致）。
  * 边界行为：Imm=0 时 threshold=0.0，SCAN_BIO_G / ATTACK_G 匹配任何指纹有交集的生物（Jaccard > 0），SCAN_BIO_L / ATTACK_L 永远不匹配（Jaccard ≥ 0）；Imm=255 时 threshold=1.0，SCAN_BIO_G / ATTACK_G 永远不匹配（Jaccard ≤ 1.0），SCAN_BIO_L / ATTACK_L 匹配所有指纹非完全相同的生物（Jaccard < 1.0）。

**执行成本**：
- SCAN_BIO_G / SCAN_BIO_L：`C_SCAN_BIO`
- ATTACK_L / ATTACK_G：`C_SCAN_BIO + C_ATTACK_BASE + popcount × C_ATTACK_PER_BIT`（扫描成本 + 攻击成本，复用现有参数）

参数均在 [[业务领域/赛博生态缸/需求/参数设定基准表|参数设定基准表]] 中定义。

**PC 推进**：+4

---

## 2. 输出协议：5×5 空间位图映射

写入 Rx 的值遵循位图映射协议（BMP V2.1），与现有 SCAN_NUT / SCAN_TOX / SCAN_EMP 完全一致。1 代表该格有符合条件的生物，0 代表没有。

位图映射通过 `BMAP_OFFSETS` 查表实现，遍历 25 个 bit 位置获取 `(dx, dy)` 偏移量，无需手算位索引。

---

## 3. 核心算法：基于 OpCode 的 Winnowing 指纹

为了在容忍基因突变（插入/删除）的同时捕捉控制流同源性，采用 Winnowing 算法，**仅提取指令的 OpCode（十六进制操作码），完全忽略操作数**。

### 3.1 算法参数配置

* **k-gram 长度 (k)**：`2`（捕捉相邻指令的局部结构，如循环跳转 `CMP→JNZ`）
* **滑动窗口 (w)**：`3`（控制指纹稀疏度，最小可检测同源片段长度为 k+w-1 = 4 条指令）
* **最小可检测同源长度**：`4` 条指令

### 3.2 多项式滚动哈希

使用多项式滚动哈希将 k-gram 转换为整数哈希值。

* **基数**：`31`（经典质数基数，保证哈希分布均匀）
* **取模掩码**：`0xFFFFFFFFFFFFFFFF`（64位无符号整数上限，利用位运算替代取模）

k=2 时的哈希计算公式：

$$Hash(c_1, c_2) = (c_1 \times 31 + c_2) \ \& \ 0xFFFFFFFFFFFFFFFF$$

由于 k=2 极短，无需滚动递推，直接计算即可。

### 3.3 Winnowing 选代表

在哈希序列上滑动大小为 w=3 的窗口，每个窗口选取**最小哈希值**加入指纹集合。平局时取窗口中**最右侧**的等值哈希，确保指纹提取的确定性。

```python
fingerprint = set()
min_pos = 0
for i in range(0, len(hash_list) - w + 1):
    window = hash_list[i : i+w]
    min_val = min(window)
    # 平局取最右侧
    for j in range(w - 1, -1, -1):
        if window[j] == min_val:
            min_pos = i + j
            break
    fingerprint.add(hash_list[min_pos])
```

### 3.4 空指纹集处理

基因组极短（< 4 条指令）时，Winnowing 算法可能产生空指纹集。空指纹集之间的 Jaccard 相似度定义为 **0**（异种判定）。

---

## 4. 缓存策略：出生时预计算

由于基因组在生物一生中只读不变，为避免每 Tick 消耗大量 CPU，采用一级指纹缓存。

* **计算时机**：生物出生（繁衍结算阶段，子代基因组突变完毕并校验合法后）。
* **存储位置**：`Organism` 类的 `fingerprint` 属性，类型 `set[int]`，默认值 `None`（延迟计算或空集）。
* **生命周期**：伴随生物一生，直到生物死亡被垃圾回收。
* **快照支持**：`take_snapshot` 时转为 `list` 序列化，`restore_snapshot` 时转回 `set`。

---

## 5. SCAN_BIO 指令执行逻辑

当 CPU 执行 SCAN_BIO_G 或 SCAN_BIO_L 时，按以下流程运行：

1. **解析阈值**：读取 Imm，计算浮点阈值 `threshold = Imm / 255.0`。
2. **前置检查**：若能量 < `C_SCAN_BIO`，直接返回。
3. **扣除扫描成本**：`energy -= C_SCAN_BIO`。
4. **空间遍历**：遍历 `BMAP_OFFSETS` 中的 25 个 `(dx, dy)` 偏移量。
5. **过滤自身**：若偏移量为 `(0, 0)`（自身位置 Bit12），跳过。
6. **目标检测**：计算世界坐标 `tx = (DP_X + dx) % W, ty = (DP_Y + dy) % H`；若当前格子无活体生物，跳过。
7. **相似度计算**：
   * 获取自身指纹 F_self 和目标指纹 F_target。
   * 若 F_self 或 F_target 为 None 或空集，相似度 sim = 0。
   * 否则计算 Jaccard 相似度：`sim = len(F_self & F_target) / len(F_self | F_target)`。
8. **条件比对与置位**：
   * 若指令为 SCAN_BIO_G 且 `sim > threshold`，或指令为 SCAN_BIO_L 且 `sim < threshold`：
   * 置位：`result |= (1 << bit_idx)`。
9. **写回结果**：遍历结束后，将最终的 bitmap 写入 `Rx`（通过 `_data_reg()` 归一化目标寄存器）。

---

## 6. 选择性攻击指令执行逻辑

ATTACK_L / ATTACK_G 是 SCAN_BIO + ATTACK_BMAP 的**合成指令**，在一条指令内完成"扫描→攻击→写回位图"。

### 6.1 语义等价

```
ATTACK_L Rx, Imm  ≡  SCAN_BIO_L Rx, Imm  →  ATTACK_BMAP Rx
ATTACK_G Rx, Imm  ≡  SCAN_BIO_G Rx, Imm  →  ATTACK_BMAP Rx
```

先调用 `_scan_bio()` 将相似度位图写入 Rx，再调用 `_op_attack_bmap()` 对位图中置位的格子执行攻击。

### 6.2 执行流程

1. **扫描阶段**：执行 `_scan_bio(org, p1, p2, world, population, greater)`。
   - 若能量不足以支付 `C_SCAN_BIO`，扫描阶段直接返回，攻击阶段不执行。
   - 扫描完成后，位图已写入 Rx，`C_SCAN_BIO` 已扣除。
2. **攻击阶段**：执行 `_op_attack_bmap(org, p1, 0, 0, world, population)`。
   - 读取 Rx 中的位图，计算 popcount。
   - 若能量不足以支付 `C_ATTACK_BASE + popcount × C_ATTACK_PER_BIT`，攻击阶段返回（扫描成本已消耗，位图已写入）。
   - 扣除攻击成本后，对位图中为 1 的每个格子执行：
     - 目标扣除 `C_DAMAGE_PER_HIT` 能量
     - 攻击者恢复 `C_LEECH_PER_HIT` 能量（吸血）

### 6.3 能量成本链

| 阶段 | 成本 | 说明 |
|------|------|------|
| 扫描 | `C_SCAN_BIO` | 固定，前置检查 |
| 攻击 | `C_ATTACK_BASE + popcount × C_ATTACK_PER_BIT` | 按实际命中格数计费 |
| 吸血 | `+ C_LEECH_PER_HIT × 命中数` | 攻击者能量恢复 |

若扫描阶段能量不足，整条指令不执行。若扫描后能量不足以支付攻击，仅扫描成本被消耗，位图已写入但不执行伤害。

### 6.4 自身排除

`_scan_bio` 天然跳过 (0,0) 自身位置，位图中不含自身，`_op_attack_bmap` 自然不会攻击自己。

### 6.5 设计动机

手动实现选择性攻击需要 2 条指令 + 1 个寄存器：`SCAN_BIO_L Rx, Imm` → `ATTACK_BMAP Rx`。ATTACK_L/G 将其压缩为一条指令，降低异种攻击/同种攻击的指令开销，使简单生物也能演化出"敌我识别"行为。

---

## 7. 指令集集成清单

| 模块 | 修改内容 |
|------|---------|
| `isa.py` - OPCODE_TABLE | 新增四条 OpcodeDef（0x2A/0x2B/0x2C/0x2D），arith_target=True |
| `isa.py` - LEGAL_OPCODES | 自动派生更新，0x2A~0x2D 进入合法操作码列表 |
| `config.py` | 新增 `C_SCAN_BIO` 能量消耗参数（攻击成本复用 `C_ATTACK_*`） |
| `organism.py` | Organism dataclass 新增 `fingerprint: set[int] \| None = None` 字段 |
| `fingerprint.py` | 新增 Winnowing 指纹计算模块 `compute_fingerprint()` |
| `vm.py` | 新增 `_scan_bio()` / `_op_scan_bio_g` / `_op_scan_bio_l` / `_op_attack_l` / `_op_attack_g` |
| `controller.py` | 繁衍结算阶段新增指纹预计算调用；`take_snapshot` / `restore_snapshot` 处理 fingerprint 序列化 |
| `tools/assembler.py` | 新增助记符到汇编映射（从 OPCODE_TABLE 自动派生） |
| `tools/disassembler.py` | 新增反汇编支持（从 OPCODE_TABLE 自动派生） |

---

## 交叉引用

- [[业务领域/赛博生态缸/需求/赛博生态缸指令集详细规格|赛博生态缸指令集详细规格]] - 完整指令集规格
- [[业务领域/赛博生态缸/需求/赛博生态缸虚拟机核心需求文档|赛博生态缸虚拟机核心需求文档]] - 虚拟机整体架构与设计动机
- [[业务领域/赛博生态缸/需求/突变归一化设计文档|突变归一化设计文档]] - 合法操作码列表对突变归一化的影响
- [[业务领域/赛博生态缸/需求/参数设定基准表|参数设定基准表]] - C_SCAN_BIO / C_ATTACK_* 参数
- [[业务领域/赛博生态缸/需求/种植反应设计文档|种植反应设计文档]] - 酶在营养邻居触发下的扩散机制
