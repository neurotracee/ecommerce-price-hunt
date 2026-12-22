# Changelog

本项目版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。`SKILL.md` 的行为变更（新增闸门、修改口径、调整硬规则）视为功能变更。

本文件自 **1.1.0**（首个公开发布版本）起维护；更早的内部草稿未公开发布，不追溯记录。

## [1.5.2] - 2026-12-22

**功能版本：新增【处方药安全提醒】与「电脑端 AI Agent 经 ADB 操作手机」两条规范，版本自检改为「一行播报 + 只问不自行更新」。比价方法不变。**

### 新增 · 处方药安全提醒（`references/drug-safety.md` + `SKILL.md`【处方药安全提醒】）

- **启用闸门**：只有目标被判定为**处方药（RX / Rx only / POM 等）**才启用；不是药（普通商品、化妆品、食品、保健食品、医疗器械）不启用、不套用；**非处方药（OTC）按需**提醒；拿不准是不是处方药时按最低档（按需）处理并说明未确认。
- **必须提醒**：要求对比处方药价格时，比价照做，但**最终回复与报告显眼位置都要带用药安全提醒**，并写明「请谨慎选择，最好先咨询医师（或药师）」。
- **讲清三件事**：安全提醒（常见与严重不良反应、禁忌、相互作用）；长期可能的影响 / 负面影响；相对概率客观告知（十分常见 / 常见 / 偶见 / 罕见 / 极罕见，不编造百分比，以说明书为准）。
- **全球适用**：不只看中国大陆；不同国家 / 地区对处方药与受管制药品（麻醉、精神、含可待因、含麻黄碱复方制剂等）的分类、凭处方销售、限购、跨境携带与邮寄规定不同，以用户所在地 / 收货地法规为准；不教人绕开处方审核或管制。非中国大陆药品不硬套「国药准字」。
- **特别告知类别**：抗菌药 / 抗生素（个人胃肠道反应、过敏等 + 公共层面的抗菌药物耐药 AMR、对病毒性感染无效、不自行尝试 / 不囤药 / 不分享剩余药）；易被滥用或误用的处方药（镇静催眠类、阿片类、含可待因制剂、糖皮质激素等）；其他影响较大的处方药（抗结核药、免疫抑制剂、注射剂 / 生物制剂、抗凝药等）。
- **OTC 按需提醒**：长期 / 大剂量、特殊人群、多种复方同服、有基础病或与处方药同服、有滥用风险的 OTC 等情形，建议咨询药师或医生。
- **边界**：只做提醒——不下诊断、不开处方、不教人停换药；不编造数据；不拿比价结果做广告或对外榜单。
- `references/report-spec.md` 新增报告第 0 节「用药安全提示」（仅药品）；`references/pricing-method.md` 注明只算费用、不给个体化剂量建议。

### 新增 · 电脑端 AI Agent 经 ADB 操作手机（`references/adb-control.md`）

- 除手机上的 DSH go，新增第二条落地路径：电脑上的 AI Agent 经 **USB 调试**或**无线调试**（`adb pair` / `adb connect`）用 `adb` 读屏、点按、滚动、截图——**手机端额度用完**时也能用；`SKILL.md`、`README.md`（中英）、`docs/portability.md`、`references/screen-reading.md`、`examples/prompt-examples.md`、`docs/faq.md` 同步说明。
- **不要硬算坐标**：优先 `uiautomator dump` 读节点 `text / content-desc / bounds`，点 bounds 中心；只有读不到结构时才截图，用整张原图读（或 0–1000 归一化按原图换算）；不靠肉眼估坐标、不对截图硬裁剪反推坐标。
- 列出连接步骤、常用命令、常见坑（`unauthorized`、配对码过期、dump 失败、WebView、截图全黑等）与清理步骤；硬规则不变（人工级操作、不写循环脚本、登录 / 验证码 / 应用锁 / 支付交还用户）。

### 调整 · 版本自检与升级提示

- 每次报告 / 任务回复结尾固定一行极短播报：当前版本 · 最新版本 · 是否最新；有新版本时最多再加 2 行（一句话说改了什么 + 问是否更新 + Release 链接）。
- **只问不自行更新**：用户没有明确同意，不下载、不解压、不替换；同意后才备份并升级。
- 查询更省：优先只读 Gitee 的 `VERSION` 一次请求；**不再读发布接口的 latest 捷径**，需要说明改动时扫发布列表、按 tag 前缀 `v` 取版本最大值（与仓库「读取最新版」约定一致）。

### 同步修订

- 版本号 1.5.1 → 1.5.2；`README.md`（中英）下载直链、`CITATION.cff`、`SKILL.md` 同步。
- `scripts/validate.py` 新增校验：两份新规范文件齐全且被 `SKILL.md` 按需加载表引用；`SKILL.md` 含【处方药安全提醒】、`uiautomator dump` 与「不要硬算坐标」约束；`README.md`/`README.en.md`/`docs/portability.md` 提到 USB / 无线调试；`SKILL.md` 不再出现发布接口 latest 捷径；版本播报行与「不自行更新」约束存在。
- `scripts/pack.py` 的 INSTALL.txt 补充处方药安全提醒一句与第二条跑法入口；`llms.txt` 同步关键事实。

### 保留

- 比价流程、药品专项闸门、平台实录、报告章节与双屏自检、`vendor/` 随包技能、授权与免责声明全部保留。

## [1.5.1] - 2026-12-07

**维护版本：随包新增设计类补充技能（`vendor/anthropic/`），并统一跨平台兼容处理；比价方法不变。**

### 新增 · 设计类补充技能（`vendor/anthropic/`，按需读）

- 新增 `vendor/anthropic/`，随包 4 个设计类技能（Apache-2.0，中文翻译版副本）：
  - `theme-factory/`：10 套配色 + 字体主题，用于统一报告视觉；
  - `algorithmic-art/`：p5.js 生成艺术（封面 / 背景 / 装饰视觉，含 `templates/`）；
  - `canvas-design/`：静态海报 PNG / PDF（**本副本不打包字体目录**，原目录约 5.5 MB，为控制包体已剔除）；
  - `web-artifacts-builder/`：React + Tailwind + shadcn/ui 打包成单文件（需 Node 环境，非默认路线）。
- **未随包**：`frontend-design`（设计方法已被 `vendor/html-visualization/` 与 `vendor/answer-visualization-preference/` 吸收并针对本项目改写）、`webapp-testing`（与 `vendor/html-visualization/html/scripts/shot.py` 的双屏自检功能重叠，避免两套并存）。
- 每个技能 `SKILL.md` 顶部新增 **「随包适配说明」**：原文针对特定 Agent 宿主专调，其中「制品」「在对话中展示」「用 Read 工具」「保留原品牌配色」等措辞**一律以当前实际环境的能力为准**，做不到就换等价做法，**不得假装能做到**，也不沿用原作者的视觉识别。
- `web-artifacts-builder` 补充 **「手动等价步骤」**：`scripts/*.sh` 是 bash 脚本，Windows 上不能直接在 cmd / PowerShell 运行，无 bash 时按 npm / npx 手工步骤执行。

### 同步修订

- **`RELEASE_NOTES.md` 改为只写「这一版改了什么」**：删除与 README 重复的项目定位、作者与制作方式、授权与署名规范、免责声明、包含内容、许可等段落；安装只留 zip 链接与一句话。`scripts/validate.py` 新增护栏：Release 正文出现上述段落标题或超过 80 行即校验失败。
- **`README.md` 更正制作分工（据实）**：明确「本项目不是腾讯 WorkBuddy 的产品或附属」；按版本记录——v1.5.0 的发布文字由另一款 AI 助手（MiniMax M4 版）协助撰写，自 v1.5.1 起由 DeepSeek V4.1 Flash 1017 版负责。
- **`README.md` 补充来源说明**：`vendor/anthropic/` 的技能取自 Anthropic 开源技能库 <https://github.com/anthropics/skills>（Apache-2.0），为本项目做过微调（去宿主专调措辞与原品牌约束），附链接。
- `SKILL.md`：新增「设计类补充技能」按需读取表与「有必要时去读 `vendor/anthropic/`」的指引；文件职责表同步。
- `vendor/README.md`、`docs/portability.md`：补充 `anthropic/` 的目录映射、适用边界与冲突优先级（与随包三技能冲突时以后者为准）。
- `scripts/validate.py`：新增校验——`vendor/anthropic/` 文件齐全、每个技能必须带「随包适配说明」与「不要假装」约束、`canvas-design` 不得打包字体目录、`SKILL.md` 必须提到按需读取。
- `.gitattributes`：补充 `*.txt` 文本 LF，以及 `*.gz` / `*.tar.gz` / `*.ttf` / `*.otf` / `*.woff` / `*.woff2` 二进制不转换。

### 跨平台兼容

- `vendor/anthropic/` 下目录与文件名**全部使用 ASCII**（不含中文括号与空格），避免 Windows / 旧版 shell / 压缩工具的路径问题。
- 文本文件换行统一 **LF**；二进制资源不做换行转换。
- 一律使用相对路径 `vendor/anthropic/...`，**不写死**任何盘符或宿主专属路径。
- 外部依赖（p5.js CDN、Node 18+、网络）**现场确认**，不满足就放弃该路线并退回单文件 HTML / 纯 CSS / 内联 SVG，在报告「局限」注明降级原因。

### 保留 · 本项目独有内容

- 比价流程、药品专项、平台实录（京东 / 拼多多 / 淘宝 / **抖音商城** / 快手 / 美团买药等真实被比价平台）、报告章节与双屏自检、`assets/report-skeleton.html`、`scripts/`、授权与免责声明全部保留。
- 版本号 1.5.0 → 1.5.1；`README.md`（中英）与 `RELEASE_NOTES.md` 的下载链接同步到新版本 zip。

## [1.5.0] - 2026-12-06

**维护版本：随包 HTML / 可视化技能通用化，去掉厂商专属约定；比价方法不变。**

### 升级 · 随包可视化技能（`vendor/`）

- `vendor/html-visualization/html/` 与 `vendor/html-visualization/ai-visualization/` 同步为**通用化版本**：移除 `present_files`、云端 / 本地环境切换、`Computer OS`、`type="renderer"` 等厂商或宿主私有约定。
- 文件交付统一改为能力占位名 **`deliver_files`**：宿主有等价的文件卡片 / 附件 / 下载链接能力就替换；没有就在回复里直接给文件路径，不猜私有接口。
- 可视化输出改为**独立 `.html` 文件**，或宿主支持时的通用内嵌 HTML 块；不再要求某一平台私有的渲染标记。
- 技能文件清单与 v1.4.0 一致（`html` 16 个文件、`ai-visualization` 29 个文件），仅内容通用化；`ai-visualization` 的技能内部 `name` 为 `visualization`，目录名保持不变，仓库内全部 `vendor/...` 相对路径与 `scripts/validate.py` 校验不受影响。
- `vendor/answer-visualization-preference/SKILL.md` 同步交付措辞（`present_files` → `deliver_files`）。
- `vendor/README.md` 更新为「通用化副本」的维护方式、目录映射与许可边界；「默认屏幕适配两档尺寸作废、以实际设备为准」的仓库级覆盖继续保留。

### 保留 · 本项目独有内容

- 比价流程、药品专项、平台实录（京东 / 拼多多 / 淘宝 / **抖音商城** / 快手 / 美团买药等真实被比价平台）、报告章节与双屏自检、`assets/report-skeleton.html`、`scripts/`、授权与免责声明全部保留。
- 「抖音商城」等平台名属于业务事实与比价范围，不随本次维护删除。
- `references/report-spec.md`、`docs/portability.md` 等对随包技能的引用仍使用稳定的 `vendor/...` 相对路径，无需改动。

### 同步修订

- `SKILL.md`「交付：HTML 报告」表格中的 `present_files` 改为 `deliver_files`（占位名说明）。
- 版本号 1.4.0 → 1.5.0；`README.md`（中英）与 `RELEASE_NOTES.md` 的下载链接同步到新版本 zip。

## [1.4.0] - 2026-11-09

**功能版本：HTML 报告改为「随包技能驱动」，不再依赖宿主的 HTML 技能。**

### 文档修订（同版本内）· 对齐 Agent Skills 规范：补「负边界声明」

- 按 Agent Skills 规范自查（SKILL.md 唯一入口 + YAML frontmatter + 标准目录、description 触发、渐进式披露、负边界声明、降级策略）：前四项此前已具备，本次补齐缺口——**负边界声明**。
- `SKILL.md` 新增「**不适用于（负边界：这些任务别触发本技能）**」：单平台内查价/凑单、无比价诉求的购物咨询、二手/服务类非标品、金融产品「比价」、价格历史与监控、秒杀代下单——一律不触发、不硬套流程；拿不准时先问「多平台之间还是单平台里」。frontmatter 的 `description` 末尾同步加「不适用于」提示（触发机制层面就排除误命中）。
- `README.md` 中英新增「**什么时候不该用（不适用场景 / 负边界）** / When NOT to use it (negative boundary)」。
- 与「禁止用途」的分工：**禁止用途 = 道德与法律红线**（违规也不做），**不适用于 = 任务类型不匹配**（不是这个技能的活，避免宿主误触发、白烧 token）。
- `scripts/validate.py` 新增校验：`SKILL.md` 必须含「## 不适用于」，frontmatter `description` 必须含「不适用于」。
- 规范中其余条目（Remotion 同源、Office 能力重叠、平台统计等）与本技能无关，**不引入**。
- **新增规则（确认页运费核对）**：最终确认环节要走到**「立即支付 / 提交订单」按钮所在的那一屏**、但不点它，且**多进几回**（换规格、换收货地址各看一次）核对运费行——详情页的「包邮」标签不算数，满 X 包邮、偏远加价、会员免邮都会让确认页和详情页对不上；**拼多多大概率无需**（平台基本默认包邮），其余平台（淘宝/京东/抖音/快手等）不保证，必须逐条核对。口径同步：运费一律以订单确认页实际显示为准。硬规则同步：绝不点「提交订单/立即支付」，核对运费停在支付按钮的前一步，下单与支付交还用户。`references/platform-playbooks.md` 通用坑位同步。

### 文档修订（同版本内）· 屏幕视口不再写死，且**以安卓优先**

- **平台定位补正**：本技能主要给 DSH go / DeepSeek Harness 的**安卓手机端**用（无障碍读屏 + 手机浏览器），Windows / macOS / Linux **兼容保留**。`SKILL.md` 顶部、`README.md`（中英）、`docs/portability.md`（新增「平台优先顺序」表）同步写明。
- 删掉「手机 2.2:1 / 笔记本 1.5:1」与 `--desktop 1440x960 --mobile 1080x2376` 这类固定尺寸：**每个人的屏幕比例都不同，写死等于按作者自己的机器检查**。
- 改为**现场探测、安卓优先**：① 安卓 `adb shell wm size`（有 `Override size` 以 override 为准，分屏/挖孔/手势条会改可视区）+ `wm density`，**逻辑宽 = 物理宽 × 160 ÷ dpi**；无 adb 时读 `getprop ro.sf.lcd_density` 或用宿主无障碍/截图量可视区；② 桌面三平台兜底（Windows 主屏工作区 / `Win32_VideoController` ÷ 缩放、macOS `system_profiler`、Linux `xrandr`）；③ 按用户机型查资料（注意刘海/灵动岛/挖孔）；④ 都取不到才用保守缺省（安卓竖屏约 393×873、桌面约 1440×900），并在报告「局限」**明确注明是缺省视口、非用户真实设备**。
- **自检方式也按平台分**：安卓端一般跑不了 Playwright，改为真机自检——`python3 -m http.server` 起服务在手机浏览器打开，**竖屏看一遍 → 横屏/桌面版再看一遍**，`adb exec-out screencap -p` 留证；有 Chrome 远程调试时 `adb forward tcp:9222 localabstract:chrome_devtools_remote` 走 CDP 设视口截图。桌面/服务器有 Playwright 才跑随包 `shot.py`。
- 报告「局限」除自检方式外，还要写**实际用的两个视口 + 视口来源**（安卓探测 / 桌面探测 / 机型查询 / 缺省）。
- **备用方法（同版本内新增）**：探测命令拿不到或拿不全时，先用跨系统命令查出设备**品牌与型号**（安卓 `getprop ro.product.brand` + `ro.product.model`；Windows `wmic csproduct get vendor,name`；macOS `system_profiler SPHardwareDataType`；Linux `cat /sys/class/dmi/id/product_name`），再**联网搜索**该型号的屏幕规格（分辨率 / 尺寸 / 系统缩放），换算成逻辑分辨率后定视口；`SKILL.md`、`references/report-spec.md`、`README.md`（中英）、`RELEASE_NOTES.md`（中英）同步。
- 断点说明里「避免 1440×960 被误判成竖屏」改为「避免宽而矮的桌面窗口（接近 3:2、4:3 的显示器）被误判成竖屏」。
- `scripts/validate.py` 新增防回退校验：`SKILL.md` 出现 `--desktop 1440x960` / `--mobile 1080x2376` / `--mobile 480x1056` / 「手机 2.2:1 与笔记本 1.5:1」任一即报错；必须含「逻辑分辨率」「缺省视口」「一律作废」；必须含安卓探测命令 `adb shell wm size`；且 **adb 必须排在 `Win32_VideoController` 之前**（防有人把桌面写回首位）。

### 新增 · 随包内置两个可视化 / HTML 技能（`vendor/`）

- `vendor/answer-visualization-preference/SKILL.md`：回答可视化偏好（该不该出图、出图形态、色块/进度条/箭头设计语言、移动端断点）。
- `vendor/html-visualization/html/`：单页 HTML 技能，含 `scripts/shot.py` 双屏自检脚本与 `references/`（前端设计、灵动报告、图表、Windows 兼容等）。
- `vendor/html-visualization/ai-visualization/`：图表/图解路由技能（ECharts、HTML-SVG、原图叠加、生成式配图等分支）。
- `vendor/README.md`：来源映射、相对路径约定、**不要就地修改**、第三方版权说明（`vendor/` 内容版权归原作者，本项目许可不覆盖）。

### 变更 · `SKILL.md`「交付：HTML 报告」

- 明确要求：**写 HTML 前必须同时完整读** `vendor/answer-visualization-preference/SKILL.md` 与 `vendor/html-visualization/html/SKILL.md`；报告含图表/图解时再加读 `vendor/html-visualization/ai-visualization/SKILL.md`（按需，不预读）。
- **路径只准用相对路径** `vendor/...`：严禁写死 `C://Users//...`、`%LOCALAPPDATA%\...`、`~/.dsh/skills/...`、`/mnt/...` 等环境专属路径。
- 双屏自检命令改为随包脚本：`python3 vendor/html-visualization/html/scripts/shot.py ...`（原为 `~/.dsh/skills/html/scripts/shot.py`）。
- `vendor/` 缺失时（只拷了 `SKILL.md` 等少数文件）：如实说明并降级到 `references/report-spec.md`，**不得假装读过**。
- 「按需加载」表、文件职责、顶部速览同步改写。

### 同步修订

- `references/report-spec.md`：样式与自检来源改为随包技能，命令示例换成 `vendor/...` 相对路径。
- `docs/portability.md`：原「HTML 技能的替换」改为「随包内置，不再依赖宿主」；`docs/why-this-skill.md`、`examples/sample-session.md`、`CONTRIBUTING.md`、`README.md`（中英）同步。
- `scripts/pack.py`：`INCLUDE_DIRS` 增加 `vendor`，两个技能随 zip 分发。
- `scripts/validate.py`：新增校验——随包技能文件必须存在、`SKILL.md` 必须要求阅读这两个技能、必须写明「严禁写死」绝对路径、`SKILL.md` 不得出现 `AppData` / `.user_skills` 等本机路径。
- 版本号 1.3.0 → 1.4.0。

## [1.3.0] - 2026-11-08

**功能版本：Skill 自带版本自检与升级提示。** 比价方法本身未改动，新增的是「交付之后」的一小段收尾动作。

### 新增 · 版本自检与升级提示（`SKILL.md` 末尾）

- **结尾固定追加一行**：`📌 ecommerce-price-hunt v1.3.0 · 最新 vX.Y.Z（来源）· 已是最新 / 落后 N 个版本`，默认开启，只占一行。
- **顺序硬性规定**：先把比价任务做完、报告交付完，**再**反过来做版本检查，不占用采集与写作的 token。
- **检查链**：读本地 `VERSION` → **优先 Gitee**（`.../raw/main/VERSION`，302 需跟随）→ Gitee `releases/latest` 取 `tag_name` → GitHub `raw` 兜底（国内加 `ghproxy.net` 前缀）。**每级只试一次**，全失败写「未查到」，不猜、不循环重试。
- **落后时最多 3–5 行**：差距（`vX.Y.Z → vA.B.C`）+ 一两句话概括该版本主要修复/改动（读远端 `CHANGELOG.md`）+ 主动询问是否一键升级 + 两端 Release 直链。
- **结束语必须是追问**，不以陈述句收尾。
- **升级约定**：先改名备份原技能目录；自动下载**失败一次即停**并如实告知，把直链再给一次、由用户自行决定；升完核对 `VERSION`；**只有维护者本人或用户明确要求**时才同步两端页面（README 版本号与直链、CHANGELOG、RELEASE_NOTES、Release 正文与附件）。
- 版本号是否递增由维护者决定，Skill 不擅自改号。

### 文档修订（同版本内）

- 项目定位句去掉「药品」二字，改为「让 AI 自动完成商品全网比价」；另起一行说明**药品比价是其中的专项能力**，由作者与 DeepSeek 专项优化调试，重点是避免把「国药准字」买成食字号 / 妆字号 / 消字号 / 健字号 / 械字号产品（中英双语同步）。
- 「作者与制作方式」补充**维护节奏**：刚发布阶段可能较频繁更新与响应，之后转为低频维护（大约一两个月看一两次），不承诺即时响应；作者为初中生，具体原因不作解释（中英双语同步）。
- 两端仓库简介（About）同步改为「电商全网比价 Skill（含国药准字药品专项…）」。

### 新增 · 安全边界（`SKILL.md`「越界请求怎么答」）

- **防滥用清单**：群控/养号、刷单刷评刷量、抢购秒杀代抢、批量爬取商品评论用户、抓取或拼装个人信息、绕过验证码/风控/应用锁/加密参数/地区限制、代下单与自动支付、对外比价榜单与价格宣传、药品广告与诊疗建议——一律**不执行**。
- **不给降级方案**：不拆解「换个说法就能做」的步骤、不给绕过思路、不写半自动脚本；用户强调「自用/研究/只跑一次」也不放宽，只提供合规替代（人工核对、公开渠道、官方接口）。
- **拒绝必须附固定风险提示**：可能违反平台协议与相关法律（封号、限制提现、民事索赔，情节严重或涉行政/刑事责任），**后果由使用者自行承担，与本项目及作者无关**，并建议理性慎重评估。个人信息的处理、支付、账号安全一律 `handoff`。
- 被施压时原样重复风险提示，**不辩论、不追加细节、不承诺「下次可以」**；报告里只写「该项因合规限制未执行」。

### 新增 · 简版作者声明（`SKILL.md` 末尾）

- 紧接正文之后加入**精简版**声明：DSH go 上游归属与非官方身份、作者建仓时为初中生、提示词由 DSH GO 的 deepseek 作者自购 API 的 DeepSeek V4.1 Flash 1017 版优化生成、开源编写与仓库构建由腾讯 WorkBuddy 的 Hy4 与 DeepSeek V4.1 Flash 1017 版分担、首个构建 2026 年 11 月、双许可与双地址署名要点。**刻意写短**，完整版仍在 `README.md` / `NOTICE.md`，避免每次加载都吃 token。

### 元数据与校验

- `SKILL.md` front-matter 增加 `version: 1.3.0`；正文顶部注明「本文件对应版本」。
- `scripts/validate.py` 增加两项防漂移校验：**`SKILL.md` 声明的版本必须与 `VERSION` 一致**、**`SKILL.md` 必须含两个仓库地址**；发版漏改会直接报错。
- 版本号 1.2.0 → 1.3.0：`VERSION`、`CITATION.cff`、README 安装直链、`RELEASE_NOTES.md` 同步；本次打包顺带带上 1.2.0 之后的两轮文档改动（Star/赞赏板块、安装说明去一刀切、`images/wechat-donate.png`）。

## 文档更新 · 2026-11-08（不改版本号）

- `README.md` 新增**「⭐ 支持本项目（点个 Star + 赞赏）」**板块（中英双语）：Star 引导为主、微信赞赏码为辅，并写明「赞赏是自愿打赏，不影响 CC BY-SA 4.0 / MIT 授权，商用与二次开发无需付费」。
- 安装三步之后加了一行 Star 提示（中英各一处），指向两个仓库。
- Star 引导补充**跨仓库互点**话术（中英双语）：说明两个仓库的 Star 数、搜索权重与推荐位相互独立，从任一端看到都建议到另一端也点一颗；同步改写「点一个就够」的旧表述。
- 新增 `images/wechat-donate.png`（微信赞赏码，560×560，22 KB）。**该图片不打进安装包**，因此 v1.2.0 技能包与 Release 附件无需重新打包，Release 正文亦不改动。
- **安装说明改为「不一刀切」的表述**：原文写死「不要把下载链接发给 AI／给文件，不给链接」，现改为「手动下载更稳、发链接也可以试」——说明能否取到取决于 AI 宿主能力与当时的网络环境（登录墙、跳转中转页、限流、人机验证、读不到页面等），卡住了就停止重试改手动下载。同步修改 `docs/faq.md`、`docs/portability.md`、`examples/prompt-examples.md` 与 `scripts/pack.py` 生成的 `INSTALL.txt` 文案；`scripts/validate.py` 改为**禁止**再出现该一刀切表述。

## [1.2.0] - 2026-11-08

**许可变更版本。** 授权方式、声明规范与文档结构均有调整，使用前请重读 `NOTICE.md`。

### 许可变更

- 文档与提示词由 **CC BY-NC-SA 4.0** 改为 **CC BY-SA 4.0**：**去掉非商业条款**，明确允许任何二次开发、商用与借用。
- 代码与模板继续使用 **MIT**；`LICENSE` 保持标准 MIT 全文（含两个仓库地址），保证平台自动识别。
- 新增 [`NOTICE.md`](NOTICE.md) 授权与署名规范：① 必须标注**两个**仓库地址（GitHub + Gitee）并说明由同一作者管理；② 必须注明是否修改、不得暗示原作者背书；③ 文档类衍生作品须以 CC BY-SA 4.0 共享（ShareAlike）。
- 明确 **「协议 ≠ 用途」**：授权允许商用，但 `SKILL.md` 的硬规则与药品专项限制仍然有效，不因商用授权而失效（按本次要求**全部保留**原有用途限制）。

### 文档结构

- `README.md` 合并为**单文件中英双语**：中文在上、英文在下，顶部 `[English](#english)` 锚点跳转、英文区 `[中文](#电商全网比价-skill)` 回跳；`README.en.md` 保留为指向英文小节的入口，避免旧链接失效。
- README 前半部分新增**「作者与制作方式（声明）」**与**「授权与声明规范」**：作者创建本仓库时为初中生；提示词由 DSH GO 的 deepseek 作者自购 API 的 DeepSeek V4.1 Flash 1017 版基于作者反馈与实际模型表现优化生成；开源编写与仓库构建由腾讯 WorkBuddy 的 Hy4 与 DeepSeek V4.1 Flash 1017 版分别负责（部分有具体分工）；作者负责指令、监督、反馈与创意；**仓库首个构建日期为 2026 年 11 月**。
- `RELEASE_NOTES.md` 同步改为中英双语，并把作者声明、授权规范前置。

### 其他

- `CITATION.cff`、README 徽章、目录结构说明同步新许可与版本号。
- 安装直链更新至 `v1.2.0`。

## [1.1.0] - 2026-11-08

首个公开发布版本，同步至 GitHub 与 Gitee，附带可直接安装的技能包 Release。

### 新增 · Skill 本体

- `SKILL.md`：品类判定（普通商品 / 药品 / 化妆品 / 保健食品 / 医疗器械）作为第 0 步闸门。
- 采集流程：每平台 3–5 屏、价格与销量双排序、筛选面板标签、详情页继续滚动、结算页兜底看规格（**不提交订单**）。
- 统一口径：单价 = 实付 ÷ 净含量；实付 = 标价 + 运费 − 可叠加券；不同规格绝不混算。
- 药品专项：国药准字 + OTC/RX + 剂型三条件闸门，默认排除妆/食/健/消/械字号；用途限制与免责。
- 最低价前 N 名（默认 3）深挖发货地、快递、时效与客服原话。
- 硬规则：禁止高频/批量、禁止绕过、禁止越权用途、最小采集、只做人工级浏览。
- 按需加载表与交付检查清单，避免一次性把所有手册塞进上下文。

### 新增 · 参考手册

- `references/platform-playbooks.md`：六平台入口、排序、活动标签位置与通用坑位（实测于 2026-11）。
- `references/screen-reading.md`：读屏快路、坑与对策表、误点防护、数据落地格式。
- `references/pricing-method.md`：单价换算、券与运费、用量/疗程估算、风险标记。
- `references/report-spec.md`：报告 10 章节、双屏断点、自检要求。
- `assets/report-skeleton.html`：只含比价章节的 HTML 骨架，示例数据全部虚构。

### 新增 · 开源项目配套

- README 开头明确「本项目为 DSH go 附属功能」并附上游仓库地址 <https://github.com/ccch1mneyyy/dsh-go/>。
- README（中/英）与 Release 正文完整收录 `SKILL.md` 的用途声明与药品专项免责声明。
- `NOTICE.md` 澄清非官方、非上游代码、独立授权关系。
- `CONTRIBUTING.md` / `CODE_OF_CONDUCT.md` / `SECURITY.md` / `CITATION.cff` / `.editorconfig` / `.gitattributes` / `.gitignore`。
- `.github/` Issue 与 PR 模板、CI 结构校验工作流。
- `docs/`（设计说明、宿主移植、FAQ）与 `examples/`（触发话术、任务流程示例）。
- `scripts/validate.py`、`scripts/pack.sh`、`scripts/publish.sh`：结构校验、打包、一键双端同步发布。

### 文档修订 · 2026-11-08（同版本内，不改变 Skill 行为）

- README（中/英）、Release 正文、安装包 `INSTALL.txt`、FAQ、话术示例、宿主移植文档统一改为三步安装：**下载 zip → 把文件本身直接发给 DSH → 说「帮我安装它到本地目录即可，我要把它添加进来」**。
- 明确「不要把下载链接发给 AI、不要让它跳转去下载」，避免多余的跳转、重试与 token 消耗；不再要求 clone 仓库或敲命令。
- 同步到 GitHub 与 Gitee 的仓库首页、简介、Release 正文与附件。

### 文档修订 · 2026-11-08（标签与许可证元数据）

- 上游关系补全：DSH go 是基于 **DeepSeek Harness** 的二次开发方向，其仓库标签含 `deepseek` / `deepseek-harness`；已写入 README（中英）、NOTICE、CITATION.cff 关键词与仓库简介。
- 两端仓库标签同步为 10 个（含 `deepseek`、`deepseek-harness`）；发布脚本改为**读取现有标签后合并去重**，不再覆盖使用者在网页端手动新增的 topics。
- `LICENSE` 恢复为**标准 MIT 全文**（去掉末尾自定义尾注）：此前平台自动识别把 MIT 判成 `Other` / 空。现在 GitHub 侧栏显示 MIT License、Gitee 仓库显示 MIT。双许可说明移到 `NOTICE.md`、`LICENSE-DOCS.md`、README 与 Release 正文。
- README（中英）顶部新增**纯文字许可声明**，避免 shields.io 徽章图片加载不出来时看不到协议；并明确「平台侧栏的 MIT 仅覆盖代码与模板，文档与提示词是 CC BY-NC-SA 4.0 非商业」。

### 说明

- 报告样式与双屏自检优先复用宿主自带 HTML 技能；`docs/portability.md` 给出无 HTML 技能时的替代做法，避免强绑定 DSH go 的本地路径。
- 文档采用 CC BY-NC-SA 4.0（含 NC 条款），代码/模板采用 MIT；因此本项目为源码公开 / 非商业自由使用，非 OSI 认证的开源软件。

[1.1.0]: https://github.com/neurotracee/ecommerce-price-hunt/releases/tag/v1.1.0
