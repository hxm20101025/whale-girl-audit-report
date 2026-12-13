# 文档清单与版本/主张提取（doc-inventory）

> 收集人：doc-collector（AgentTeams: whale-diff-audit-1211，任务 t3）
> 收集时间：2026-12-11（Asia/Shanghai）
> 工作区根：`D:\Users\马老板\Downloads\liaoyian`
> 只读收集；本文件为交叉核对的**输入材料**，不是结论报告。
>
> **【t4 独立复核更正横幅 2026-12-13】** 本文件为 12-11/12-12 交叉核对的输入材料，下列「7/8 一致 / 设置说明 23528B/284行 / newlife 未核实」等均为**历史快照值**。12-13 实测（fix-implementer/t4，命令 `Get-FileHash -Algorithm SHA256` 逐份比对）：**当前 docs 一致性为 2/8**（仅 `接入抖音.md`/`看视频.md` 一致，其余 6 份经 t4 文档修复分叉）；`设置说明.md` 当前 = **24947 B / 289 行 / mtime 12-13 00:27:33 / SHA `5A988CC5…DA043`**；`newlife\` 目录已实测存在同名文档（R-05，逐字节比对未做=【无法确认】）。**对外一律引用主报告 §1.3/C-09 的当前事实，不直接引用本文件旧值。**
>
> **快照 vs 当前事实的硬性标注**
> - 压缩包 `whale-girl-3.2.1-full_PRE-outfit_20261211-1155.zip`（命名日期 20261211-1155，实为归档快照）内的全部内容 = **快照**，只能证明「打包那一刻文件长这样」，**不能当作当前事实**。
> - 已实测：`D:\whale-girl-3.2.1-full\docs\` 下 8 个文档与 zip 内 `docs\` 对应文件 **7/8 字节级一致**（t7 更正：初版误记为 8/8）。唯一例外 = `设置说明.md`：D 盘当前 23528 B/284 行/mtime 2026-12-11 13:48:57/SHA-256 `4B45EF5D…E98E`，zip 快照 21337 B/262 行/SHA-256 `7881E762…B52`，首差在 line 82（D 盘新增「### 记忆到底存在哪个文件夹（2026-12-11 明确）」节，zip 对应位置仍是「## 魔咒 admin」）——即快照后 D 盘文档被更新。其余 7 份零差异；文档**内部声称的版本/测试结果**仍需与真实源码、config.json、CHANGELOG 另行交叉核对。
> - `newlife\` 下的 3 份文档只在 zip 快照里提取到；`D:\whale-girl-3.2.1-full` 当前是否有同名新版**未核实**，一律按快照处理。

---

## 0. 收集范围与核验状态

| 来源 | 路径 | 状态 |
|---|---|---|
| 工作区根文档 | `D:\Users\马老板\Downloads\liaoyian\方案.md`（3794 B） | 已读全文 60 行 |
| 工作区根文档 | `D:\Users\马老板\Downloads\liaoyian\使用说明.md`（3067 B） | 已读全文 75 行 |
| 工作区根文档 | `D:\Users\马老板\Downloads\liaoyian\云盘分类脚本-使用说明.md`（3237 B） | 已读全文 41 行 |
| zip 快照 | `whale-girl-3.2.1-full_PRE-outfit_20261211-1155.zip` → `docs\*`（8 份） | 已解压到 `_audit-crosscheck\_zip_snapshot\docs\` 并逐份读全文 |
| zip 快照 | 同上 → `newlife\README-使用说明.md`、`newlife\插件选择性安装指南.md`、`newlife\_backup-3.4.0\CHANGELOG.md` | 已解压到 `_audit-crosscheck\_zip_snapshot\newlife\` 并读全文 |
| 当前文档目录 | `D:\whale-girl-3.2.1-full\docs\*`（8 份） | 已列目录 + 与 zip 逐字节比对，**7/8 一致**，唯一例外 `设置说明.md`（t7 更正） |

zip 内 8 份 `docs` 文档大小 / 当前目录大小（字节）：GATEWAY.md 7361、接入微信.md 13030、接入抖音.md 6492、检查报告-20261121.md 116456、检查报告-20261122.md 32203、看视频.md 7757、维护手册.md 8360、**设置说明.md zip=21337 / D 盘当前=23528（284 行，mtime 2026-12-11 13:48:57，SHA-256 4B45EF5D…E98E；zip SHA-256 7881E762…B52；首差 line 82 新增记忆存储章节）** —— **7/8 identical=True，1 份快照后被更新**（t7 更正初版 8/8 说法）。

> 注意：上面三份工作区根文档讲的是「123云盘 / 本地文件自动分类工具（FileClassifier.exe / 油猴脚本）」，**与 whale-girl 项目不是同一套程序**，只是同处一个工作区。是否属于用户所指「关于 D 盘 whale girl 的文件」需 captain 判定；本清单如实收录并标注。

---

## 1. 工作区根文档（当前工作区，非 whale-girl 本体）

### 1.1 `方案.md`（60 行）
- 日期/版本：无日期、无版本号。
- 覆盖功能：123云盘网页油猴脚本 `123pan-classifier.user.js` + 本地程序 `local_organizer/organize.py`；按文件名自动统计高频关键词 → 建文件夹 → 移动文件。
- 自称完成/未完成：方案阶段（"需在你登录状态下抓一次真实请求样本" :13、"需要你提供" :57-60）——**尚未实现，属于待办方案**。
- 关键数字：df 阈值 `2 ≤ df ≤ 0.6×N`（:28）；限流 300–800ms、单次上限 200 个文件（:36）；中文分词 `Intl.Segmenter('zh-CN')` / jieba / 2–3 字 n-gram（:25-26）。
- 绝对路径：`python organize.py "D:\目标文件夹"`（:17）；无 D:\whale-girl 路径。

### 1.2 `使用说明.md`（75 行）
- 日期/版本：无日期、无版本号。
- 覆盖功能：同 1.1 的本地文件分类工具使用说明（预览 / `--apply` / `--undo`）。
- 自称完成/未完成：自称已交付 EXE：`D:\Users\马老板\Downloads\liaoyian\dist\FileClassifier.exe`（:6），源码 `D:\Users\马老板\Downloads\liaoyian\local_organizer\organize.py`（:7）。
- 关键数字：`--min-df 2`、`--max-df-ratio 0.6`、`--max-keywords 40`、`--execute-limit 200`、`--min-delay-ms/--max-delay-ms 300/800`（:51-55）；"未装 jieba 时用 2–3 字 n-gram"（:66）。
- 绝对路径：`D:\Users\马老板\Downloads\liaoyian\dist\FileClassifier.exe`、示例 `D:\要整理的文件夹`（:26/34/42/61）。

### 1.3 `云盘分类脚本-使用说明.md`（41 行）
- 日期/版本：无日期、无版本号。
- 覆盖功能：123云盘油猴版分类脚本安装/使用/安全/FAQ。
- 自称完成/未完成：自称脚本本体 `123pan-classifier.user.js` 已通过 `node --check`、签名算法已用真实抓包样本验证（:40）；抓包样本 `pan123-capture.json` 已打码（:41）。
- 关键数字：操作间隔 0.4~0.8 秒、单次上限 200 文件（:23）；localStorage 键 `pan123-classifier-undo-目录ID`（:29）；只处理 `type=0` 文件（:31）。
- 绝对路径：无 D:\whale-girl 路径；URL `https://yun.123pan.cn/`（:16）。

---

## 2. zip 快照 / 当前目录 `docs\*`（8 份，字节一致）

### 2.1 `docs\GATEWAY.md`（207 行）
- 日期/版本：**"2026-11-27 起"**（:29）引入自动 token；无文档版本号。
- 覆盖功能：网关协议 `POST /webhook/{platform}`（wechat/douyin）、鉴权三方式、请求/响应字段、GET 回调校验、发消息 `POST {outboundUrl}`、配置示例、命令行联调、检查清单、部署建议。
- 自称完成/未完成：自称已实现"首次启动自动生成 32 字节随机 token 写 `data/secrets/gateway-<platform>.token`"、"没配 token 时一律 403"（:31-35）；token 轮换接口 `POST /api/gateway/wechat/rotate-token`、旧 token 默认保留 24 小时（`rotationGraceSec`）（:37-38）。
- 关键数字：token 32 字节；轮换宽限 24 小时；发送失败重试 1 次、间隔 500ms（:130）。
- 绝对路径/URL：`data/secrets/gateway-<platform>.token`；`http://127.0.0.1:8787/webhook/wechat`（:170/181）；`src/adapters/gateway.js`（:207）。
- **内部张力（供交叉核对）**：:32 说"config.json 里只保留 inboundTokenRef、不要再手填 change-me-*"，但 :136-153 的配置示例仍直接写 `inboundToken: "随机字符串-随便起"`；:170/183 的 curl 示例仍用 `change-me-wechat` 作 token，与 :35"没配 token 时一律 403"并存（可能是历史示例未同步）。

### 2.2 `docs\接入微信.md`（268 行）
- 日期/版本：**"最后更新：2026-10（本机实测）"**（:3）；正文含 3.2.4（:247）、3.0.13（:262）、"3.2.2 起"（:42）——**内部日期与内容版本不一致**（内容明显晚于 2026-10）。
- 覆盖功能：微信 4.x 自动化方案 A（本机已就绪）/ 第三方中转 B / 企业微信 C / 旧版 3.9 留档；群聊礼仪、FAQ、UIA 诊断、键盘兜底、心跳状态。
- 自称完成/未完成：自称"本机已搭好"（:8）、Python 3.12.10 已装、`wechatauto-replica` 1.2.7.0 已装（支持微信 4.1.12+，本机 4.1.13.65）（:31-35）；"微信网关 config.json 已开启，token 随机生成"（:35）。旧版 3.9.12.51 + wcferry 39.5.2.0 已失效（:110-122）。
- 关键数字：守护崩溃 2 秒内重拉、桥接重试 8 次约 25 秒（:43、备份 CHANGELOG 3.2.2）；心跳 20 秒、45 秒无心跳判离线（:240/257）；`ensure_window()` 超时 30~37 秒（:183/214）；`freeChatChance 0.03~0.08` 别超 0.15、`cooldownSec 30~60`、`maxRepliesPerHour 20~30`（:133-136）；键盘兜底约 2~3 秒（:266）；"回错人"校验 3.2.4 起（:247）。
- 绝对路径：`D:\whale-girl-3.0`（建议的纯英文路径，:185/214）；`examples/wechatauto_bridge.py`、`启动微信桥接.bat`、`data/supervisor.log`、`data/wechat-bridge-4x.log`、`runtime\python\python.exe tools\uia-diag.py --all/--probe`（:202-203）、`data/store.json`（:165）；URL `http://127.0.0.1:8787/api/status`（:253）。

### 2.3 `docs\接入抖音.md`（153 行）
- 日期/版本：无日期、无版本号。
- 覆盖功能：本地网页版桥接（Edge + CDP）、官方开放平台 webhook、直播弹幕只读三条路线；配置字段、FAQ。
- 自称完成/未完成：抖音无公开机器人 API，自带本地网页桥接"开箱能用"（:3-4/10）；登录态存 `data/douyin-profile/`（:19）。
- 关键数字：`pollSeconds 20`（建议 20~60）、`maxReplyChars 300`（:55/57）；出站走 HTTP 响应所以 `outboundUrl` 留空（:46）；回执 `/v1/message/send`（:43）。
- 绝对路径/URL：`data/douyin-profile/`；`examples/douyin_bridge.mjs`（:16/25-28）；`http://127.0.0.1:8787/webhook/douyin`（:38/90）；`http://127.0.0.1:3000`（在 newlife 指南，非本文）。

### 2.4 `docs\看视频.md`（137 行）
- 日期/版本：**"安全限制（2026-12-10 加）"**（:40）——全部文档里时间最新的内容，与当前文件 LastWriteTime 2026/12/10 一致。
- 覆盖功能：视频理解（拉字幕/语音转写/关键帧）、支持的链接类型、依赖、失败话术、参数、排查、已知限制。
- 自称完成/未完成：自称已实现「不假装看过」三种状态注入（:74-87）；B 站字幕基本拿不到、主要靠语音转写（:87/133）；YouTube 只能拿标题作者（:36/135）。
- 关键数字：材料保留 50 分钟（:26/80/137）；后台解析几十秒到两分钟（:22）；长视频只转写前 2 分钟、`voice.maxSeconds` 硬上限 600 秒（:72/134）；`frames 6`、`maxFrames 12`、`timeoutMs 12000`（:93-95/103）；本机文件只允许 `data\videos`、`data\video-frames` 两个目录（:38）；拒绝 `127.0.0.1`/`localhost`/`192.168.x.x`/`10.x.x.x`/`169.254.169.254`（:40-42）。
- 绝对路径：`D:\…` 本机文件示例 `data\videos\demo.mp4`（:38）；`runtime\ffmpeg\bin\ffmpeg.exe`（:51/55/105）；`_audit/team/video/MODULE.md`、`_audit/team/video/run-real.js`（:3/119）；`config.json` 的 `video`/`voice`/`vision` 段；URL `https://api.bilibili.com`（:99）。

### 2.5 `docs\维护手册.md`（129 行）
- 日期/版本：无发布日期；版本规则举例 3.0.4→3.0.5、3.0.x→3.1.0、3.1.0→4.0.0（:43-45/102-106）；生成图"永不清理"注记日期 **2026-11-21**（:64）。
- 覆盖功能：目录分工、deploy/build-release 两命令、改 bug 流程、版本号规则、已知的坑、数据与隐私、发版自查、恢复出厂、一个改动一个版本号。
- 自称完成/未完成：自称 `deploy.ps1` 做 MD5 逐文件校验（:27）、`build-release.ps1` 从 zip 读文件复核（:27）；"今晚两次事故都是手工 Copy-Item"（:4）。
- 关键数字（**与检查报告严重冲突，重点交叉核对**）：
  - :73 "`npm test` 全绿（当前 **322 条**）"
  - :74 "`node scripts/release-check.js --release` **23 项**全通"
  - :63 桥接日志超过 **8MB** 留一份 `.1`；:52 中文路径 `ensure_window()` 超时 **37s**
  - :87 重置后令牌 `change-me-*`；:108 "版本号必须在台面上看得见（3.1.0 起）"
- 绝对路径：`D:\whale-girl-3.0`（唯一源码目录，:10）、`F:\whale-girl-3.0-full`（运行目录/data 在此，:11）、`E:\...\whale-girl-2.9.2`（历史副本，:12）、`D:\release`（:24）、`C:\ffmpeg\bin`（:53）；`config.example.json`、`data/settings.json`、`data/store.json`、`data/persona/generated/`、`backup\reset-<时间戳>\`。

### 2.6 `docs\设置说明.md`（zip 快照 262 行 / 21337 B；D 盘当前 284 行 / 23528 B，t7 注）
> t7 更正：本节行号均指 **zip 快照版（262 行）**。D 盘当前同名文件 2026-12-11 13:48:57 被更新为 284 行 / 23528 B，首差在 line 82 新增「### 记忆到底存在哪个文件夹（2026-12-11 明确）」节；下方「疑似笔误」的 :185/:187 为快照版行号，对应 D 盘当前版 :207/:209（主笔 grep 确认）。此为 8/8→7/8 更正的唯一例外，详见检查报告 C-09。
- 日期/版本：两处 **2026-11-21**（:14 桥接 30~120 秒重读配置；:152 拍照必须图生图）；无文档版本号。
- 覆盖功能：config.json 全字段说明（模型/人设/聊天/群聊/刷屏/记忆/魔咒/分享/微信桥接/表情语音/照片/网关/其它）、调试台改设置、主人指令表。
- 自称完成/未完成：自称"存盘即生效、自动重新加载"（:7）；优先级 `data/settings.json > config.json > 默认值`（:10）；"主人指令 → data/actions.json → 桥接 action_watch"（:261）。
- 关键数字：`emojiChance` 关 0/少 12%/正常 30%/多 65%（:47）；重要消息至少隔 90 秒（:58）；`burstTimes 12` / `burstSeconds 60`（:74）；`tts.maxChars 60`（:135）；`image.maxPerDay 20`、`cooldownMinutes 2`（:151/157）；参考图 3 张（:159）；图片默认尺寸 `1024*1024`/`1K`（:150）；`vision` 智谱 GLM-4V-Flash 1024 tokens（:187）；长截图高宽比 >2.2 切 2~3 段（:187）。
- 绝对路径/URL：`http://127.0.0.1:8787/debug`（:34）；`data/settings.json`、`data/persona.json`、`data/life.json`、`data/persona/generated/`、`data/persona/refs/`、`data/stickers`、`data/moments-cache.json`、`C:\ffmpeg\bin`、`runtime\ffmpeg\bin`（:184-185）；`/models`、`/persona`、`/stickers`、`/debug`。
- 疑似笔误（供核对，行号为 zip 快照版；D 盘当前版为 :207/:209）：:185 "untime\ffmpeg\bin" 少首字母 r（D 盘 :207）；:187 `vision.maxTokens` 处出现控制字符（`\u000bision.maxTokens`，D 盘 :209）。

### 2.7 `docs\检查报告-20261121.md`（1255 行，116456 B）——**快照**
- 日期/版本：标题"鲸鲸 · 系统体检与修复报告"；**体检时间 2026-11-21 01:45~08:45**（:3），但正文按时间线写到 **23:16**（第 27 节、附录）；页脚却写 **"报告生成：2026-11-21 07:22"**（:1255）——**首尾时间自相矛盾**。体检对象 `D:\whale-girl-3.2.1-full`，**version 3.26.0**（:4）。
- 覆盖功能：27 节按时间推进的"体检→补修→按用户新需求加功能"全日志：发送规则 P1/P2/P3、主人差遣指令、刷屏、设置 UI、微信桥接 B-1~B-8、她自己的照片/图生图/前后缀词、生成图档案库、她的一天、masterReply 开关、朋友圈自动发、作息硬规则、动态追踪、强制图生图、场景叙事、wan2.5-i2i-preview、语音文字同步/60 秒分段、群聊 @ 与气泡上限、全量复查、UIA 假死两根因。
- 自称完成/未完成：
  - 一句话结论（:13）：15 个问题（P0=0、P1=8、P2=4、P3=3）"14 已修、只剩 1 个待拍板（网关默认 token）"；分层健康度修前 81 → 修后 **92**（:24）。
  - :6 "没重启服务和桥接（你选 1D 自己来）、没给真人发消息、没改任何 API Key"；:7 "唯一删掉的文件 `data/bridge-hang.log`（41MB）"。但第 17/18/22/25/26/27 节又多次写"已重启（pid …）"、"真的发了朋友圈"、"端到端实测通过" —— **同一份报告内"没重启/没发送"与"已重启/已发送"并存，需注意是不同时间点的累积记录，不能当作单一时点事实**。
  - 待人工（第 6 节）：6.1 重启（选 1D 自己来）、6.2 语音真发、6.3 数据清理（选 4D，只删 41MB）、6.4 朋友圈是否开、6.6 网关 token。
  - 明确"未闭环"：真 @ 从来没成功过（OCR 关闭，成功 0 次，:1067/:1114）；自检并发冲突；`data/persona.json` 旧快照 age=23/masterRoast=false 优先于 config 的 18/true（:1118）。
- 关键数字（大量，均为**快照时的自称实测值**）：
  - 测试数随时间递增：修前 982 → 1036（:324）→ 1010（:525）→ 1020（:564）→ 1026（:628）→ 1032（:660/695）→ 1033（:721）→ 1034（:747）→ 1040（:857）→ 1043（:893）→ 1044（:920/952）→ 1047（:992）→ 1049（:1033）→ 1051（:1065）→ 1061（:1082）→ 1064（:1206）。**不同章节数字互相覆盖，需按章节时点理解**。
  - `release-check` 60/60 反复出现；`node --check` 226 个 js；`--doctor` 12✅+1⚠️（端口占用）；健康度发送规则 58→96。
  - 主动搭话 79% 打到群（1374/1731 次）、目标群 `49573521571@chatroom` 1205 次（:132/421）；追问同一人 76 次（:185）；生日 288 次/天（:186）；表情 3/55 次发群（:203）。
  - 数据体积：`data/bridge-hang.log` 41MB/885218 行；`data/stickers_重复隔离_20261101/` 1.5GB/1593 文件（仅 310 个/58MB 重复，1283 个/1.46GB 独有）；`data/_*` 289 文件/15MB；`data/stickers/` 2.0GB/2828 文件（:371-378、:483-489）。
  - 桥接日志 50241 行，其中 8514 行库 WARNING、5273 行"跳过刚失败过的会话"（:497-498）。
  - 参考照 480×360 → 放大 683×512（:883-885）；万相图生图 800 字上限（:685）；前后缀 300→2000 字（:683-684）；`groupBubbleCap` 2（:1056）。
  - 主人 wxid：`<已脱敏-wxid>`（:446）。
- 绝对路径：`D:\whale-girl-3.2.1-full`（:4）、`D:\黄星铭2026 10 24\whale-girl-3.2.1-full`（搬家前旧目录，:373/485）、`.workbuddy/backup-20261121-0200/`、`.workbuddy/backup-20261121-2259/`（:298/1179）；大量源码相对路径 `server.js`、`src/bot.js`、`examples/wechatauto_bridge.py`、`config.json` 等带行号证据。

### 2.8 `docs\检查报告-20261122.md`（244 行，32203 B）——**快照**
- 日期/版本：**检查时间 2026-11-22 08:14–08:40 GMT+8**（:5）；检查根目录 `D:\whale-girl-3.2.1-full`；检查时版本 **3.26.0**（package=3.26.0=CHANGELOG 最新，65 个版本无重复无跳号，:35）；随后"17 项已全部处理完毕，随 **3.27.0** 发布"（:142/244）。
- 覆盖功能：独立风险优先全系统检查：分层健康度、正常项（测试/自查/数据可解析/聊天规则/语音图片表情/好感记忆/主人命令/UI 九屏/安全）、异常表 P1-01~P3-14、16 项逐项小结、已处理清单、待人工 A~L、三级审核记录。
- 自称完成/未完成：
  - 一句话结论（:13）：代码/测试健康（**1065 项测试全过、发版自查 60 项全过**），但 2 个 P1（"通过好友"命令一条都同意不了；生成图永久保留无删除/改名/导出）+ 4 个 P2。
  - :7 "全程未发任何真实消息、未删 data/、未改 Key、未重启主服务与桥接；主服务端口 8787 全程未启动（HTTP=000）" —— 与 21 日报告"服务在跑"是**不同检查时点**，交叉核对须注意。
  - :142 补充"检查时（3.26.0）未做任何修改；用户随后要求修复，17 项随 3.27.0 发布；新增 5 个测试文件 25 项，全量 1090 项测试与 60 项发布自检全过" —— 与 :13/:32 的 1065 是不同时点。
  - 三级审核：第一级修正 1 处（P1-02 文案误读）、第二级修正 2 处（vision Key"实际可用"、STALE_AFTER 4s vs config 300s 不矛盾）、第三级无退回（:213-240）。
- 关键数字：1065/1065 测试（261.7s）；发版自查 60 项；P0=0/P1=2/P2=4/P3=11（:140）；截图 13 张 SHOT-00~SHOT-persona-full（:6）；`data/store.json` 438611 B、`profiles.json` 51693 B、`memory-curve.json` 322765 B、`persona.json` 1480 B、生成图 15 张 png（:41-45）；`digestMinCount=40`/`digestMinutes=10`（:53）；`burstWindowSec=1.6`/`burstMaxMessages=6`（:54）；`QUEUED_MAX_AGE=300s`（:55）；`trustTolerance=45`（:70/131）；`chance=0.75`（:71）；`staleAfterSec=300`（:134）；遗忘曲线 c=1.25,k=1.84（:81）；`config.json:109 allowAll=false`（:94）。
- 绝对路径：检查根 `D:\whale-girl-3.2.1-full`；证据文件 `server.js`、`src/bot.js`、`src/adapters/gateway.js`、`wechatauto_bridge.py`、`config.json`、`web/persona.html`、`web/debug.html`、`src/genGallery.js`、`src/vision.js` 等均带行号；`.workbuddy/memory/2026-11-22.md`、`.workbuddy/screenshots-20261122/`、`.workbuddy/tmp/test-20261122-full.txt`、`releasecheck-std-20261122.txt`（:4/6/32-33）。

---

## 3. zip 快照 `newlife\*`（3 份，仅快照）

### 3.1 `newlife\README-使用说明.md`（110 行）——**快照**
- 日期/版本：整理日期 **2026-10-31**（:5）；插件版本 dsh-qqbot 0.5.5、dsh-aurabot-qq 1.1.24、dsh-qq-bridge 1.4.3、dsh-bili-eyes 0.6.0、OpenBiliClaw v0.3.233。
- 覆盖功能：DSH 插件（QQ 接入 3 种、B站/抖音接入 2 种）、语音生成器（变声器 App）、表情包（15 张 GIF）、风险提示、文件清单、来源。
- 自称完成/未完成："我没有下载任何 APK/安装包存到云盘"（:50）；插件均来自官方生态；`表情包合集.zip` 15 张 GIF（:69）。
- 关键数字：15 张表情 GIF（:69/99）。
- 绝对路径/URL：`D:\whale-girl-3.2.1-full\newlife\` 隐含；`https://www.dshplugin.store/`、`https://www.npmjs.com/package/@tencent-connect/dsh-qqbot`、GitHub 仓库列表（:106-110）。

### 3.2 `newlife\插件选择性安装指南.md`（164 行）——**快照**
- 日期/版本：**盘点日期 2026-10-31**（:3）；本机环境 DeepSeek Harness **0.2.1-rc.5**（`D:\deepsleep\resources\runtime\cli\bin\dsh.cmd`）、Node **24.21.0**、Windows 10/11、微信 4.x。
- 覆盖功能：插件分类（能装/不能装 DSH profile）、版本兼容与冲突、修本机坑、按需求的方案 A~D、验收、风险取舍。
- 自称完成/未完成：`desktop` 已有 **16 个 bundle**（dsh-pet、dsh-douyin-browser-local、voice-input、billion-context、dshmarket、blender 等）（:4）；表情包"已解压导入 `D:\whale-girl-3.2.1-full\data\stickers`（现在素材库共 **27 张**）"（:17）；方案 D 重复该说法（:129）。
- 关键数字：`dsh-qqbot 0.5.5` 验证于 0.1.0-rc.8/0.2.0-rc.2；`dsh-qq-bridge 1.4.3` engines.dsh>=0.2.1-rc.2、实测 rc.3；`dsh-bili-eyes 0.6.0` 在 rc.3 验证；`dsh-aurabot-qq 1.1.24` engines.node>=22.13（:28-31）；本机 OneBot HTTP `127.0.0.1:3000`（:14/84）；独立 Web UI 端口 8791/8792/8793（:83/91/98）；素材库 27 张。
- 绝对路径：`D:\whale-girl-3.2.1-full\newlife\_unpacked\...`（:80/97/108）、`D:\whale-girl-3.2.1-full\newlife\dsh-qqbot-0.5.5.tgz`（:90）、`D:\whale-girl-3.2.1-full\data\stickers`（:17/129）、`D:\deepsleep\resources\runtime\cli\bin\dsh.cmd`（:3/58/77/92/107）、`C:\Users\马老板\.dsh\profiles\desktop\package.json`（:50/115）、`C:\Users\Admin\.dsh\plugins\dsh-artifacts`、`C:\Users\Admin\.dsh\plugins\dsh-realtime-sync`（旧用户名，:52-53）、`C:\Users\马老板\.dsh\plugins\`（:50）、`%USERPROFILE%\.dsh\logs`（:143）。

### 3.3 `newlife\_backup-3.4.0\CHANGELOG.md`（249 行）——**快照 / 备份目录**
- 日期/版本：**版本线 3.4.0（最高）→ 3.3.0 → 3.2.4 … → 3.0.0 → 2.9.2 基线**；每条为版本更新记录，无逐条日期。
- 覆盖功能：从 3.4.0（微信收藏表情 + 虚拟麦克风语音）到 3.0.0（主人识别重构）的功能迭代史；含语音/表情/生图/朋友圈/桥接守护/看图/主人识别等。
- 自称完成/未完成（关键版本主张）：
  - **3.4.0**：`[[表情:收藏]]` 真收藏表情；语音走 VB-CABLE 虚拟麦克风（`wechat.micMode/micPlayName/micRecName`）；`tts.voices` 多音色；"新增 7 条测试"（:5）。
  - **3.3.0**：表情包/语音条；12 档鲸鱼娘表情；"新增 18 条测试"（:9）。
  - 3.2.4 防回错人；3.2.3 修发送失败自断；3.2.2 守护 supervisor（重试 8 次约 25 秒）；3.2.1 主动搭话抖动修复；3.2.0 主动搭话 care 新增；3.1.0 版本号可见；3.0.16 版本流程工具化；3.0.15 演示模式明示；3.0.14 恢复出厂；3.0.13 键盘兜底；3.0.7 桥接心跳（45 秒离线）；3.0.6 outboundUrl 文案；3.0.5 维护流程工具化；3.0.4 看图 API；3.0.3 UIA 诊断；3.0.2 wxgf 转码；3.0.1 看图 Key；3.0.0 主人识别（:3-249）。
  - 3.0.9 千问模型表：qwen-flash/plus 200、qwen-turbo 429、qwen-max-latest/qwen3-max 404（:116-125）。
  - 3.0.7 自称"测试 225/225"（:149）；3.0.10 自称颜文字新增 8 条测试（:109）。
- 关键数字：`wechatauto_db/` 加入 .gitignore（:244）；智谱 GLM-4V max_tokens 1024 vs 其它 1600（:203）；长截图高宽比 >2.2 切 2~3 段（:201）；"3.0.3 事故"包里旧文件（:177）。
- **版本冲突（重点）**：此 CHANGELOG 最高版本是 **3.4.0**，而两份检查报告自称检查对象是 **3.26.0 / 修复后 3.27.0**，维护手册举例又是 3.0.x/3.1.0/4.0.0 —— 三条版本线互不一致，须与真实 `package.json` / 根目录 `CHANGELOG.md` / 当前源码交叉核对。
- 绝对路径：`C:\ffmpeg\bin`（:200）；`D:\` 与 `F:` 运行目录（:56 "F: 里的程序被旧包覆盖成 3.0.9"）；`scripts\setup-virtual-mic.ps1`、`docs\维护手册.md`、`docs\设置说明.md`（:5/41/108）。

---

## 4. 跨文档主张冲突 / 待交叉核对清单（供下游复核）

1. **版本号三方不一致**：检查报告 21/22 = 3.26.0（修后 3.27.0） vs `_backup-3.4.0/CHANGELOG.md` 最高 3.4.0 vs 维护手册举例 3.0.x/3.1.0/4.0.0。需查真实 `D:\whale-girl-3.2.1-full\package.json` 与根目录 CHANGELOG.md。
2. **测试数/自检项数不一致**：维护手册 :73 "322 条测试"、:74 "23 项 release-check" vs 报告 :13/:32 "1065 项测试、60 项自查"、:142 "1090 项测试"、检查报告 21 终值 1064。需查真实测试文件数与 release-check.js。
3. **zip 快照 docs 与当前目录 docs 字节相同（7/8，t7 更正）**：唯一例外 `设置说明.md` 在快照后于 2026-12-11 13:48:57 更新（新增记忆存储章节，详见本报告 §0/§2.6 与检查报告 C-09）；其余 7 份 identical。因此"报告文档 vs 当前文档"在文件层面差异仅限这一处，其余出入来自"文档主张 vs 源码/config 实际"。
4. **检查报告 21 首尾时间矛盾**：正文覆盖到 23:16，页脚却写生成于 07:22；且"没重启/没发消息"与后文"已重启/真的发了朋友圈"并存。
5. **检查报告 22 的检查时点服务未启动（HTTP=000）** vs 检查报告 21 的服务在跑（pid 8932/17596/…）——是不同时点，不可混用。
6. **GATEWAY.md 内部张力**：强制 token 规则 vs 示例仍写 `change-me-*`；轮换宽限 24 小时 vs 旧 token"窗口过后一律拒绝"。
7. **接入微信.md 日期**：标注"最后更新 2026-10"，却含 3.2.4/3.0.13 等更晚内容。
8. **插件指南素材库 27 张** vs README 15 张 GIF vs 检查报告 21 "data/stickers/ 2828 文件/2.0GB" —— 口径不同需辨明。
9. **设置说明.md 疑似笔误**（t7 更正）：zip 快照版 :185 "untime\ffmpeg\bin"、:187 控制字符 `vision.maxTokens`；对应 D 盘当前版 :207 / :209（文件已被 2026-12-11 13:48:57 更新）。
10. **真 @ 从未成功**（OCR 关闭，成功 0 次）在检查报告 21 :1067/:1114 与设置说明 :207 均承认；与检查报告 21 第 25 节"send_at 现成能力"初稿冲突（报告内已自我更正）。
11. **人设优先级**：config.json age=18/masterRoast=true 被 data/persona.json 旧快照 age=23/masterRoast=false 覆盖（报告 21 :1118）；设置说明 :201-204 亦记载此现象。
12. **绝对路径汇总（供全队核对是否指向同一 D 盘实例）**：`D:\whale-girl-3.2.1-full`（报告对象/插件指南）、`D:\whale-girl-3.0`（维护手册唯一源码目录、接入微信建议路径）、`F:\whale-girl-3.0-full`（运行目录）、`E:\...\whale-girl-2.9.2`（历史副本）、`D:\黄星铭2026 10 24\whale-girl-3.2.1-full`（搬家前旧目录）、`D:\deepsleep\resources\runtime\cli\bin\dsh.cmd`（DSH CLI）。多个不同盘符/版本目录并存，需厘清"当前事实"到底是哪一份。

---

*清单结束。本文件只做收集与主张提取；所有"冲突"均为待下游用真实源码 / config / 对话归档交叉核实的线索，不作最终判定。*
