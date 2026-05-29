---
title: CLI 工具需求文档
created: 2026-05-29
updated: 2026-05-29
sources: []
tags:
  - 需求文档
  - 赛博生态缸
  - CLI
  - 命令行工具
  - 基因比对
type: 需求
module: 赛博生态缸
---

# CLI 工具需求文档

## 一句话摘要

定义 CyberTerrarium 命令行工具集（CLI）的指令体系、参数规格与模块依赖，为不启动 GUI 的批处理、分析与调试场景提供轻量级入口。

---

## 1. 背景与动机

CyberTerrarium 主程序依赖 pygame_gui 图形界面，但在以下场景中需要无 GUI 的命令行工具：

- **基因分析**：快速比对两种生物的基因相似度，无需启动完整仿真
- **批量测试**：在 CI/脚本中验证汇编器与指纹提取的正确性
- **实验准备**：在投放前校验 seed.json 中 assembly 字段的有效性

CLI 工具集独立于 GUI 主程序，以 `cli/` 目录为工程根，每个子命令以独立模块或脚本形式实现。

---

## 2. 目录结构

```
cli/
├── __init__.py     # 包标记
└── compare.py      # 比对基因相似度指令
```

所有 CLI 模块通过 `python -m cli.<模块名>` 调用，依赖 `src/cyberterrarium/` 中的模型层与工具层模块。

---

## 3. 指令：compare-genomes（比对基因相似度）

### 3.1 概述

接收两个 assembly 字符串，分别汇编为字节码、提取 Winnowing 指纹、计算 Jaccard 相似度，输出比对结果。

### 3.2 命令行签名

```
python -m cli.compare <assembly_a> <assembly_b> [--verbose | -v]
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `assembly_a` | 字符串 | 是 | 第一个基因组的 assembly 文本（换行符分隔的指令序列） |
| `assembly_b` | 字符串 | 是 | 第二个基因组的 assembly 文本 |
| `--verbose` / `-v` | 布尔标志 | 否 | 显示完整的指纹哈希集合 |

### 3.3 输出格式

**正常输出（无 `-v`）：**
```
基因组 A: 16 bytes (4 指令)
基因组 B: 20 bytes (5 指令)

Jaccard 相似度: 0.3333
指纹交集: 1
指纹并集: 3
```

**详细输出（带 `-v`）：**
在正常输出后追加两行指纹详情：
```
指纹 A: [45, 1287, 39142]
指纹 B: [45, 8912, 22401, 55678]
```

**错误输出（汇编失败时）：**
```
[ERROR] 基因组 A 汇编失败: Line 3: Unknown mnemonic 'BAD_OP'
```
错误信息写入 stderr，返回码为 1。

### 3.4 处理管线

```
assembly 字符串
    │
    ├─[1]─► tools/assembler.assemble()  ─► bytearray (4字节对齐字节码)
    │                                        失败则返回 error_a / error_b
    │
    ├─[2]─► model/fingerprint.compute_fingerprint()  ─► set[int] (Winnowing 指纹)
    │
    └─[3]─► model/fingerprint.jaccard_similarity()    ─► float (0.0 ~ 1.0)
```

**输入格式**：assembly 字符串与 `seed.json` 中 `species[].assembly` 字段格式完全一致，换行符 `\n` 分隔指令，支持标签（`label:`）和注释（`;`）。

**容错规则**：
- 任一基因组汇编失败 → 立即返回，`jaccard` 保持 0.0，对应 `error_*` 字段携带错误信息
- 汇编成功但指纹为空（指令数 < k-gram 长度 `_K=2`）→ 相似度为 0.0
- 任一指纹为 `None` 或空集 → 相似度为 0.0

### 3.5 返回值结构

`compare()` 函数返回 `dict`，键值如下：

| 键 | 类型 | 说明 |
|----|------|------|
| `jaccard` | `float` | Jaccard 相似度，范围 [0.0, 1.0] |
| `fp_a` | `set[int]` | 基因组 A 的 Winnowing 指纹哈希集合 |
| `fp_b` | `set[int]` | 基因组 B 的 Winnowing 指纹哈希集合 |
| `intersection` | `int` | 指纹交集大小 |
| `union` | `int` | 指纹并集大小 |
| `bytecode_a` | `bytearray` | 基因组 A 汇编后的字节码 |
| `bytecode_b` | `bytearray` | 基因组 B 汇编后的字节码 |
| `error_a` | `str \| None` | 基因组 A 汇编错误信息（成功时为 None） |
| `error_b` | `str \| None` | 基因组 B 汇编错误信息（成功时为 None） |

### 3.6 使用示例

```bash
# 比对 Grazer 与 Predator 的相似度
python -m cli.compare \
  "MOV R0, 1
MOVE_X R0
EAT
JMP -2" \
  "MOV R0, 1
MOVE_Y R0
ATTACK_L R2 250
EAT
MOVE_BMAP R2"

# 带指纹详情
python -m cli.compare "MOV R0, 1\nEAT" "WLO R1, 255\nEAT" -v
```

---

## 4. 依赖模块

### 4.1 `cli/compare.py`

| 项目 | 内容 |
|------|------|
| 职责 | CLI 入口，参数解析与结果输出 |
| 核心函数 | `compare(raw_a, raw_b) -> dict`、`main(argv) -> int` |
| 外部依赖 | `argparse`（标准库） |

### 4.2 `model/fingerprint.py`

| 项目 | 内容 |
|------|------|
| 职责 | Winnowing 指纹提取与 Jaccard 相似度计算 |
| 核心函数 | `compute_fingerprint(genome) -> set[int]`、`jaccard_similarity(fp_a, fp_b) -> float` |
| 算法参数 | k-gram 长度 `_K=2`，窗口大小 `_W=3`，基数 `_BASE=31`，64位掩码 |
| 被依赖方 | `cli/compare.py`、`model/vm.py`（`_scan_bio` 指令） |

### 4.3 `tools/assembler.py`

| 项目 | 内容 |
|------|------|
| 职责 | 将 assembly 文本编译为 4 字节对齐字节码 |
| 核心函数 | `assemble(source) -> bytearray` |
| 编译流程 | 两趟扫描：Pass 1 收集标签 + Pass 2 编码指令 |
| 被依赖方 | `cli/compare.py`、`model/seed_loader.py` |

---

## 5. 关联文档

- [[业务领域/赛博生态缸/需求/初始种群种子配置设计文档|初始种群种子配置设计文档]] — assembly 字段格式定义
- [[业务领域/赛博生态缸/需求/SCAN_BIO指令需求文档|生物感知与选择性攻击指令需求文档]] — Winnowing 指纹与 Jaccard 相似度的设计背景
- [[业务领域/赛博生态缸/需求/赛博生态缸指令集详细规格|赛博生态缸指令集详细规格]] — assembly 中可用指令的完整规格
