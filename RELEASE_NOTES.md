# v1.5.2 · ecommerce-price-hunt

**中文** | [English](#english)

> 本页只写这一版改了什么。安装、授权、作者与制作方式、免责声明一律见 [README.md](README.md)，不在这里重复。

北京时间 2026-12-22 发布

## 更新与修复

- **新增【处方药安全提醒】**（`references/drug-safety.md`）：目标为**处方药**时，比价照做，但最终回复与报告显眼位置必带用药安全提醒——安全风险、长期可能影响、相对概率（常见 / 罕见等客观表述），并建议「谨慎选择，最好先咨询医师或药师」。
  - **全球适用**：不只看中国大陆，按用户所在地 / 收货地的处方药与管制规定说话（麻醉药品、精神药品、含可待因或含麻黄碱复方制剂等）；跨境购药、邮寄提示可能受海关与当地法规限制。
  - **特别告知**：抗菌药 / 抗生素要讲个人胃肠道反应等，也要讲公共层面的**抗菌药物耐药（AMR）**、对病毒性感染无效；易滥用或误用的处方药（镇静催眠类、阿片类、含可待因制剂、激素类等）与其他影响较大的处方药单独提示。
  - **非处方药（OTC）按需**提醒并建议咨询药师或医生；**不是药就不套用**。
- **新增电脑端 AI Agent 经 ADB 操作手机**（`references/adb-control.md`）：手机端额度用完时，可在电脑上下载 zip 交给能执行命令的 AI Agent，经 **USB 调试**或**无线调试**（`adb pair` / `adb connect`）操作同一部手机。**要求 Agent 不要硬算坐标**：优先 `uiautomator dump` 读节点 bounds 再点，只有读不到结构时才截图、用整张原图读；不靠肉眼估坐标，不对截图硬裁剪反推坐标。
- **版本自检调整**：每次报告 / 任务回复结尾固定一行极短播报（当前版本 · 最新版本 · 是否最新）；有新版本时最多再加 2 行——一句话说改了什么、问你是否更新并附 Release 链接。**只问不自行更新**；检查改为一次请求读 `VERSION`，不再用发布接口的 latest 捷径。
- **校验加固**：`scripts/validate.py` 新增两份规范文件、处方药提醒、ADB 约束、版本播报等检查；`README.md`（中英）、`docs/portability.md`、`docs/faq.md`、`examples/prompt-examples.md`、`llms.txt` 同步更新。
- 比价流程、药品专项闸门、平台实录、报告章节与双屏自检**均未改动**。

安装：下载 `ecommerce-price-hunt-v1.5.2.zip`，发给 AI，说「帮我安装它到本地目录即可，我要把它添加进来」。

- GitHub：<https://github.com/neurotracee/ecommerce-price-hunt/releases/download/v1.5.2/ecommerce-price-hunt-v1.5.2.zip>
- Gitee（国内更快）：<https://gitee.com/bio234/ecommerce-price-hunt/releases/download/v1.5.2/ecommerce-price-hunt-v1.5.2.zip>

点击返回首页 [README.md](README.md)

---

# English

[中文](#v152--ecommerce-price-hunt) | **English**

> This page lists only what changed in this version. Installation, licensing, authorship and disclaimers live in [README.md](README.md) and are not repeated here.

Released 2026-12-22 (Beijing time)

## Changes and fixes

- **New prescription-medicine safety notice** (`references/drug-safety.md`): when the target is a **prescription-only medicine**, the comparison runs as usual, but the final reply and the report both carry a prominent medication-safety notice — safety risks, possible long-term effects, relative probability (common / rare, stated objectively) — and advise: choose carefully and consult a physician or pharmacist first.
  - **Worldwide**: not mainland China only — follow the prescription and controlled-substance rules of the user's country or delivery region (narcotics, psychotropics, codeine- or ephedrine-containing combinations); cross-border purchase or mail order may be restricted by customs and local law.
  - **Special notices**: antibiotics must cover personal effects (e.g. gastrointestinal upset) and the public-health side — **antimicrobial resistance (AMR)** and the fact that they do not work for viral infections; abuse- or misuse-prone prescription medicines (sedative-hypnotics, opioids, codeine-containing products, corticosteroids, etc.) and other high-impact prescription medicines get a separate note.
  - **OTC medicines** get a notice on demand and a suggestion to consult a pharmacist or doctor; **non-medicines never get one**.
- **New: desktop AI Agent driving the phone over ADB** (`references/adb-control.md`): when the phone-side quota is used up, download the zip on a computer and hand it to an AI Agent that can run commands; connect the phone via **USB debugging** or **wireless debugging** (`adb pair` / `adb connect`). **The Agent must not hard-calculate coordinates**: prefer `uiautomator dump` node bounds, and only screenshot when the structure cannot be read, reading the whole original image — no eyeballing coordinates and no hard-cropping screenshots to back-calculate them.
- **Version check adjusted**: every report / task reply ends with one very short line (current · latest · up to date or not); when behind, at most 2 more lines — a one-sentence summary of what changed, a question whether to update, and a Release link. **It only asks and never updates by itself**; the check uses one request to read `VERSION` instead of the release-API "latest" shortcut.
- **Validation hardened**: `scripts/validate.py` now checks the two new reference files, the prescription notice, the ADB constraints and the version line; `README.md` (zh/en), `docs/portability.md`, `docs/faq.md`, `examples/prompt-examples.md` and `llms.txt` updated in sync.
- Comparison flow, the medicine gate, platform playbooks, report sections and dual-screen self-checks are **unchanged**.

Install: download `ecommerce-price-hunt-v1.5.2.zip`, hand it to your AI, and say: "帮我安装它到本地目录即可，我要把它添加进来."

- GitHub: <https://github.com/neurotracee/ecommerce-price-hunt/releases/download/v1.5.2/ecommerce-price-hunt-v1.5.2.zip>
- Gitee (faster in mainland China): <https://gitee.com/bio234/ecommerce-price-hunt/releases/download/v1.5.2/ecommerce-price-hunt-v1.5.2.zip>

[Back to README.md](README.md)