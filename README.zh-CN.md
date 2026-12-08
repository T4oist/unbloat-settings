<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/unbloat-settings-dark.svg">
    <img src="assets/unbloat-settings-light.svg" alt="unbloat-settings" width="340">
  </picture>
</p>

<h3 align="center">让软件设置界面重新变得克制、直观、开箱即用。</h3>
<p align="center">跨技术栈评审、裁剪并重构臃肿的 AI 软件与网站设置页。</p>

<p align="center">
  <a href="#工作原理">工作原理</a> · <a href="#改造前后对比">前后对比</a> ·
  <a href="#安装方式"><b>安装</b></a> · <a href="#兼容工具与用法">用法</a> ·
  <a href="#核心文档索引">文档索引</a>
</p>

<p align="center">
  <a href="https://github.com/T4oist/unbloat-settings"><img src="https://img.shields.io/badge/Agent_Skill-SKILL.md-0ab887" alt="Agent Skill Standard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/T4oist/unbloat-settings" alt="MIT license"></a>
  <a href="https://github.com/T4oist/unbloat-settings/stargazers"><img src="https://img.shields.io/github/stars/T4oist/unbloat-settings?style=flat" alt="GitHub Stars"></a>
</p>

<p align="center"><sub><a href="README.md">English</a> · <b>简体中文</b></sub></p>

**免费、开源、不绑定任何前端框架。** 把 `unbloat-settings` 装进你的 AI 编程助手，借鉴 Apple 系统设置（macOS / iOS）与 Antigravity 的克制审美，把像飞机驾驶舱一样臃肿的设置页洗干净。零脚本、零依赖、保留你原有的精美视觉风格。

---

<a id="工作原理"></a>

## 工作原理

当下大量 AI 辅助开发的软件和网站，外观做得很精致，设置页却塞满底层参数、平台 Bug 补丁开关、独立诊断工具与层层嵌套 Tab。`unbloat-settings` 强制执行**开箱即用优先（Smart Defaults）**，并让每一项产品设置经过严格的四步分流。

<details open>
<summary><b>四步分流漏斗</b> &nbsp;—&nbsp; 删除 · 移出 · 合并 · 分层</summary>

所有产品功能/偏好设置必须按严格顺序通过四道筛查，才能决定最终去向：

| 步骤 | 动作 | 命中条件 | 目标去向 |
| --- | --- | --- | --- |
| **1** | **删除（Delete）** | 平台/浏览器 Bug 补丁开关、理应默认开启的节流与安全保护、晦涩内部毫秒阈值 | 删掉开关，改为代码层自动决策或智能默认 |
| **2** | **移出（Move）** | 独立压测/诊断工具；阅读、写作、播放时高频实时调节的选项（字号、语气、专注模式） | 移至 `帮助 / 工具` 菜单，或主界面就地工具栏 |
| **3** | **合并（Merge）** | 多个底层参数共同服务同一体感结果（帧率、分辨率、抗锯齿、重叠动效开关） | 收拢为 1 个面向结果的清晰预设（如 `自动 / 高品质 / 省电`） |
| **4** | **分层（Tier）** | 经前三步留存的日常高频决策 vs. 真·极客微调项 | 主设置页 vs. 独立且可搜索的 `高级 / 自定义` 入口 |

严禁用折叠手风琴或换皮肤「假精简」，也严禁未经分流把杂项一锅端塞进 `高级`。 [查看完整分流与反模式库 →](skills/unbloat-settings/references/triage-and-antipatterns.md)

</details>

<details>
<summary><b>双端等价布局蓝图</b> &nbsp;—&nbsp; 桌面端与移动端，严格 ≤ 2 层</summary>

| 规模 / 视口 | 推荐结构 | 硬性红线 |
| --- | --- | --- |
| **小型工具（&lt; 10 项设置）** | 单页平铺 2–3 个清晰分组卡片 | 不强行塞侧边栏、搜索框或空的 `高级` 入口 |
| **桌面端 / 宽屏（`>= 768px`）** | 单层左侧导航（最多 5–8 个产品分类）+ 右侧扁平卡片 | 禁止分类内再套二级 Tab；禁止多跳迷宫子页面 |
| **移动端 / 窄屏（`< 768px`）** | 分组索引列表 → 推入单层详情页（类 iOS 设置） | 一步返回首页；宽分段控件自动降级为列表 / Bottom Sheet |
| **搜索与生效** | 超过约 15 项或存在 `高级` 入口时必备全局实时搜索 | 同时命中主设置、`高级` 项与同义词；常规项默认即时生效 |

[查看完整布局蓝图 →](skills/unbloat-settings/references/layout-blueprint.md)

</details>

<details>
<summary><b>AI 功能专项治理</b> &nbsp;—&nbsp; 模型 · Prompt · MCP 工具 · 隐私与费用</summary>

| 区域 | 主设置页（面向普通用户） | `高级 / 自定义` 或就地交互 |
| --- | --- | --- |
| **模型与 API** | `自动推荐` 或 2–3 个结果档位 + 脱敏 `API Key` | `Base URL`、Key-Value `Custom Headers`、`Temperature`、`Top-P`、`Max Tokens` |
| **Prompt 与记忆** | 全局 `自定义指令` + 可查看可清除的 `记忆管理` | 单次会话的语气、长度、人设、联网开关移至输入框就地切换 |
| **工具与 MCP 权限** | 3 档信任预设（`总是询问 / 安全自动 / 完全信任`） | 单工具放行/禁用列表（`disabledToolIds[]`）与底层传输配置 |
| **隐私与用量成本** | 始终在主设置醒目露出：训练数据授权（默认**关闭**）、导出、月度预算上限 | 绝不藏进 `高级` |

[查看完整 AI 设置规范 →](skills/unbloat-settings/references/ai-settings.md)

</details>

<details>
<summary><b>双模式工作流与豁免边界保护</b></summary>

- **评审拆解模式（Audit）：** 支持读取代码、截图或 PRD 诊断臃肿根因；仅给截图时会主动列出看不到的盲区并追问；遇到本身已经干净克制的设置页会如实确认，绝不为了凑工作量乱删乱加。
- **代码改造 / 新建模式（Refactor / Build）：** 改造前拆出可勾选的 **Group A（纯设置层）** 与 **Group B（跨业务模块）** 清单及旧配置兼容迁移方案，等待你确认后**端到端完整落地**（也支持显式声明直接改）。
- **严格豁免边界：** 遇到网站里的**个人账号资料、密码/2FA 安全、订阅账单发票、团队成员与权限（RBAC）**自动识别并完全跳过，不误删、不压扁、不占产品分类配额。
- **自动语言跟随：** Skill 本体采用精炼英文编写，会自动按你的提问语言输出报告，并按目标项目语言编写界面文案。

</details>

---

<a id="改造前后对比"></a>

## 改造前后对比

某桌面端音乐播放器的「动画与性能」设置页，原本有 **15 个侧栏分类**、**2 个页内二级 Tab**，单屏堆着 **9 个控件**：

<details open>
<summary><b>拆解示范：15 项侧栏 + 9 个杂乱控件 → 7 个扁平主分类 + 可搜高级区</b></summary>

| 改造前（臃肿原样） | 分流动作 | 改造后（克制直观） |
| --- | --- | --- |
| `修复 Linux 歌词动画卡死` | **删除** | 渲染层静默检测系统/驱动环境自动规避 |
| `后台节流` | **删除** | 窗口最小化/隐藏时默认自动开启 |
| `实验性动画帧率限制`（*可能导致意外问题*） | **删除** | 移除免责声明半成品，帧率并入性能预设 |
| `性能检测`（测一分钟 + `[开始检测]`） | **移出** | 移至 `帮助 → 诊断与性能检测` |
| `开启播放页原生毛玻璃背景` | **移出并合并** | 合并为互斥单选 `播放页背景`（`动态 / 静态 / 原生毛玻璃`） |
| `静态模式` + `关闭主页动态背景` + `降低动态效果` Tab | **合并** | 取消二级 Tab → `视觉性能`（`自动 / 高品质 / 省电`）+ 跟随系统的 `减弱动态效果` |
| `歌词画布分辨率` + `歌词画布抗锯齿` | **收入高级** | 默认自动托管，仅保留手动覆盖项在可搜索的 `高级与自定义` |

普通用户开箱 **0 次调整** 即可顺畅使用；进阶用户搜「分辨率」「抗锯齿」「卡顿」即可一步直达。

</details>

---

<a id="安装方式"></a>

## 安装方式

### 一键安装（`skills` CLI）

```sh
npx skills add T4oist/unbloat-settings
```

### 手动安装

<details open>
<summary><b>复制到对应工具的 skills 目录</b></summary>

克隆仓库或直接复制 `skills/unbloat-settings/` 到对应路径：

| 工具 | 全局目录 | 项目内目录 |
| --- | --- | --- |
| **Antigravity** | `~/.gemini/config/skills/unbloat-settings` | `.agents/skills/unbloat-settings` |
| **Claude Code** | `~/.claude/skills/unbloat-settings` | `.claude/skills/unbloat-settings` |
| **Codex / 通用标准** | `~/.agents/skills/unbloat-settings` | `.agents/skills/unbloat-settings` |
| **Cursor** | `~/.agents/skills/unbloat-settings` | `.cursor/skills/unbloat-settings` |

</details>

---

<a id="兼容工具与用法"></a>

## 兼容工具与用法

**Antigravity · Claude Code · Codex CLI · Cursor · OpenCode**，以及所有支持开放 `SKILL.md` 标准的 AI 编程助手。

| 使用场景 | 示例提问 |
| --- | --- |
| **评审截图或页面** | 「用 `unbloat-settings` 帮我评审这张设置页截图，指出臃肿问题并给出删、移、合方案。」 |
| **读取代码重构 `/settings`** | 「用 `unbloat-settings` 读一下我们项目的 `/settings` 代码，按纯设置层和跨模块改动出方案，确认后端到端重构。」 |
| **从零设计设置架构** | 「用 `unbloat-settings` 给一款支持桌面端和移动端的 AI 写作工具设计一套简洁、开箱即用的设置页。」 |

---

<a id="核心文档索引"></a>

## 核心文档索引

| 文件 | 用途 |
| --- | --- |
| [skills/unbloat-settings/SKILL.md](skills/unbloat-settings/SKILL.md) | 核心执行引擎、四条硬红线、5 步流水线与交付前自检清单 |
| [references/triage-and-antipatterns.md](skills/unbloat-settings/references/triage-and-antipatterns.md) | 四步分流细则、命名反模式库、前后拆解案例、控件选型与克制增添核对表 |
| [references/layout-blueprint.md](skills/unbloat-settings/references/layout-blueprint.md) | 规模自适应结构、桌面/移动 ≤2 层蓝图、独立高级入口、搜索与即时生效规范 |
| [references/ai-settings.md](skills/unbloat-settings/references/ai-settings.md) | AI 功能专项治理：模型与 API、Prompt 与记忆、MCP/工具权限、隐私与费用护栏 |

---

[MIT 开源协议](LICENSE) · [提交 Issue](https://github.com/T4oist/unbloat-settings/issues/new) · [English README](README.md)

<sub>供 AI Agent 与自动化工具直读：<a href="skills/unbloat-settings/SKILL.md">SKILL.md</a> · <a href="skills/unbloat-settings/references/triage-and-antipatterns.md">分流规范</a> · <a href="skills/unbloat-settings/references/layout-blueprint.md">布局蓝图</a> · <a href="skills/unbloat-settings/references/ai-settings.md">AI 专项</a>。</sub>
