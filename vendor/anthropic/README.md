# vendor/anthropic —— 随包的通用设计技能副本（中文）

本目录是 [anthropics/skills](https://github.com/anthropics/skills) 中与 **HTML 页面、可视化、视觉设计** 相关技能的**中文翻译版随包副本**，采用 Apache License 2.0（各技能目录内 `LICENSE.txt`）。

## 为什么随包

`vendor/html-visualization/` 已经能完成「单文件 HTML 报告 + 图表」这条主路线。但报告的**配色体系、字体搭配、视觉气质**需要更系统的设计方法，这部分能力放在这里，按需读取。

## 目录

| 技能目录 | 原始名称 | 什么时候读 |
| --- | --- | --- |
| `theme-factory/` | theme-factory | 需要给报告定一套协调的配色 + 字体时（10 套预设主题） |
| `algorithmic-art/` | algorithmic-art | 需要生成式 / 算法视觉（封面、背景、装饰图）时 |
| `canvas-design/` | canvas-design | 需要产出静态海报 / 封面（PNG / PDF）时 |
| `web-artifacts-builder/` | web-artifacts-builder | 需要**多组件、带状态管理**的复杂交互页面时（需 Node 环境，非默认路线） |

## 使用约定（重要）

1. **这些是参考方法，不是硬性规范。** 原文针对特定 Agent 宿主做过专调，措辞里会出现「制品（artifact）」「在对话中展示」「用 Read 工具」这类宿主相关说法。**一律以当前实际环境的能力为准**：宿主没有对应能力就换等价做法，不要因为原文写了就假装能做到。
2. **不要照搬原文的品牌与视觉硬约束。** 原文模板里的品牌配色、字体、页头页尾结构属于原作者的视觉识别，**不要求保留**；本项目的报告配色以 `theme-factory/` 选定的主题或用户指定风格为准。
3. **与 `vendor/html-visualization/` 冲突时，以 `vendor/html-visualization/` 和 `SKILL.md` 为准。** 本目录是补充，不是覆盖。
4. **只用相对路径**：`vendor/anthropic/...`。严禁写死任何机器或宿主专属的绝对路径。
5. **本目录是随包副本，不要就地改**：要改请改维护源头再重新同步。

## 与已有技能的关系

- `webapp-testing`（Playwright 测试）**未随包**：与 `vendor/html-visualization/html/scripts/shot.py` 的双屏自检功能重叠，避免两套并存。
- `frontend-design`（前端界面设计）**未随包**：其设计方法已被 `vendor/html-visualization/` 与 `vendor/answer-visualization-preference/` 吸收并针对本项目改写。

## 跨平台兼容（Windows / macOS / Linux）

本目录所有文件都按「换机器、换系统也能直接用」处理：

1. **只用相对路径**：一律 `vendor/anthropic/...`，不写死任何盘符、`%LOCALAPPDATA%\...`、`~/.dsh/skills/...`、`/mnt/...`。
2. **目录与文件名全部用 ASCII**：`theme-factory`、`algorithmic-art`、`canvas-design`、`web-artifacts-builder`，不含中文括号或空格，避免在 Windows / 旧版 shell / 压缩工具上出现路径问题。
3. **换行符统一 LF**：文本文件（`.md` / `.html` / `.js` / `.sh` / `.txt`）在仓库里一律 LF；二进制（`.pdf` / `.tar.gz`）不做转换，见根目录 `.gitattributes`。
4. **脚本的运行前提要如实说明**：`web-artifacts-builder/scripts/*.sh` 是 **bash 脚本**，Windows 上不能直接在 cmd / PowerShell 里跑，需要 Git Bash 或 WSL；没有 bash 时按该技能 `SKILL.md` 里的「手动等价步骤」执行，**不要假装脚本跑过了**。
5. **字体与二进制资源不随包**：`canvas-design` 的字体目录已剔除（体积约 5.5 MB），需要时用系统已装字体或按需联网获取开源字体；`theme-factory/theme-showcase.pdf` 保留，但**读不到 PDF 时不要假装看过**，改用 `themes/*.md` 里的色值与字体文字说明。
6. **外部依赖要现场确认**：p5.js 走 CDN、React 路线需要 Node 18+ 与网络。**当前环境不满足就放弃该路线**，退回单文件 HTML / 纯 CSS / 内联 SVG，并在报告「局限」里写明降级原因。

## 版权

原始技能版权归 Anthropic 所有，Apache License 2.0。中文翻译仅供学习参考；如与英文原文有出入，以英文原文为准。
