# 电脑经 ADB 操作手机（USB 调试 / 无线调试）

本技能默认跑在手机上的 DSH go。**另一条路**：手机端额度用完，或手上只有电脑上的 AI Agent 时，在电脑上把 zip 交给能执行命令的 Agent，由它用 `adb`（Android Debug Bridge，安卓调试桥）驱动同一部安卓手机——读屏、点击、滚动、截图都走 adb，比价规则与硬规则完全不变。

> 原则只有一句：**能用结构化的节点信息（`uiautomator dump`）就别靠眼睛估坐标；能用一步到位（排序 / 筛选 / 直接打开链接）就别一页页翻。**

## 1. 准备与连接

1. 手机：设置 → 关于手机 → 连点「版本号」打开开发者选项 → 打开「USB 调试」。
2. USB：数据线连电脑，手机上弹出「允许 USB 调试吗？」**交还用户点允许**（可勾选「一直允许」）；电脑执行 `adb devices`，状态是 `device` 才算连上（`unauthorized` = 用户还没点允许；`offline` = 重插一次）。
3. 无线调试（Android 11+，手机与电脑同一 Wi-Fi）：开发者选项 →「无线调试」打开 →「使用配对码配对设备」显示 IP:端口 与 6 位配对码 → 电脑执行 `adb pair <ip>:<配对端口>` 并输入配对码 → 再 `adb connect <ip>:<调试端口>` → `adb devices` 确认。**配对码与弹窗让用户本人看、本人填**（可以让用户在电脑上自己敲那条命令）。
4. Android 10 及更早没有无线调试配对：先 USB 连上，`adb tcpip 5555`，拔线后 `adb connect <手机IP>:5555`。
5. 收尾：`adb disconnect`；不再需要无线调试时提醒用户在开发者选项里关掉它。

电脑上没有 adb 时，按官方渠道装 platform-tools（Android SDK Platform-Tools）；装不了就退回 DSH go，或让用户手动操作。

## 2. 先读结构：uiautomator dump（默认首选）

```bash
adb shell uiautomator dump /sdcard/ui.xml        # 失败时可加 --compressed
adb pull /sdcard/ui.xml ui.xml
```

- 读的是整屏所有节点的 XML：`text`（显示文字）、`content-desc`（无障碍描述）、`resource-id`、`class`、`clickable`、`bounds="[x1,y1][x2,y2]"`。
- **用文字 / 描述找节点，而不是把整个 XML 塞进上下文**：先在文件里搜关键词（「价格」「销量」「筛选」「购买」「立即购买」等），再只读命中的几个节点的 bounds。
- 点某个节点的中心：`x=(x1+x2)//2`，`y=(y1+y2)//2` → `adb shell input tap x y`。bounds 是**屏幕像素**（与 `adb shell wm size` 的物理尺寸一致），不是 dp。
- 页面还在加载 / 有动画时 dump 可能报 `could not get idle state` 或返回空：等 1 秒再试一次；失败两次就改用截图读屏。
- 键盘弹起会占掉半屏：先 `adb shell input keyevent 4`（返回）收起键盘再 dump。
- 节点本身不可点但父节点可点：点 `clickable="true"` 的最近祖先节点的中心。
- 滚动容器：找 `scrollable="true"` 的节点，在它的范围内从下往上 `input swipe`。

## 3. 读不到结构时：截图（不要让模型硬算坐标）

```bash
adb exec-out screencap -p > s.png
adb shell wm size                        # 确认当前屏幕像素（有 Override size 以 override 为准）
```

- **优先**：把**整张原图**交给能读图的模型读；需要点图内元素时，让模型直接给出目标中心点在原图中的像素坐标（或 0–1000 归一化坐标按原图宽高换算）。
- **不要**：先用程序把截图裁成小块、自己算偏移再拼回去——裁剪 / 缩放 / 偏移任何一步算错，坐标就全偏，还多花好几轮。**也不要靠肉眼目测百分比硬估坐标。**
- 截完点完，**立刻再截一张或 dump 一次确认页面变了**（按钮高亮 / 页面切换 / 弹窗出现），再动下一步。
- 截图全黑 → 页面设了 `FLAG_SECURE`（常见于支付、银行、部分药品页）：**不绕过**，改用 dump 文本；dump 也读不到就交还用户。

## 4. 常用动作（够用就停）

| 目的 | 命令 |
| --- | --- |
| 返回 | `adb shell input keyevent 4` |
| 回到桌面 | `adb shell input keyevent 3` |
| 点按 | `adb shell input tap x y` |
| 滚动一屏 | `adb shell input swipe x1 y1 x2 y2 300`（内容往上走 = 手指从下往上划；同一方向连续 2–3 次） |
| 输入英文 / 数字 | `adb shell input text "abc123"`（空格写 `%s`；**不支持中文**，中文搜索词交还用户输入） |
| 删除一个字符 | `adb shell input keyevent 67` |
| 直接打开 App | `adb shell monkey -p <包名> -c android.intent.category.LAUNCHER 1` |
| 直接打开网页版 | `adb shell am start -a android.intent.action.VIEW -d "<url>"` |
| 看当前前台窗口 | `adb shell dumpsys window \| grep -E "mCurrentFocus\|mFocusedApp"`（Windows 用 `findstr`） |
| 关掉某个 App | `adb shell am force-stop <包名>` |
| 屏幕像素 / 密度 | `adb shell wm size` / `adb shell wm density` |

- 能一步到位就别多步：先 `am start -a android.intent.action.VIEW -d` 打开网页版或活动页，再用页面里的「价格排序」「销量排序」按钮，比一页页滑快得多。
- 每步只做一个动作；动作后看一眼（dump 或截图）再决定下一步。
- 一个平台的 3–5 屏读完就换平台，别在一个页面反复试。

## 5. 常见坑

| 现象 | 原因 | 对策 |
| --- | --- | --- |
| `adb devices` 显示 `unauthorized` | 手机上的调试授权弹窗没点 | 交还用户点「允许」 |
| `adb connect` 失败 / 超时 | 不在同一 Wi-Fi、端口变了、无线调试被关 | 让用户重开无线调试，用新端口重连 |
| 配对码提示错误 / 过期 | 配对码一次性、有时间限制 | 让用户重新点「使用配对码配对设备」 |
| dump 报 `could not get idle state` / 空文件 | 页面在加载或有动画 / 键盘挡着 | 等 1 秒重试一次；`input keyevent 4` 收键盘；再失败改截图 |
| dump 里只有「Web 视图」一个节点 | WebView / 浏览器不暴露网页内容 | 改用截图读；或点开「筛选」等原生面板当读数入口 |
| 截图全黑 | `FLAG_SECURE` | 不绕过；改 dump 或交还用户 |
| 点偏了 / 点了没反应 | 用了旧 bounds、键盘占位、横屏、`Override size` | 重新 `wm size` + 重新 dump 再点 |
| `input text` 打不出中文 | adb 只支持 ASCII | 中文关键词交还用户输入，或改用页面里的筛选 / 排序按钮 |
| 误点赞 / 误关注 / 误加购 | 点了内容区 | 只点带文字的操作按钮节点 |

## 6. 边界与环境清理

- 和 DSH go 上一样：**只做人工级操作**——一条一条命令地读、点、滚；不写循环 / 批量点击脚本、不高频重复请求、不做无人值守。
- 登录、验证码、应用锁、面容 / 指纹、支付确认：一律交还用户。
- 只截当前需要的屏幕；不采集通知、联系人、相册、剪贴板等无关信息；截图在任务结束后清掉。
- 不修改系统设置（分辨率、density、无障碍开关等）；不改 App 数据。
- 用视口做报告自检时：`adb shell wm size` + `adb shell wm density`，逻辑宽 = 物理宽 × 160 ÷ dpi（同 `references/report-spec.md`）。