# 17 个开源 UI/UX 项目技术栈选型与安装速查

本参考文档汇总了组成免费开源 UI/UX 工作室的 17 个仓库，包含各自定位、安装命令与配套 Skill 映射。

---

## 一、审美与设计规范 Skill（4 个仓库）

| # | 项目 | 仓库 | 已安装 Skill | 核心职责 |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **UI UX Pro Max** | `nextlevelbuilder/ui-ux-pro-max-skill` | `ui-ux-pro-max`, `design`, `design-system`, `ui-styling`, `brand`, `banner-design`, `slides` | 按行业/产品类型检索生成整套配色、字体、样式与 Token 规范 |
| 2 | **Taste Skill** | `Leonxlnx/taste-skill` | `taste-skill` (`design-taste-frontend`) | 商业产品级艺术指导、参考图库与反 AI 模板感约束 |
| 3 | **Impeccable** | `pbakaus/impeccable` | `impeccable` | 设计词汇表与界面质量评审/审计/精修规则 |
| 4 | **Emil Kowalski Skills** | `emilkowalski/skills` | `emil-design-eng`, `animate`, `review-animations`, `apple-design`, `gestures`, `ask-sonner` 等 21 个 | Vercel / Linear 级设计工程与微交互曲线、时长、性能、手势规范 |

---

## 二、原型、样式与基础组件（5 个仓库）

### 5. Penpot (`penpot/penpot`)
- **定位**：开源免费原型设计工具（Figma 开源替代），支持 CSS Grid / Flex 布局与 Design Tokens，原生导出前端代码与设计变量，且官方仓库内置 MCP 支持。
- **使用方式**：
  - 在线版：<https://design.penpot.app>
  - 自托管：`docker compose up -d`（参考 `penpot/penpot` 的 `docker/` 目录）
- **适用场景**：需要可视化原型评审、导出 W3C Design Tokens / CSS 变量给 Agent 还原页面。

### 6. shadcn/ui (`shadcn-ui/ui`)
- **定位**：源码级拷贝进项目的 React 组件体系，AI 生成命中率最高的组件库。
- **配套官方 Skill**：`shadcn`、`migrate-radix-to-base`（已安装）
- **初始化与安装**：
  ```bash
  npx shadcn@latest init
  npx shadcn@latest add button card dialog dropdown-menu input tabs
  ```
- **注意事项**：直接修改 `components/ui/*` 中的组件源码以契合项目主题，不要用 `!important` 硬覆盖。

### 7. Tailwind CSS (`tailwindlabs/tailwindcss`)
- **定位**：原子化 CSS 框架，靠类名直接控制布局、间距、配色变量与响应式断点。
- **安装（Vite / v4）**：
  ```bash
  npm install tailwindcss @tailwindcss/vite
  ```
- **最佳实践**：把配色、圆角、阴影统一定义为 CSS 变量（`@theme` / `:root`），避免在 JSX 中硬编码零散色值。

### 8. Radix UI (`radix-ui/primitives`)
- **定位**：无样式底层交互原语，兜底弹窗焦点管理、键盘导航、ARIA 可访问性、Portal 与遮罩层。
- **安装（统一包或按需包）**：
  ```bash
  npm install radix-ui
  # 或按需安装单个原语，如：
  npm install @radix-ui/react-dialog @radix-ui/react-popover
  ```
- **选型建议**：常规业务直接通过 `shadcn/ui` 使用；需要完全自定义视觉但要求严格无障碍交互时直接基于 Radix Primitives 封装。

### 9. Lucide (`lucide-icons/lucide`)
- **定位**：2000+ 线条干净、风格高度一致的开源 SVG 图标库。
- **安装**：
  ```bash
  npm install lucide-react
  ```
- **视觉规范**：同一层级图标保持统一 `size`（如 `16` / `18` / `20`）与 `strokeWidth`（推荐 `1.75` 或 `2`），不要在同一界面混用多套不同描边风格的图标库。

---

## 三、微交互、动效与高频控件（6 个仓库）

### 10. Motion (`motiondivision/motion`)
- **定位**：Web 端主力动画库（原 Framer Motion），支持弹簧物理、共享布局过渡 (`layoutId`)、退出动画 (`AnimatePresence`) 与滚动驱动动画。
- **安装**：
  ```bash
  npm install motion
  ```
- **搭配 Skill**：`animate`、`choreograph`、`animation-performance`、`gestures`。
- **避坑**：优先只动画化合成层属性（`transform` / `opacity` / `clip-path`），避免高频动画 `width` / `height` / `top` / `left` 引发重排。

### 11. Magic UI (`magicuidesign/magicui`)
- **定位**：带光效、粒子、边框流光和动效的现成展示型组件，专攻官网 Hero、Bento Grid、Marquee 与数据亮点卡片。
- **配套官方 Skill**：`magic-ui`（已安装）
- **安装（通过 shadcn CLI 注册表）**：
  ```bash
  npx shadcn@latest add @magicui/shimmer-button
  npx shadcn@latest add @magicui/bento-grid
  ```
- **克制原则**：光效组件只用于视觉焦点区域，后台工具界面切忌滥用。

### 12. Floating UI (`floating-ui/floating-ui`)
- **定位**：专门处理悬浮菜单、Tooltip、Popover、下拉框的智能定位（`flip` / `shift` / `offset` / `autoUpdate`），防止溢出屏幕边界。
- **安装**：
  ```bash
  npm install @floating-ui/react
  ```
- **选型建议**：已用 Radix / shadcn 的弹层内置定位能力；自研悬浮菜单、画布浮窗、Slash Command 菜单时直接用 `@floating-ui/react`。

### 13. Sonner (`emilkowalski/sonner`)
- **定位**：Emil Kowalski 出品的高手感 React Toast 轻提示组件，默认叠层展开与滑动关闭体验极佳。
- **配套官方 Skill**：`ask-sonner`（已安装）
- **安装**：
  ```bash
  npm install sonner
  ```
- **用法要点**：应用根节点只挂载一次 `<Toaster richColors position="bottom-right" />`，异步请求优先使用 `toast.promise(...)`。

### 14. dnd kit (`clauderic/dnd-kit`)
- **定位**：React 看板排序、列表拖拽重排与跨容器拖放的稳定方案，支持键盘拖拽与触控传感器。
- **安装**：
  ```bash
  npm install @dnd-kit/core @dnd-kit/sortable @dnd-kit/utilities
  ```
- **用法要点**：拖拽预览使用 `<DragOverlay>` 避免列表项跳动，为 `PointerSensor` 配置 `activationConstraint: { distance: 6 }` 防止误触点击事件。

### 15. Recharts (`recharts/recharts`)
- **定位**：基于 React + D3 的声明式交互图表库，适合后台管理与数据分析页面。
- **安装**：
  ```bash
  npm install recharts
  ```
- **用法要点**：始终外包 `<ResponsiveContainer width="100%" height={300}>`，并自定义 `Tooltip` 样式以契合整体设计系统配色，不要留默认白底粗黑框。

---

## 四、预览与浏览器验收（2 个仓库）

### 16. Storybook (`storybookjs/storybook`)
- **定位**：组件隔离开发与多状态可视化工作台（默认/加载/空态/报错/移动端一目了然）。
- **配套官方 Skill**：`storybook-init`, `storybook-setup`, `write-stories`, `component-docs`, `test-stories`, `ui-review`, `storybook-upgrade`（共 7 个，已安装）
- **初始化**：
  ```bash
  npx storybook@latest init
  ```

### 17. Playwright (`microsoft/playwright`)
- **定位**：跨浏览器（Chromium / Firefox / WebKit）自动化测试与视觉截图验收框架，让 Agent 亲自打开真实浏览器检查排版、交互、控制台报错与响应式断层。
- **配套官方 Skill**：`playwright-cli`（已安装）
- **安装**：
  ```bash
  npm init playwright@latest
  # 或快速全局使用 Playwright CLI
  npx @playwright/cli --help
  ```
- **验收清单**：桌面端（`1440x900`）与移动端（`390x844`）双断点截图、检查水平滚动溢出、检查 Console / Page Error 为 0、验证关键交互链路。
