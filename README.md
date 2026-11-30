# TouchDesigner 汉化插件

> 非官方社区插件：为 TouchDesigner 的 **OP Create Dialog（节点创建面板）** 提供中英双语界面、中文搜索和双语说明。

- **当前版本：** v1.0
- **测试环境：** TouchDesigner 2025.33230（macOS）
- **插件形式：** 单个自包含 `.tox`，无外部依赖
- **覆盖：** 653 个节点名 + 637 条双语说明
- **作者：** L-Pulse（[GitHub](https://github.com/L-Pulse)）
- **版权所有：** © 2026 L-Pulse
- **项目地址：** https://github.com/L-Pulse/TouchDesigner-Hanhua
- **下载：** [最新 Release](https://github.com/L-Pulse/TouchDesigner-Hanhua/releases/latest)

![OP Create Dialog](docs/images/op-create-dialog.png)

---

## 功能特性

- **节点名双语**：COMP / TOP / CHOP / SOP / POP / MAT / DAT 共 653 个节点，显示为 `English 中文`，例如 `Camera 摄像机`、`Bullet Solver 解算器`。
- **分类标题双语**：`3D Objects 三维物体`、`Panels 面板`、`Other 其他`、`Dynamics 动力学`。
- **底部说明双语**：鼠标悬停节点时，底部显示英文原文在上、中文说明在下。
- **中文搜索**：输入 `摄像机` 可以搜索 Camera；英文搜索仍然有效。
- **运行时注入**：不修改 TouchDesigner 安装文件，不替换内部数据表，只改显示层。
- **可开关**：组件上的「启用」参数关闭后恢复英文界面；重新打开再次注入。
- **自包含**：词库和执行代码全部内嵌在 `.tox` 中，不需要额外的 JSON 文件。

![双语节点名](docs/images/bilingual-labels.png)

---

## 安装

1. 从 [Releases](https://github.com/L-Pulse/TouchDesigner-Hanhua/releases/latest) 下载 `TouchDesigner-Hanhua-v1.0.tox`（仓库根目录中的 `TouchDesigner汉化插件.tox` 内容相同）。
2. 直接把它拖进 TouchDesigner 项目。
3. 项目中会出现名为 `TDCN_Localization` 的组件（文件名是 `TouchDesigner汉化插件.tox`），默认已启用。
4. 打开 OP Create Dialog（在网络编辑器中按 `Tab`）即可看到双语界面。

### 每次启动自动生效

TouchDesigner 每次启动都会重建内部的 `/ui`，所以插件必须在启动时已经存在于项目中。

推荐做法：

- 把 `.tox` 拖入你常用的**启动项目 / 模板项目**并保存；或
- 每次打开新项目时把 `.tox` 拖进去一次。

插件不会修改 TD 安装目录，也不会修改你的项目文件（除非你主动保存组件本身）。

---

## 使用

### 双语节点名

打开 OP Create Dialog 后，节点列表显示为：

```text
Camera 摄像机
Camera Blend 摄像机混合
Audio Band EQ 音频频段 EQ
```

### 悬停说明

把鼠标放到具体节点上（不要停在分类标题或空白处），底部会自动显示：

```text
The Camera Component is a 3D object that acts like real-world cameras.
摄像机组件是一个三维对象，作用类似现实中的摄像机。
```

### 中文搜索

在搜索框中输入中文即可查找，例如：

- `摄像机` → Camera / Camera Blend
- `音频` → Audio 相关节点

英文搜索（如 `camera`、`blur`）仍然正常工作。

### 组件参数

| 参数 | 说明 |
|---|---|
| **启用** | 默认 On。关闭后恢复英文界面（节点名、搜索占位符、底部说明）；重新打开会再次注入。 |
| **状态** | 显示当前状态和覆盖数量，例如 `已启用 \| 653 节点 / 645 说明`。TD 版本不兼容时会给出提示。 |

---

## 覆盖范围

| 家族 | 节点数 | 有英文原文 | 中文说明显示 | 无英文（留空） |
|---|---:|---:|---:|---:|
| COMP | 42 | 40 | 40 | 2 |
| TOP | 147 | 143 | 143 | 4 |
| CHOP | 166 | 163 | 163 | 3 |
| SOP | 112 | 110 | 110 | 2 |
| POP | 102 | 100 | 100 | 2 |
| MAT | 13 | 13 | 13 | 0 |
| DAT | 71 | 69 | 68 | 2 |
| **合计** | **653** | **638** | **637** | **15** |

说明：

- **637/638** 个在 TD 中有英文摘要的节点，都能显示中文。
- `DAT Web Server` 是唯一例外：TD 自带的英文摘要是错误的（写成了 Text DAT 的说明），插件直接留空，避免误导。
- **15 个节点**在 TD 本身没有英文摘要，插件按要求**不强行翻译**，底部留空：
  - COMP：NVIDIA Flow Emitter、Widget
  - TOP：Nuitrack、NVIDIA Flex、NVIDIA Flow、NVIDIA RTX Video
  - CHOP：FreeD In、Nuitrack、Stype In
  - SOP：Out、POP to
  - POP：Alembic In、Time Filter
  - DAT：DMX Map、ParGroup Execute

这些节点的名称仍然是中文的，只是底部没有说明。

---

## 不翻译的部分

- **标题栏**：保持 `OP Create Dialog` / `Change OP Type`。TD 的标题栏控件对中文支持不好，写入中文会乱码。
- **8 个家族标签页**：保持 `COMP / TOP / CHOP / SOP / POP / MAT / DAT / Custom`。这些缩写同时是 TD 内部的功能键，改成中文会导致节点创建/筛选失效。

---

## 工作原理

TouchDesigner 每次启动都会重新生成 `/ui` 组件树。插件通过运行时补丁实现汉化：

1. **节点名**：补丁内部 `menu_op/nodetable/script1_callbacks` 的显示逻辑，在 `label` 显示列后追加中文；内部 `name` / `opType` 键完全不变，因此创建节点、切换节点类型不受影响。
2. **中文搜索**：同一脚本的搜索条件中加入中文匹配；英文搜索保持原样。
3. **底部说明**：每帧检查 OP Create Dialog 的悬停单元格（`celloverid`），按单元格 ID 映射到正确的节点，把说明写入 `helptext/text1`；只显示 TD 中真实存在的英文摘要。
4. **可逆**：关闭「启用」时会把脚本恢复为原始英文逻辑，并清空底部说明。

> 插件只修改运行时的 `/ui`，不写入 TouchDesigner 安装目录，也不替换 `summaries` 数据表。

---

## 兼容性

| TouchDesigner | 平台 | 状态 |
|---|---|---|
| **2025.33230** | macOS | ✅ 已验证 |
| 其他 2025 版本 | macOS / Windows | ⚠️ 未验证 |
| 2023 / 2024 | — | ❌ 未测试，预计不兼容 |

- 插件依赖 TD 内部 `/ui/dialogs/menu_op` 的组件、面板值（`celloverid`）和脚本结构，这些可能随版本变化。
- 代码带有 try/except 和模式检查：遇到不支持的版本时**不会让对话框崩溃**，但可能只显示英文，并在「状态」中提示。
- 目前只在 **2025.33230 / macOS** 上完整验证；Windows 理论上可用，但未实测。
- TD 更新后如果失效，请等待插件更新；不要强行使用旧版本补丁。

---

## 已知限制

1. **长英文名的中文会被列宽截断**  
   例如 `Syphon Spout In/Out`、`Audio Web Render`、`Camera Blend`、`Shared Mem In/Out`、`Environment Light`。  
   这是 OP Create Dialog 单元格宽度造成的视觉截断，不是翻译缺失；数据层是完整的。

2. **说明是悬停触发**  
   只切换标签页、鼠标不进入列表时，底部不会自动变成该页第一条。

3. **部分节点没有底部说明**  
   TD 本身没有英文摘要的 15 个节点会留空；错误摘要的 `DAT Web Server` 也会留空。

4. **不要与其他修改 `/ui` 的汉化插件同时使用**  
   例如其他会替换 `menu_op` 脚本或 `summaries` 数据表的插件，可能互相覆盖。

5. **中文译文的准确性**  
   中文说明由本项目翻译整理，专业术语建议结合 TD 官方文档使用；欢迎提交修正。

---

## 常见问题

### Q：拖进去后完全没有变化？

1. 确认组件「启用」是 On；
2. 打开 OP Create Dialog；
3. 把鼠标放到具体的节点上（不要放在分类标题或空白区域）；
4. 看组件「状态」是否显示「已启用」。如果显示「当前 TD 版本不支持」，说明你的 TD 内部结构与该版本不同。

### Q：底部说明有时是英文，有时没有中文？

- 只有 TD 本身有英文摘要的节点才会显示中文。
- 没有英文摘要的节点会留空（见上面的清单）。

### Q：为什么标题和标签页不翻译？

- 标题栏写中文会乱码。
- 家族标签页的缩写是 TD 的功能键，改动会破坏节点选择/创建。

### Q：重启 TD 后汉化消失了？

TD 每次启动都会重建 `/ui`。请把插件放在启动项目/模板项目中，或每次启动后拖入一次。

### Q：会不会影响节点创建 / Change OP Type？

不会。插件只修改显示列 `label`，创建脚本使用的是内部 `name` / `opType` 列，未被改动。

### Q：怎么恢复英文？

把组件的「启用」关闭，会立即恢复英文界面；重新打开会再次注入。彻底卸载则删除项目中的组件。

---

## 卸载

1. 关闭组件「启用」参数即可恢复英文；或
2. 从项目中删除 `TDCN_Localization` 组件；或
3. 重启 TouchDesigner（不保存当前项目）。

插件不会在 TD 安装目录留下任何文件。

---

## 开发与数据

- 插件是自包含 `.tox`：内嵌 653 个节点名、645 条中文说明、英文节点注册表。
- 数据按「家族 + TD 内部类型名」索引，不依赖显示名称或行号顺序，TD 新增节点不会导致错位。
- 只使用 TD 运行时 Python，不包含 Derivative 的内部代码；补丁在运行时应用到 `/ui`，不随插件分发 TD 源码。
- 欢迎通过 Issue 提交翻译修正、版本兼容报告或功能建议。

---

## 免责声明

- 本项目是**非官方**社区工具，与 Derivative Inc. 无隶属关系。
- TouchDesigner 是 Derivative Inc. 的商标。
- 插件不修改 TouchDesigner 安装文件，但会修改运行时的内部 UI 脚本；使用前请自行评估风险。
- 中文翻译仅供参考，不保证与官方文档完全一致。

## 作者

**L-Pulse**  
GitHub: https://github.com/L-Pulse

版权所有 © 2026 L-Pulse。未经书面许可，不得转载、改名换皮或转售。

## 许可证

本项目采用**自定义免费授权**（保留所有权利），版权归 **L-Pulse** 所有。

- 免费用于个人、学习、商业项目；
- 禁止未经授权的转载、改名换皮、转售或发布修改版；
- 必须保留作者署名和版权声明。

完整条款见 [LICENSE](LICENSE)。

## 更新日志

### v1.0（2026-11-30）

- 首个版本
- 支持 TD 2025.33230
- 653 个节点名双语、637 条双语说明、中文搜索
- 支持启用/停用、恢复英文
- 自包含 `.tox`，无需外部文件
