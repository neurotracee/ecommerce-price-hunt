# v1.5.1 · ecommerce-price-hunt

**中文** | [English](#english)

> 本页只写这一版改了什么。安装、授权、作者与制作方式、免责声明一律见 [README.md](README.md)，不在这里重复。

## 更新与修复

- **新增随包设计技能** `vendor/anthropic/`（按需读取，不是必读）：主题配色、生成艺术、静态海报、复杂交互页面。
- **来源**：上面四个技能取自 Anthropic 开源技能库 <https://github.com/anthropics/skills>（Apache-2.0），用的是社区中文翻译版，各技能目录内保留原始 `LICENSE.txt`。本项目只做了这些改动：删去针对特定宿主的专调措辞（制品、对话内展示、指定工具名）与原品牌视觉约束，每个技能顶部加「随包适配说明」，补跨平台说明，剔除约 5.5 MB 字体。逐个对应：

  | 技能 | 保留 | 改动 |
  | --- | --- | --- |
  | `theme-factory` | 10 套主题与展示 PDF 原样 | 仅加适配说明 |
  | `algorithmic-art` | 交互骨架、模板 | 配色与视觉整体换掉 |
  | `canvas-design` | `SKILL.md` 与许可 | 字体不打包 |
  | `web-artifacts-builder` | 脚本与组件包 | 补 Windows 手动等价步骤 |

- **未随包** `frontend-design`、`webapp-testing`：前者设计方法已被现有随包技能吸收，后者与 `shot.py` 双屏自检重叠，留着是两套并存的负担。
- **每个新技能顶部加「随包适配说明」**：原文有针对特定 Agent 宿主的专调措辞（制品、对话内展示、指定工具名、原品牌配色），一律以当前实际环境为准，做不到就换等价做法，不得假装做到。
- **跨平台**：新增目录与文件名全 ASCII、文本统一 LF、二进制不转换；`web-artifacts-builder` 的 bash 脚本在 Windows 上不能直接跑，补了 npm / npx 手动等价步骤。
- **校验加固**：`scripts/validate.py` 新增新技能齐全性、适配说明、字体不打包等检查。
- 比价流程、药品专项、平台实录、报告规范与自检**均未改动**。

安装：下载 `ecommerce-price-hunt-v1.5.1.zip`，发给 AI，说「帮我安装它到本地目录即可，我要把它添加进来」。

- GitHub：<https://github.com/neurotracee/ecommerce-price-hunt/releases/download/v1.5.1/ecommerce-price-hunt-v1.5.1.zip>
- Gitee（国内更快）：<https://gitee.com/bio234/ecommerce-price-hunt/releases/download/v1.5.1/ecommerce-price-hunt-v1.5.1.zip>

---

# English

[中文](#v151--ecommerce-price-hunt) | **English**

> This page lists only what changed in this version. Installation, licensing, authorship and disclaimers live in [README.md](README.md) and are not repeated here.

## Changes and fixes

- **New bundled design skills** under `vendor/anthropic/` (read on demand, not mandatory): colour themes, generative art, static posters, complex interactive pages.
- **Where they come from**: those four skills are taken from Anthropic's open-source skills repository <https://github.com/anthropics/skills> (Apache-2.0), via the community Chinese translation; each skill folder keeps its original `LICENSE.txt`. This project only changed the following: host-specific wording was removed (artifacts, in-conversation display, specific tool names) along with the original branding constraints, a bundled-adaptation notice was added at the top of every skill, cross-platform notes were added, and about 5.5 MB of fonts were dropped. Skill by skill:

  | Skill | Kept | Changed |
  | --- | --- | --- |
  | `theme-factory` | 10 themes and the showcase PDF as-is | adaptation notice only |
  | `algorithmic-art` | interaction skeleton and templates | palette and visuals replaced |
  | `canvas-design` | `SKILL.md` and licence | fonts not bundled |
  | `web-artifacts-builder` | scripts and component bundle | Windows manual equivalent steps added |

- **Not bundled**: `frontend-design` (its method is already covered by the existing bundled skills) and `webapp-testing` (overlaps with the dual-screen self-check in `shot.py`).
- **Every new skill carries a "bundled adaptation notice"**: wording tuned for a specific Agent host (artifacts, in-conversation display, specific tool names, original branding) is governed by what the current environment can actually do — use an equivalent approach when it cannot, never pretend it worked.
- **Cross-platform**: ASCII-only paths for new skills, LF line endings for text, binaries untouched; the bash scripts in `web-artifacts-builder` cannot run directly on Windows, so npm / npx manual equivalents are included.
- **Validation hardened**: `scripts/validate.py` now checks the new skills are present, that each carries its adaptation notice, and that no font directory is bundled.
- Comparison flow, medicine specialisation, platform playbooks, report spec and self-checks are **unchanged**.

Install: download `ecommerce-price-hunt-v1.5.1.zip`, hand it to your AI, and say: "帮我安装它到本地目录即可，我要把它添加进来."

- GitHub: <https://github.com/neurotracee/ecommerce-price-hunt/releases/download/v1.5.1/ecommerce-price-hunt-v1.5.1.zip>
- Gitee (faster in mainland China): <https://gitee.com/bio234/ecommerce-price-hunt/releases/download/v1.5.1/ecommerce-price-hunt-v1.5.1.zip>
