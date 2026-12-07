# vendor/ · 随包内置的可视化技能

这里放的是**本技能写 HTML 报告时必须读取**的技能，随包分发，保证换机器、换宿主都能找到，不依赖任何绝对路径。另有一组**设计类补充技能**（`anthropic/`），按需读取。

## 目录映射

| 本目录 | 维护来源（本项目通用化技能库，仅供维护者追查） |
| --- | --- |
| `answer-visualization-preference/SKILL.md` | 回答可视化偏好技能（个人回答可视化偏好） |
| `html-visualization/html/` | 通用化 HTML 技能（已去品牌化，按能力占位名调用） |
| `html-visualization/ai-visualization/` | 通用化可视化技能（内部 `name` 为 `visualization`；目录名保持 `ai-visualization` 以兼容仓库内全部相对路径与校验） |
| `anthropic/theme-factory/` | 主题配色工厂（10 套配色 + 字体主题） |
| `anthropic/algorithmic-art/` | 算法艺术（p5.js 生成视觉，含 `templates/`） |
| `anthropic/canvas-design/` | 画布设计（静态海报 PNG/PDF；**本副本不打包字体**） |
| `anthropic/web-artifacts-builder/` | 网页交互制品构建（React + Tailwind + shadcn/ui 打包成单文件，需 Node 环境） |

> 上游原始路径**故意不写进本仓库**，也不允许任何技能文件写死：实际位置因机器、宿主而不同（如 `%LOCALAPPDATA%\...\.user_skills\...`、`~/.dsh/skills/...`、`/mnt/...` 各不相同）。**一律用相对路径 `vendor/...` 定位。**

## 使用约定

1. **写 HTML 前必须同时读** `vendor/answer-visualization-preference/SKILL.md` 与 `vendor/html-visualization/html/SKILL.md`；命中图表/图解分支时，再按 `vendor/html-visualization/ai-visualization/SKILL.md` 的路由加载它自己的 `references/` 文件（按需，不预读）。
2. **`anthropic/` 是补充，不是必读**：只有出现配色统一、封面/装饰视觉、静态海报、复杂交互页面这类需求时才读，**先看 `anthropic/README.md` 的适用边界**。它与上面三个技能冲突时，**以上面三个技能和 `SKILL.md` 为准**。
3. **`anthropic/` 里的原文是针对特定 Agent 宿主专调过的**：「制品」「在对话中展示」「用 Read 工具」「保留某某品牌配色」这类措辞**一律以当前实际环境的能力为准**，做不到就换等价做法，**不要假装能做到**，也不沿用原作者的视觉识别。
4. **目录改名不改内容**：为跨平台与跨宿主稳定，`html（网页）` → `html`、`ai-visualization（AI数据可视化）` → `ai-visualization`。技能内部的相互引用都是相对路径（`references/...`、`assets/...`），改名不影响使用。
5. **不要就地修改这里的内容**：这些是维护者从通用化技能库同步过来的副本。要改就改维护源头、再重新同步打包，否则下次覆盖会丢失。
6. `html/scripts/shot.py` 是双屏自检脚本（截图 + 结构/溢出检查），跑不动（缺 Playwright 等依赖）时按技能内的降级方式处理。
7. **⚠️ 技能原文里的「默认屏幕适配」两档尺寸作废，一律以实际设备为准**：`html/SKILL.md` 与 `ai-visualization/SKILL.md` 里若出现「笔记本 2160×1440 / 缩放 150%（约 1440×960，3:2）」和「手机 1440×3168 / 约 1080×2376，约 2.2:1」，那是某台具体设备的尺寸，不是通用标准。本技能**不照抄**这两档：视口一律现场探测（命令查本机屏幕，或按用户设备型号查资料），取不到才用保守缺省并在报告「局限」注明。与技能原文冲突时，**以本节为准**。

## 版权与许可说明

- `answer-visualization-preference/` 与 `html-visualization/` 已按通用化要求做过**去品牌化改写**（交付工具名、运行时判断、私有输出协议等），不再绑定任何厂商或特定宿主；原始思路与部分内容来自公开技能。
- `anthropic/` 下各技能版权归 Anthropic 所有，采用 **Apache License 2.0**（见各技能目录内的 `LICENSE.txt`），为中文翻译版随包副本；如与英文原文有出入，以英文原文为准。
- 二次分发时，请同时遵守本项目的 **CC BY-SA 4.0 / MIT** 与任何仍适用于原始内容的上游许可；各文件的来源与使用条件以对应 `SKILL.md` 及其上游声明为准。
- `html/assets/vendor/acorn.cjs` 附带 `acorn.LICENSE`，请一并保留，并继续遵守其原有许可。
