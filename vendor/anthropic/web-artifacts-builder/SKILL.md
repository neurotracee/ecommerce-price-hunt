---
name: web-artifacts-builder
description: 一套用于借助现代前端 Web 技术（React、Tailwind CSS、shadcn/ui）创建复杂、多组件单文件 HTML 制品的工具。适用于需要状态管理、路由或 shadcn/ui 组件的复杂制品——不适用于简单的单文件 HTML/JSX 制品。
license: 完整条款见 LICENSE.txt
---

# 网页交互制品构建器

> ## ⚠️ 随包适配说明（先读这段，再决定用不用）
>
> 本文件是随包的中文副本，**是参考方法，不是硬性规范，更不是本项目的默认路线**。
>
> **原文是针对某个特定 Agent 宿主专调过的**，以下说法在本项目里**一律以实际环境为准**：
>
> | 原文说法 | 本项目怎么处理 |
> | --- | --- |
> | 「制品（artifact）」「在对话中把制品展示给用户」 | 就是**一个自包含的单个 HTML 文件**。宿主没有制品渲染能力时，用 `deliver_files` 这类能力占位名交付，缺失时直接给文件路径 |
> | 「测试是可选的，先展示再测试」 | 本项目对 HTML 报告有**双屏自检硬要求**（手机竖屏 + 桌面两档视口，见 `SKILL.md` 与 `vendor/html-visualization/html/scripts/shot.py`）。走本技能路线产出的页面**同样要过这道自检**，不能拿「原文说可选」来跳过 |
>
> **什么时候该用、什么时候不该用**：
> - 该用：确实需要**多组件、状态管理、路由**的复杂交互页面，且**当前环境确认有 Node 18+ 与网络**。
> - **不该用**：常规比价报告——本项目默认产出**单文件自包含 HTML**，见 `vendor/html-visualization/html/SKILL.md`。
> - **不该用**：环境没有 Node / 不能联网安装依赖时，**直接退回单文件 HTML 写法**，不要假装能构建，也不要输出跑不起来的工程。
>
> 与 `vendor/html-visualization/`、`vendor/answer-visualization-preference/`、`SKILL.md` 冲突时，**以后三者为准**。
>
> **跨平台提醒（Windows / macOS / Linux）**：本技能的 `scripts/*.sh` 是 **bash 脚本**，Windows 上**不能**直接在 cmd / PowerShell 里运行，需要 Git Bash 或 WSL。没有 bash 时按下面「手动等价步骤」执行，**不要假装脚本跑过了**。

要构建功能强大的前端交互页面，请按以下步骤操作：
1. 使用 `scripts/init-artifact.sh` 初始化前端仓库
2. 通过编辑生成的代码来开发你的制品
3. 使用 `scripts/bundle-artifact.sh` 将所有代码打包成单个 HTML 文件
4. 把制品展示给用户
5. （可选）测试制品

**技术栈**：React 18 + TypeScript + Vite + Parcel（打包）+ Tailwind CSS + shadcn/ui

## 设计与风格指南

非常重要：为避免所谓的 "AI slop"（AI 味垃圾），不要使用过多居中布局、紫色渐变、千篇一律的圆角，以及 Inter 字体。

## 快速开始

### 第 1 步：初始化项目

运行初始化脚本创建新的 React 项目：
```bash
bash scripts/init-artifact.sh <project-name>
cd <project-name>
```

> **没有 bash 时（Windows cmd / PowerShell 等）**：不要改用 `sh`/`powershell` 硬跑同一个脚本，也不要声称跑过了。按「手动等价步骤」自己建工程，产物与脚本一致即可。

这会创建一个完整配置的项目，包含：
- ✅ React + TypeScript（通过 Vite）
- ✅ Tailwind CSS 3.4.1 及 shadcn/ui 主题系统
- ✅ 已配置路径别名（`@/`）
- ✅ 预装 40+ 个 shadcn/ui 组件
- ✅ 包含所有 Radix UI 依赖
- ✅ 已为打包配置 Parcel（通过 .parcelrc）
- ✅ 兼容 Node 18+（自动检测并固定 Vite 版本）

### 第 2 步：开发你的制品

要构建制品，请编辑生成的文件。相关指导见下文 **常见开发任务**。

### 第 3 步：打包成单个 HTML 文件

要把 React 应用打包成单个 HTML 制品：
```bash
bash scripts/bundle-artifact.sh
```

这会创建 `bundle.html`——一个自包含的制品，所有 JavaScript、CSS 和依赖都已内联。该文件可以直接作为单文件 HTML 交付给用户，在任意浏览器中打开。

**要求**：项目根目录下必须有 `index.html`。

**脚本做了什么**：
- 安装打包依赖（parcel、@parcel/config-default、parcel-resolver-tspaths、html-inline）
- 创建支持路径别名的 `.parcelrc` 配置
- 使用 Parcel 构建（不生成 source map）
- 使用 html-inline 把所有资源内联进单个 HTML

## 手动等价步骤（没有 bash 时用这套）

Windows cmd / PowerShell、或其他没有 bash 的环境，按下面手工做，结果与脚本一致：

```bash
# 1) 建工程（等价于 init-artifact.sh 的核心部分）
npm create vite@latest <project-name> -- --template react-ts
cd <project-name>
npm install
npm install -D tailwindcss@3.4.1 postcss autoprefixer parcel @parcel/config-default parcel-resolver-tspaths html-inline
npx tailwindcss init -p
# 2) 解开随包的 shadcn 组件（scripts/shadcn-components.tar.gz）到 src/components/ui/
# 3) 在 tsconfig / vite 配置里加路径别名 "@/" -> "src/"
# 4) 打包（等价于 bundle-artifact.sh）
npx parcel build index.html --no-source-maps
npx html-inline dist/index.html > bundle.html
```

> 命令在 Windows / macOS / Linux 上通用（都是 npm / npx）。**跑不通就如实说明跑不通**，退回单文件 HTML 写法，不要输出一个打不开的工程。

### 第 4 步：与用户分享制品

最后，把打包好的单个 HTML 文件交付给用户，让他们直接打开查看。**交付方式以当前环境实际能力为准**：有文件交付能力就用，没有就在回复里给出文件路径。

### 第 5 步：测试/可视化制品（可选）

注意：这是完全可选的步骤。仅在必要时或应要求时执行。

要测试/可视化制品，请使用可用的工具（包括其他技能，或 Playwright、Puppeteer 等内置工具）。一般来说，不要一开始就测试制品，因为这会增加从请求到成品可见之间的延迟。先展示制品，之后如有要求或出现问题再测试。

> **本项目补充**：本项目对 HTML 报告有**双屏自检**的硬要求（手机竖屏 + 桌面两档视口，见 `SKILL.md` 与 `vendor/html-visualization/html/scripts/shot.py`）。走本技能路线产出的页面**同样要过这道自检**，不能用「本技能说测试可选」来跳过。

## 参考

- **shadcn/ui 组件**：https://ui.shadcn.com/docs/components