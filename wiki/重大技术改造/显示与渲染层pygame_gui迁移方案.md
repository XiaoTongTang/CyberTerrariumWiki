---
title: 显示与渲染层 pygame_gui 迁移方案
created: 2026-05-23
updated: 2026-05-23
sources: [src/cyberterrarium/view/]
tags: [渲染层, pygame_gui, 迁移, UI布局, 文本显示, 赛博生态缸]
type: 设计
module: 赛博生态缸
---

当前显示与渲染层基于原生 pygame 手工构建，存在固定像素布局与文本交互两大痛点。本方案评估 pygame_gui 作为迁移目标，制定分阶段迁移路线。

---

## 1. 痛点诊断

### 痛点1：全固定像素布局，窗体常超出屏幕

**现状**：`layout.py` 硬编码了 1920×1080 的绝对坐标体系：

```python
SCREEN_W, SCREEN_H = 1920, 1080
TOP_BAR     = (0, 0, 1920, 40)
LEFT_VIEWPORT = (0, 40, 1280, 1040)
RIGHT_PANEL   = (1280, 40, 640, 1040)
```

**后果**：
- 小于 1920 宽度的屏幕（笔记本、缩放显示）上右侧面板被裁切甚至不可见
- 无法响应窗口缩放，所有区域尺寸固定
- 新增面板内容只能压缩在 640px 宽度内

### 痛点2：pygame 不支持文本选择与复制，汇编显示行数受限

**现状**：`_render_text_box()` 逐行 `font.render()` + `surface.blit()`，配合 `set_clip()` 裁切：

```python
def _render_text_box(surface, x, y, w, box_h, title, lines, font, pc, ...):
    # 手动计算行高和最大可见行数
    # 逐行 blit，超出 box_h 的行被 clip 遮挡
    # 无滚动条、无鼠标拖选、无 Ctrl+C
```

**后果**：
- 汇编指令只能显示 `max_lines` 行，超出部分不可见且不可滚动
- 无法鼠标选中并复制单条指令，只能通过 "Copy ASM" 按钮整体复制
- Hex Dump 同样无法交互式查看
- 日志面板无滚动条，旧条目被丢弃

---

## 2. 方案选型：pygame_gui vs imgui vs Pyglet

| 维度 | python-imgui (Dear ImGui) | Pyglet | **pygame_gui** |
|---|---|---|---|
| **弹性布局** | 优秀（即时模式自动布局） | 差（像素定位，无布局管理器） | **良好**（锚点系统，窗口缩放自动响应） |
| **文本选择/复制** | 弱（只读文本不可选，需 InputTextMultiline readonly 模拟） | 优秀（Caret 类：鼠标拖选、Ctrl+C、富文本） | **良好**（UITextBox：可选文本、Ctrl+C、HTML 格式） |
| **滚动文本** | 良好（BeginChild 滚动区） | 良好（ScrollableTextLayout） | **良好**（UITextBox 自动滚动条） |
| **游戏渲染兼容** | 差（需 OpenGL 纹理桥接 numpy→GL texture） | 差（需完全重写渲染管线） | **完美**（直接叠在 pygame surface 上） |
| **Numpy 数组→视口** | 复杂（需创建 GL 纹理） | 可行（ImageData） | **零改动**（pygame.surfarray 继续使用） |
| **Python 3.14 兼容** | 安装失败（C 扩展编译不过） | 可用 | **可用** |
| **迁移成本** | 高 | 高 | **低** |

**选定方案：pygame_gui**，核心理由：
1. 构建在 pygame 之上，`FrameRenderer` + numpy 管线、`Camera`、游戏视口代码完全不需要改动
2. 锚点系统解决痛点1，UITextBox 解决痛点2
3. Python 3.14 + pygame-ce 2.5.7 环境验证通过

---

## 3. pygame_gui 核心能力映射

### 3.1 弹性布局：锚点系统

pygame_gui 每个元素都有 `set_anchors()` 方法，支持相对定位和拉伸：

```python
# 顶栏：宽度铺满、高度固定40px
top_bar = UIPanel(
    pygame.Rect(0, 0, -1, 40),
    manager=manager,
    anchors={'left': 'left', 'right': 'right', 'top': 'top', 'bottom_target': viewport}
)

# 左视口：宽度占2/3，高度填满剩余空间
viewport_panel = UIPanel(
    pygame.Rect(0, 0, -1, -1),
    manager=manager,
    anchors={'left': 'left', 'right_target': right_panel,
             'top_target': top_bar, 'bottom': 'bottom'}
)

# 右面板：宽度占1/3，高度填满
right_panel = UIPanel(
    pygame.Rect(0, 0, -1, -1),
    manager=manager,
    anchors={'left_target': viewport_panel, 'right': 'right',
             'top_target': top_bar, 'bottom': 'bottom'}
)
```

窗口缩放时，锚点系统自动重新计算位置与尺寸，无需手动处理 `on_resize`。

### 3.2 文本交互：UITextBox

```python
# 汇编视图：支持滚动、选择、复制
asm_box = UITextBox(
    html_text=formatted_asm_html,  # 支持HTML富文本（颜色高亮PC行）
    relative_rect=pygame.Rect(0, 0, -1, -1),
    manager=manager,
    anchors={'left': 'left', 'right': 'right', 'top': 'top', 'bottom': 'bottom'}
)
# 用户可鼠标拖选文本、Ctrl+C复制、滚轮滚动
```

与当前 `_render_text_box()` 的关键差异：

| 能力 | 当前 `_render_text_box()` | `UITextBox` |
|---|---|---|
| 滚动 | 无（超出裁切） | 自动滚动条 + 鼠标滚轮 |
| 文本选择 | 无 | 鼠标拖选 + Shift+方向键 |
| 复制 | 仅整体复制按钮 | Ctrl+C 选区复制 + 整体按钮 |
| 行数限制 | max_lines 硬截断 | 无限制（虚拟滚动） |
| 富文本 | 需逐段 blit 不同颜色 | HTML 标签（`<font color=...>`） |

### 3.3 游戏视口嵌入：UIImage

```python
# numpy→Surface→UIImage，保持零拷贝管线
pixel_array = view_api.get_material_frame()       # (200, 150, 3) uint8
small_surface = pygame.surfarray.make_surface(pixel_array)
big_surface = pygame.transform.scale(small_surface, (target_w, target_h))
viewport_image = UIImage(
    relative_rect=pygame.Rect(0, 0, -1, -1),
    image_surface=big_surface,
    manager=manager
)
```

每帧更新 UIImage 的 surface 即可，`FrameRenderer` 和 `Camera` 无需任何改动。

---

## 4. 迁移路线图

### Phase 1：引入 pygame_gui 基础设施（影响2个文件）

**目标**：在现有 pygame 窗口上叠加 pygame_gui，不改动任何业务逻辑。

1. **app.py 修改**：
   - 初始化 `UIManager(window_size, theme_path=None)`
   - 主循环中插入 `manager.process_events(event)` 和 `manager.draw_ui(screen)`
   - 保留现有 `FrameRenderer`/`Camera`/游戏事件处理不变
   - `on_resize` 事件中调用 `manager.set_window_resolution(new_size)`

2. **layout.py 修改**：
   - 移除硬编码像素常量，改为百分比/锚点定义
   - 新增 pygame_gui 主题色映射

**验证标准**：窗口可自由缩放，游戏视口正常渲染，UI 不遮挡。

### Phase 2：右侧面板迁移（影响1个文件：widgets.py）

**目标**：将右侧面板（Stats/Inspector/Log）替换为 pygame_gui 组件。

1. **Tab 容器**：手写 Tab 栏 → `UITabbedWindow`
2. **Inspector Tab**：
   - 元数据区：`UILabel` 两列网格
   - 汇编视图：`_render_text_box()` → `UITextBox`（HTML 格式化，PC 行用 `<font color="#569CD6">` 高亮）
   - Hex Dump：同上 → `UITextBox`
   - 复制按钮：`UIButton`（保留整体复制，新增选区 Ctrl+C）
   - 局部环境视图：`UIImage`（9×9 网格渲染到 Surface 后传入）
3. **Stats Tab**：
   - 折线图：保留 `pygame.draw.lines` 在 `UIImage` Surface 上绘制，再嵌入面板
   - 图例区：`UILabel` + 彩色 `UIImage` 色块
4. **Log Tab**：
   - 过滤栏：`UIButton` 组
   - 日志流：`UITextBox`（HTML 着色，自动追加 `append_html_text()`）

**验证标准**：汇编指令可滚动查看全部行、可鼠标选择复制、日志面板可滚动。

### Phase 3：顶栏迁移（影响1个文件：widgets.py）

**目标**：将顶部工具栏替换为 pygame_gui 组件。

1. 状态指示灯：`UILabel`（带颜色前缀）
2. 控制按钮组：`UIButton`
3. 速度滑块：`UIHorizontalSlider`
4. 视图模式切换：`UIButton` 组（单选逻辑）
5. 系统信息：`UILabel`（右对齐锚点）

**验证标准**：所有按钮/滑块响应正确，顶栏随窗口宽度自适应。

### Phase 4：清理与优化（影响2-3个文件）

1. 移除 `layout.py` 中所有废弃的像素常量
2. 移除 `widgets.py` 中所有手动 pygame 绘制代码（`_render_text_box`、手动 Tab 渲染等）
3. 移除 `pyperclip` / `pygame.scrap` 直接依赖（pygame_gui 内置剪贴板）
4. 配置 pygame_gui 主题 JSON，统一色板与字体
5. 更新 [[业务领域/赛博生态缸/需求/UI 布局与交互设计文档|UI 布局与交互设计文档]] 中的像素坐标描述为锚点描述

**验证标准**：无残留的手动像素布局代码，主题一致。

---

## 5. 迁移风险与应对

| 风险 | 影响 | 应对策略 |
|---|---|---|
| UITextBox 性能：大量 HTML 文本渲染可能比直接 blit 慢 | Inspector 汇编视图帧率下降 | 增量更新：仅 PC 行变化时用 `clear()` + `append_html_text()` 局部刷新；如果仍慢，用 `UIScrollingContainer` + 手动 blit 混合方案 |
| Stats 折线图无现成组件 | 需要自绘制 | 保留 `pygame.draw.lines` 绘制到独立 Surface → `UIImage` 嵌入，此为 pygame_gui 推荐的自绘模式 |
| 相机输入事件被 pygame_gui 拦截 | 鼠标滚轮/拖拽无法传递到视口 | pygame_gui 提供 `ui_element.hovered` 判断，仅当鼠标不在 UI 元素上时才传递事件给 Camera |
| 主题 JSON 学习成本 | 开发初期样式不一致 | 先用默认主题快速迁移，Phase 4 再统一调色 |

---

## 6. 不改动的部分

以下模块**完全不受迁移影响**，保持原样：

- `FrameRenderer`：numpy→RGB 数组管线，与 pygame_gui 无耦合
- `Camera`：缩放/平移/坐标变换逻辑
- `ViewAPI` / `ControlAPI`：业务接口层
- `SimulationController`：模拟核心
- 所有 `src/cyberterrarium/model/` 和 `src/cyberterrarium/controller/` 代码

迁移仅涉及 `src/cyberterrarium/view/` 目录下的 UI 层代码。

---

## 交叉引用

- [[业务领域/赛博生态缸/需求/UI 布局与交互设计文档|UI 布局与交互设计文档]] - 当前像素级布局规范（迁移后需更新为锚点描述）
- [[业务领域/赛博生态缸/需求/渲染管线文档：物质模式与能量热力图|渲染管线文档：物质模式与能量热力图]] - numpy 零拷贝渲染管线（不受迁移影响）
- [[业务领域/赛博生态缸/需求/可观测、调试接口与模块架构文档|可观测、调试接口与模块架构文档]] - ViewAPI/ControlAPI 接口定义（不受迁移影响）
- [[业务领域/赛博生态缸/设计/系统架构与模块划分|系统架构与模块划分]] - 三层架构中视图层的定位
- [[业务领域/赛博生态缸/需求/赛博生态缸虚拟机核心需求文档|赛博生态缸虚拟机核心需求文档]] - 指令集与化学物质定义
