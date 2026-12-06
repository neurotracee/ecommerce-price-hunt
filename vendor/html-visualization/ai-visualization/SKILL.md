---
name: visualization
description: 当回答涉及趋势、占比、比较、流程、机制、因果、架构、关系、时间线、状态机、算法步骤、参数变化、原图证据，或用户明确要求图表、图解、知识配图、标注、动态/交互演示时使用。优先用 ECharts、带明确标记的确定性 HTML/SVG 或原图叠加；解释性知识配图和原图参考重绘可用生成式知识配图；不承接地图、附件交付、海报、头像、写实图片和纯艺术插画。
---

> **通用调用说明**：本技能不绑定任何厂商。文中的 `office-cli`、`deliver_files`、`image_gen`、`general_search`、`image_search` 等只是能力占位名，分别代表当前环境可用的办公套件 CLI、文件交付、图片生成、联网搜索等能力。请按实际环境替换为等价工具；若某项能力缺失，按文中的降级方案处理，不要猜测私有接口。


# 统一可视化

将适合图形表达的内容转成可复核、可运行的可视化回复。只选择能明显增加理解的最少模块。

## Agent 调用约定

本技能不绑定任何厂商工具，按能力名调用当前环境已有的工具：

| 能力 | 用途 | 缺失时 |
|---|---|---|
| 文件写入 / 读取 | 写出独立 HTML、读取素材 | 无法写文件则用文字 + 代码块降级 |
| ECharts / 前端库 CDN | 精确数据图 | 换静态 SVG 或表格 |
| 图片生成 / 图片搜索 | 解释性配图、真实素材 | 用用户素材或文字 + 结构图降级 |
| 浏览器 / 截图 | 检查 HTML 渲染与窄屏 | 跳过截图，做静态检查 |
| 事实搜索 | 核验年份、数据、事件 | 不画未核验的真实数据 |

调用前先看工具是否存在、参数是否支持；不要猜测私有 API，也不要把某个平台的工具名写死。`image_gen`、`general_search`、`image_search` 等名称只是能力示例，按当前环境替换。

## 路由

按顺序判断，首次命中即确定主模式：

1. **图示是否明显优于文字？** 否，或用户明确只要文字 → `text_only`。
2. **结论是否依赖用户原图的真实位置、数量、边界、路径或匹配？** 是 → `static_image_overlay`。
3. **核心是否是精确数值的趋势、占比、排行、分布、相关性或多指标比较？** 是 → `echarts`。
4. **核心是否需要解释性插画、视觉隐喻或明确允许的原图参考重绘？** 是，且不要求精确连线、逐字文字或交互 → `generated_illustration`；普通可枚举知识结构继续下一步。
5. **核心是否是可准确枚举的流程、机制、架构、关系、时间线、状态或算法过程？** 是 → `html_svg`。
6. 结构或事实不足以可靠绘制 → `text_only`。

用户明确要求 ECharts/option 时直接选择 `echarts`。原图仅用于观察结构且用户要简化示意时，选择 `html_svg` 并标明“示意”，不得替代原图证据。
可准确枚举的知识结构仍默认 HTML/SVG；强调解释性插画、视觉隐喻或参考重绘时选择生成式知识配图。事实不足时不得用生成图补造。

## 不使用

- 简短事实、确认、普通改写、翻译、闲聊或纯文字已足够清楚。
- 海报、头像、壁纸、写实图片、纯艺术插画或与知识讲解无关的风格化创作。
- 地图、导航、地理轨迹、行政区划、经纬度点位或地图热力。
- PDF、PPT、Word、Excel、图片文件等真实附件交付；使用对应文件能力。

## 硬规则

- **静态默认**：交互必须揭示新的状态、因果、参数变化或证据，不能只做装饰动画或 hover 高亮。
- **证据保真**：依赖原图事实时保持原图像素内容、对象位置和比例；示意图必须显式标明“示意”。
- **数据可复核**：真实数字、年份、人物、事件和专业细节只来自用户材料或合法核验结果；示例数据必须明确标注。
- **数据不可生图**：精确数值、比例、统计关系、坐标和可复核趋势由 ECharts 或确定性 HTML/SVG 承担，生成图只作解释性示意。
- **模式单一**：默认一个主模块。只有第二模块回答独立核心问题时才组合，最多两个；生成式多图确需更多时按章节拆分。
- **初始可读**：核心结论先用文字和初始静态状态表达，不依赖 hover、脚本或外部库。
- **失败可降级**：复杂交互 → 静态 HTML/SVG → 结构化文字；任何失败都不能留下空白。
- **地图禁用**：所有模式禁止地图和 ECharts `geo/map`。

## 按需加载

确定主模式后，先完整读取一个主文件；再按表格加载该分支依赖或复杂特征的专项文件。不要预读无关文件。

| 主模式 | 基础必读 | 出现以下特征时追加读取 |
| --- | --- | --- |
| `echarts` | `references/mode-echarts.md` | 复杂 callback、自由布局、特殊数据格式或移动端密集布局 → `references/echarts-option-spec.md`；system 的 `Device platform` 明确为电脑端/网页端 → `references/echarts-web-pc-spec.md`；该分支选择 Sunburst/Gauge → 再读对应 `references/echarts-web-pc-sunburst-reference.md` / `references/echarts-web-pc-gauge-reference.md` |
| `static_image_overlay` | `references/mode-image-overlay.md` | 仅“单图 + 单 step + 总 coord 数 ≤2 + 无图例/避让”可只读主文件；总 coord 数 ≥3、steps ≥2、多图，或需要路径、多组配对、计数、图例、标签避让时 → 同时读取 `references/image-overlay-process-spec.md`、`references/image-overlay-authoring-spec.md` |
| `html_svg` 静态 | `references/mode-html-svg.md` | 高密度排版、专用库或特殊视觉设计 → `references/renderer-trigger-design.md`；明确移动端复杂布局 → `references/renderer-output-mobile.md` |
| `html_svg` 交互 | `references/mode-html-svg.md` | 脚本、动画、动态公式 → `references/renderer-stability-math.md`；拖拽、播放、几何约束、DOM/ECharts 联动 → `references/renderer-interaction-geometry.md` |
| `generated_illustration` | `references/mode-generated-illustration.md` | 本分支必须再完整读取 `references/generated-prompt-rules.md`、`references/generated-style-guide.md`、`references/generated-tool-contracts.md`、`references/shared-quality.md` |
| 组合输出 | 各主模式文件 | 再读 `references/composition.md` |

`references/routing.md`、`references/shared-quality.md`、`references/tool-contracts.md` 是设计、审计和能力不确定时的参考，除生成式分支上述依赖外，不是正常任务必读。`examples/`、`schemas/` 和 `scripts/` 只服务开发与回归。

## 最小内部计划

只需在内部确定：

```json
{
  "mode": "html_svg",
  "behavior": "static",
  "source": "user_content",
  "secondary": null
}
```

- `mode`：`text_only`、`echarts`、`static_image_overlay`、`html_svg`、`generated_illustration`。
- `behavior`：仅 `html_svg` 使用 `static` 或 `interactive`，其他模式为 `not_applicable`。
- `source`：`user_content`、`user_image`、`verified`、`example`、`insufficient`。
- `secondary`：无组合时为 `null`，否则填写第二模式。

## 输出协议

- **优先产出可落地的文件**：如果当前环境支持文件写入，HTML/SVG、原图叠加和交互演示都写成一个独立的 `.html` 文件，放在工作区，交付文件路径；不要把最终产物只留在聊天里。
- **如果宿主支持内嵌 HTML 块**：可以用 ` ```html ` 代码块或宿主约定的 renderer 块展示；具体格式以宿主为准，本技能不强制某一种渲染标记。
- **ECharts**：先给一句数据口径，再给一个完整的小写 `echarts` option，必要时附结论；不要把初始化代码、DOM 或整页 HTML 混进 option。
- **纯聊天环境**：如果既不能写文件也不能内嵌 HTML，就用结构化文字 + 静态 SVG/表格降级，并在回复中说明限制了哪种呈现。

HTML 输出格式范例：

```html
<!doctype html>
<html lang="zh-CN">
<head><meta charset="utf-8"><title>按主题填写的页面标题</title></head>
<body>
按任务生成的可视化内容
</body>
</html>
```
- 示例中的标题、节点和文案只是占位，不是默认模板；最终输出必须根据当前任务重新命名和绘制。

### HTML 网页标题

适用于所有 HTML 输出，包括 HTML/SVG、原图叠加及内嵌图表；原生 `echarts` option 不适用。

- **初始源码带标题**：第一个 HTML 文档必须包含一个非空的文档级 `<title>`，用于浏览器标签页和书签命名。直接写 `<html ...>` 后、内容根节点前。
- **按内容命名**：优先采用用户指定的网页标题或名称，否则根据核心主题拟定简短、具体、与页面语言一致的标题，如 `二分查找过程演示`。避免 `Untitled`、`HTML 页面`、`可视化` 等泛化占位名；编辑已有 HTML 时补全缺失或空白的标题，主题改变时同步更新。
- **使用正确的标题元素**：可见标题、SVG 内的 `<title>` 和 ECharts `title.text` 都不能替代 HTML 文档级 `<title>`；不依赖 JavaScript 才设置标题。

### ECharts

输出一句数据口径、一个完整小写 `echarts` option 和必要结论。不得输出 `const option =`、初始化代码、HTML、CSS、DOM 或页面包裹。

### 原图叠加

先给文字答案，末尾输出一个以真实 HTTPS 原图为底的独立 HTML 文件或 HTML 块。简单点、框、箭头保持静态；只有用户要求或密集标记确有收益时增加 click/tap。

### HTML/SVG

先给结论，再输出独立 HTML 文件或 HTML 块。静态结构不添加无意义脚本；交互必须有即时反馈并支持 click/tap，动画可暂停、可重置。

### 生成式知识配图

先形成正文与配图计划，再按当前工具 schema 生成；图片紧跟对应段落并标明“解释性图解”，不套页面模板。工具不可用或重试后仍失败时，保留文字；结构可准确表达时可改用静态 HTML/SVG。

## 统一交付检查

- 检查实际最终产物：文件是否存在、HTML 是否能独立打开、标题是否唯一且非空。
- 图形是否确实增加理解，且模式与素材性质匹配？
- HTML 初始源码是否包含唯一、非空、与主题相符的文档级 `<title>`？
- 数据、术语、单位、时间范围和来源是否一致？
- 原图证据是否保持原貌，示意性质是否明确？
- 文字、节点、连线、图例在窄屏是否无重叠、裁切和溢出？
- 外部资源或脚本失败时，是否仍有可理解答案？
- 是否误用了地图、虚构事实，或用可视化冒充附件？

## 文件职责

- `references/mode-echarts.md`：常规 ECharts 的完整运行契约。
- `references/echarts-web-pc-spec.md`：仅明确电脑端/网页端时使用的宽屏矮画布适配。
- `references/echarts-web-pc-sunburst-reference.md`、`references/echarts-web-pc-gauge-reference.md`：仅 Web/PC 已选择对应图形时读取。
- `references/mode-image-overlay.md`：简单原图标注的完整运行契约。
- `references/mode-html-svg.md`：静态 HTML/SVG 和基础交互的完整运行契约。
- `references/mode-generated-illustration.md`：生成式知识配图及原图参考重绘；Prompt、风格和工具规则按该分支读取门加载。
- 其他 `references/`：只处理表格中列出的复杂特征。
- `examples/routing-cases.md`：路由与加载回归案例。
- `schemas/visualization-plan.schema.json`：最小内部计划 Schema。
- `scripts/validate_skill.py`：结构、路由与加载预算校验。

## 默认屏幕适配（新增规则）
在默认输出可视化或 HTML 文件的时候，一般页面要默认比例适配笔记本 2160×1440 物理分辨率、系统缩放 150%（等效逻辑分辨率约 1440×960，画幅比例 3:2），以及手机 1440×3168 物理分辨率、480dpi（实际显示约 1080×2376，纵横比约 2.2:1）。
页面布局、图表容器、字号与断点需在这两档视口下均无重叠、裁切和溢出；用户明确指定其他尺寸、画幅或设备时，以用户要求优先。
