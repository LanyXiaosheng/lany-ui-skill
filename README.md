# Lany UI Skill — 开源前端 UI/UX 工作室技能合集

面向 **Antigravity / Claude Code / Codex** 的一站式前端 UI/UX 技能包与技术栈汇总：整合 **17 个高星免费开源项目**，内含 **42 个即装即用的 Agent Skill**（1 个总入口路由技能 + 41 个上游官方技能），覆盖从「审美定调 → 原型与基础组件 → 动效微交互 → 组件预览与真实浏览器验收」的完整前端交付链路。

> 模型写页面代码已经够快了，成品之间的差距主要靠审美规范、微交互细节与实机验收。

---

## 一、17 个开源项目总览

### 1. 审美与设计规范 Skill（4 个）

| # | 项目 | GitHub | Stars | 集成形态 | 核心能力 |
| :-: | :--- | :--- | :-: | :--- | :--- |
| 1 | **UI UX Pro Max** | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 158k⭐ | 7 个官方 Skill | 按行业与产品风格检索生成整套配色、字体、布局与 Design Tokens |
| 2 | **Taste Skill** | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 125k⭐ | 1 个官方 Skill（含参考图库） | 约束 Agent 按商业产品水准做艺术指导、排版、选字与配图，消除模板感 |
| 3 | **Impeccable** | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 121k⭐ | 1 个官方 Skill（含评审规则与脚本） | 内置设计词汇表与界面质量检查规则，直接对已有页面做审美评审、审计与精修 |
| 4 | **Emil Kowalski Skills** | [emilkowalski/skills](https://github.com/emilkowalski/skills) | 62.4k⭐ | 21 个官方 Skill + 速查表 | 前 Vercel / Linear 设计工程师的动效与 UI 精修规范，教 AI 选对曲线、时长、手势与防抖动 |

### 2. 原型、样式与基础组件（5 个）

| # | 项目 | GitHub | Stars | 集成形态 | 核心能力 |
| :-: | :--- | :--- | :-: | :--- | :--- |
| 5 | **Penpot** | [penpot/penpot](https://github.com/penpot/penpot) | 63.1k⭐ | 技术栈指南（内置 MCP 能力） | 开源免费原型设计工具，直接导出前端代码与 W3C Design Tokens |
| 6 | **shadcn/ui** | [shadcn-ui/ui](https://github.com/shadcn-ui/ui) | 129.9k⭐ | 2 个官方 Skill + 技术栈指南 | 源码级拷贝进项目的 React 组件库，AI 写前端命中率最高 |
| 7 | **Tailwind CSS** | [tailwindlabs/tailwindcss](https://github.com/tailwindlabs/tailwindcss) | 99.1k⭐ | 技术栈指南 | 原子化类名控布局、间距与响应式，AI 写样式最稳 |
| 8 | **Radix UI** | [radix-ui/primitives](https://github.com/radix-ui/primitives) | 19.8k⭐ | 技术栈指南（含迁移 Skill） | 无样式底层交互原语，兜底弹窗、下拉菜单、焦点与键盘无障碍 |
| 9 | **Lucide** | [lucide-icons/lucide](https://github.com/lucide-icons/lucide) | 26.2k⭐ | 技术栈指南 | 2000+ 线条干净、风格统一的开源矢量图标库 |

### 3. 微交互、动效与高频控件（6 个）

| # | 项目 | GitHub | Stars | 集成形态 | 核心能力 |
| :-: | :--- | :--- | :-: | :--- | :--- |
| 10 | **Motion** | [motiondivision/motion](https://github.com/motiondivision/motion) | 36.0k⭐ | 技术栈指南（搭配 Emil 动效技能） | Web 端主力动画库，弹簧物理、布局过渡与滚动动画 |
| 11 | **Magic UI** | [magicuidesign/magicui](https://github.com/magicuidesign/magicui) | 23.9k⭐ | 1 个官方 Skill + 技术栈指南 | 带光效与动效的现成展示型组件，适合官网首屏与 Bento 卡片 |
| 12 | **Floating UI** | [floating-ui/floating-ui](https://github.com/floating-ui/floating-ui) | 32.9k⭐ | 技术栈指南 | 专门处理悬浮菜单、气泡提示和下拉框定位，防溢出屏幕边界 |
| 13 | **Sonner** | [emilkowalski/sonner](https://github.com/emilkowalski/sonner) | 13.4k⭐ | 1 个官方 Skill (`ask-sonner`) + 指南 | 手感丝滑的 React Toast 轻提示通知组件 |
| 14 | **dnd kit** | [clauderic/dnd-kit](https://github.com/clauderic/dnd-kit) | 17.9k⭐ | 技术栈指南 | 看板排序和列表拖拽重排最稳的 React 拖拽库 |
| 15 | **Recharts** | [recharts/recharts](https://github.com/recharts/recharts) | 27.9k⭐ | 技术栈指南 | 基于 React + D3 的后台与数据分析交互图表库 |

### 4. 预览与浏览器验收（2 个）

| # | 项目 | GitHub | Stars | 集成形态 | 核心能力 |
| :-: | :--- | :--- | :-: | :--- | :--- |
| 16 | **Storybook** | [storybookjs/storybook](https://github.com/storybookjs/storybook) | 91.9k⭐ | 7 个官方 Skill + 技术栈指南 | 独立组件工作台，隔离预览所有状态并执行可访问性测试 |
| 17 | **Playwright** | [microsoft/playwright](https://github.com/microsoft/playwright) | 101.7k⭐ | 1 个官方 Skill (`playwright-cli`) + 指南 | 让 Agent 开真实浏览器跑页面、截图验收排版和交互是否崩坏 |

---

## 二、仓库目录结构

```text
lany-ui-skill/
├── plugin.json                     # Antigravity 插件清单（可整体开关）
├── README.md                       # 项目说明与安装文档
├── 技能总览.md                      # 42 个技能的场景速查表与组合流水线
├── UPSTREAM.md                     # 上游仓库来源、Commit SHA 与开源协议清单
├── docs/
│   ├── emil-ui-cheatsheet.md       # Emil Kowalski UI 细节速查表
│   └── emil-performance-cheatsheet.md # Emil 动效与前端性能速查表
├── scripts/
│   └── install.sh                  # 一键安装到 Antigravity / Claude Code / Codex
└── skills/                         # 42 个技能目录（1 个总入口 + 41 个上游官方技能）
    ├── lany-ui-studio/             # 总入口路由技能 + 17 个仓库选型速查
    ├── ui-ux-pro-max/              # + design, design-system, ui-styling, brand, banner-design, slides
    ├── taste-skill/                # 商业级审美与参考图库
    ├── impeccable/                 # 界面质量评审与精修
    ├── emil-design-eng/            # + animate, review-animations, ask-sonner 等共 21 个
    ├── shadcn/                     # + migrate-radix-to-base
    ├── magic-ui/
    ├── storybook-init/             # + storybook-setup, write-stories, component-docs, test-stories, ui-review, storybook-upgrade
    └── playwright-cli/
```

---

## 三、快速安装（Antigravity / Claude Code / Codex）

克隆仓库后，运行内置安装脚本：

```bash
git clone https://github.com/LanyXiaosheng/lany-ui-skill.git
cd lany-ui-skill
./scripts/install.sh
```

脚本默认会自动完成三端配置（幂等安全，不覆盖已有同名非本仓库目录）：

| 客户端 | 安装位置 | 生效方式 |
| :--- | :--- | :--- |
| **Antigravity** | `~/.gemini/config/plugins/lany-ui-skill`（插件软链） | 自动加载，可在 Customizations 页面作为一个整体插件开关 |
| **Claude Code** | `~/.claude/skills/<skill>`（软链到 `skills/*`） | 新开会话即可通过 `/<skill>` 或自然语言触发 |
| **Codex** | `~/.codex/skills/<skill>`（软链到 `skills/*`） | 在对话中通过 `$<skill>` 或自然语言触发 |

按需只装单个客户端：

```bash
./scripts/install.sh --antigravity   # 仅安装为 Antigravity 插件
./scripts/install.sh --claude        # 仅链接到 Claude Code
./scripts/install.sh --codex         # 仅链接到 Codex
./scripts/install.sh --agents        # 额外链接到 ~/.agents/skills
```

---

## 四、推荐用法

- **不确定选哪个技能**：直接调用 `lany-ui-studio`，让它按「设计规范 → 组件构建 → 动效精修 → 浏览器验收」四步自动路由。
- **从零新建高质感页面**：`ui-ux-pro-max`（生成设计系统）→ `taste-skill`（拉高视觉品味）→ `shadcn` + `magic-ui`（组件落地）→ `emil-design-eng` / `animate`（微交互）→ `impeccable`（审美评审）→ `playwright-cli`（截图验收）。
- **精修已有页面**：`impeccable` + `review-animations` + `break-ui` + `fix-layout-shift`。

完整 42 个技能速查表与最短调用示例，见 [技能总览.md](./技能总览.md)。

---

## 五、开源致谢与协议

本仓库中的总入口技能、脚本与中文汇总文档采用 **MIT License**；`skills/` 与 `docs/` 中收录的 41 个上游官方技能完整保留各自原仓库的开源协议（MIT / Apache-2.0 等）。详细溯源与 Commit SHA 见 [UPSTREAM.md](./UPSTREAM.md)。
