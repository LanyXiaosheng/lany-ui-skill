---
name: lany-ui-studio
description: >-
  Master router and workflow orchestrator for the 17-repo open-source UI/UX
  studio stack (design systems, taste/art direction, 62-rule critique, Emil
  Kowalski animation craft, shadcn/ui, Tailwind CSS, Radix UI, Lucide, Motion,
  Magic UI, Floating UI, Sonner, dnd-kit, Recharts, Penpot, Storybook, and
  Playwright). Use when starting a frontend UI project, picking the right UI
  skill or library, or running an end-to-end design -> build -> polish -> verify
  workflow.
---

# Lany UI/UX Studio — 总入口与路由指南

本技能是 `lany-ui-skill` 套件的总入口，负责把 **17 个高星开源 UI/UX 仓库** 与 **41 个已安装的专项官方 Skill** 串成一条可执行的「设计规范 → 组件构建 → 动效精修 → 浏览器验收」流水线。

## 一、快速路由：按任务阶段选技能

不要一次性把所有技能全加载进上下文；按当前所处阶段只激活 1–2 个对应技能：

### 阶段 1：审美定位、配色字体与设计系统
- **从零建立整套设计系统（配色 / 字体 / 布局 / 风格）**：调用 `ui-ux-pro-max`（可运行其 `scripts/search.py "<需求>" --design-system` 生成完整规范）或 `design-system`。
- **防止 AI 模板感、建立商业级艺术指导与版式品味**：调用 `design-taste-frontend`（目录 `taste-skill`）。
- **品牌识别 / Banner / 演示文稿**：按需调用 `brand`、`banner-design`、`slides`、`design`。
- **把本轮对话里的审美修正沉淀为项目规范 `DESIGN.md`**：会话收尾时调用 `learn-taste`。

### 阶段 2：原型、样式与基础组件选型
- **挑选前端组件/动效/交互库（避免手搓或选错包）**：先读 [ui-stack-guide.md](./references/ui-stack-guide.md)，或调用 `pick-ui-library`。
- **使用 / 新增 / 调试 shadcn/ui 组件**：调用 `shadcn` 或 `ui-styling`。
- **从 Radix UI 迁移到 Base UI**：调用 `migrate-radix-to-base`。
- **添加高质感官网首屏与光效展示组件**：调用 `magic-ui`。
- **探索同一界面的多个视觉方案并对比切换**：调用 `prototype`。

### 阶段 3：微交互、动效与界面精修
- **从零编写单个微交互 / 物理弹簧动效**：调用 `animate`（React Native / Expo 用 `animate-expo`）。
- **整体设计工程品味与苹果级流体交互**：调用 `emil-design-eng`、`apple-design`。
- **拖拽 / 滑动 / 抽屉手势（1:1 跟手与可打断）**：调用 `gestures`。
- **多元素编排（进场顺序 / 错峰 / 并行）**：调用 `choreograph`。
- **动效词汇反查 / 性能优化 / 找该加和该删的动效**：调用 `animation-vocabulary`、`animation-performance`、`find-animation-opportunities`、`remove-animations`。
- **Toast 轻提示（Sonner）最佳实践**：调用 `ask-sonner`。
- **移动端原生手感修复（100vh、sticky hover、safe-area、输入框缩放）**：调用 `mobile-native`。
- **审美评审、62 条界面质量检查、反 AI 味精修**：调用 `impeccable` 与 `review-animations` / `improve-animations`。
- **不确定该用 Emil 哪一个技能**：调用 `ask-emil`。

### 阶段 4：组件预览、极端数据压测与真实浏览器验收
- **用极端脏数据（超长用户名、空列表、超大数字）压测界面**：调用 `break-ui`。
- **排查并消除页面加载与交互导致的布局抖动（CLS）**：调用 `fix-layout-shift`。
- **独立组件预览与多状态文档（Storybook）**：按阶段调用 `storybook-init`、`storybook-setup`、`write-stories`、`component-docs`、`test-stories`、`ui-review`、`storybook-upgrade`。
- **开真实浏览器跑页面、截图验收排版和交互**：调用 `playwright-cli`。

## 二、标准端到端流水线（推荐）

当你接到「从零做一个高质量前端页面/应用」时，按以下 4 步推进：

1. **定调与规范**：用 `ui-ux-pro-max` 生成配色/字体/token 基准，用 `taste-skill`（`design-taste-frontend`）锁定商业级版式方向，避免默认模板味。
2. **搭骨架与组件**：以 `Tailwind CSS` + `shadcn/ui`（底层 `Radix UI` + `Floating UI`）+ `Lucide` 搭起基础界面；官网展示区按需引入 `Magic UI`，通知用 `Sonner`，拖拽用 `dnd-kit`，图表用 `Recharts`。参考 [ui-stack-guide.md](./references/ui-stack-guide.md)。
3. **打磨动效与审美**：用 `Motion` + `animate` / `emil-design-eng` 补齐有物理反馈的微交互，再用 `impeccable` + `review-animations` 逐项体检、清理多余动效和视觉粗糙点。
4. **实机验证与防崩**：用 `break-ui`、`fix-layout-shift` 检查边界数据与布局抖动；组件库项目用 `Storybook` 隔离预览，页面级用 `playwright-cli` 开真实浏览器截图验证桌面端与移动端无溢出、无错位。

## 三、17 个开源项目技术栈参考

关于 Penpot、shadcn/ui、Tailwind CSS、Radix UI、Lucide、Motion、Magic UI、Floating UI、Sonner、dnd-kit、Recharts、Storybook、Playwright 的安装命令、选型边界与常见坑位，按需阅读：
- [17 个开源项目技术栈选型与安装速查](./references/ui-stack-guide.md)
