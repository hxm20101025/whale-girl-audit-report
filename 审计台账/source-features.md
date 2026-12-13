# 源文件功能清单（D:\whale-girl-3.2.1-full）

- 审计员：source-feature-reader（source-features 任务 t4）
- 取证方式：只读实际源码（非备份 .bak / 非对话记录）。所有路径为磁盘实路径，行号取自当前文件。
- 覆盖范围【当前事实 2026-12-13，LF/ReadAllLines 口径，权威】：`server.js`（**6695 行**；【历史快照】初版 6111、12-11 报告 6685 均为旧值）、`src/**/*.js`（46 个主模块，忽略 `.bak-*`；其中 `src/video.js`=1351 行、`src/bot.js`=**4486 行**【历史快照 4478】）、`web/**/*.html`（10 个页面，忽略 `.bak-*`）、`config.json`（582 行）、`package.json`（34 行）、`tests\*.test.js`（**110 个**【历史快照 108】）。以上当前值经 t3 复算、t2 备份覆盖、captain 独立确认；对外引用一律用当前值。
- 说明：所有「关键结论」均带 `file:line` 证据；绝对路径前缀统一为 `D:\whale-girl-3.2.1-full\`，下文简写为仓库相对路径。
- 行数口径（2026-12-13 更正，U-07）：统一采用 LF / `[System.IO.File]::ReadAllLines(..., UTF8).Length`。因 12-12 源码有非本轮漂移（备份前已发生），引用旧报告行号时 `server.js` 需 **+10**、`src/bot.js` 需 **+8**；`src/video.js`/`config.json`/`package.json`/`docs/*` 行号沿用。本台账正文中的 `server.js`、`bot.js` 行号为取证当时（12-11）记录，引用当前文件请按上述偏移迁移。

---

## 一、项目与运行入口

| 项 | 值 | 证据 |
|---|---|---|
| 包名/版本 | whale-girl-bot / 3.37.0 | `package.json:2-3` |
| 主入口 | server.js（commonjs） | `package.json:6-7` |
| 启动脚本 | `node server.js` | `package.json:9` |
| doctor / test / release-check / deploy / release / bump | 见 scripts | `package.json:10-15` |
| Node 要求 | >=18 | `package.json:18` |
| 配置说明 | config.json 改动即时生效；网页「设置」写 data/settings.json 优先级更高 | `config.json:2` |

Web 静态页路由映射：`server.js:3355`
`/`→index.html、`/debug`→debug.html、`/persona`→persona.html、`/stickers`→stickers.html、`/profiles`→profiles.html、`/tts`→tts.html、`/accounts`→accounts.html、`/moments`→moments.html、`/friends`→friends.html、`/models`→models.html。路径穿越防护见 `server.js:3357-3364`。

---

## 二、用户关心的 8 项（逐条核查结论）

### 1. 图片生成模型控制（image.provider / model / i2iModel / size）——已落地且可控

- 配置项齐备：`image.provider=dashscope`、`image.model=""`、`image.i2iModel=wan2.5-i2i-preview`、`image.size=1280*720`、`image.baseUrl`、`image.refMode=auto`、`image.enabled`、`image.mode=command`、`image.maxPerDay`、`image.cooldownMinutes`，见 `config.json:545-570`。
- 图生图模型选择修复（S1）：`const out = await generateDashscopeI2I({ apiKey: key, model: img.i2iModel || img.model || DEFAULT_I2I_MODEL, ... size: img.size || DEFAULT_SIZE })` —— `src/imagegen.js:2376-2380`。注释明确：原来只取 i2iModel 导致 UI「模型」框失效、填不存在模型照样出图；现 i2iModel 优先、image.model 兜底。**结论：修复已落地。**
- 尺寸透传修复（S2）：同上 `size: img.size || DEFAULT_SIZE`（`src/imagegen.js:2379`）；注释 `src/imagegen.js:2373-2375` 说明原来 size 不透传导致设了 1024*1024 仍出 1472×1104，多处要求显式给 size（多图跟最后一张底图比例）。**结论：修复已落地。**
- 文生图模型可控：`t2iModelOf()` `server.js:1674-1682`（explicit=image.model 优先，再按 provider 取默认）；`generateImage()` 把 `model/size/provider` 传入三条分支 OpenAI/Ark/DashScope（`src/imagegen.js:547-594`）；文生图成功分支回传真实 model 供前端显示（`src/imagegen.js:640-642`）。
- Key 解析按 provider 走、不跨家借：候选链 image.apiKeyRef → image.apiKey → providerKeys[pid] → 环境变量（`src/imagegen.js:1614-1637`）；借错会明确中文报错（`src/providers.js:20-25`、`src/imagegen.js:583`）。
- 前端可改：`web/persona.html:114-132`（服务商/文生图模型/i2iModel/尺寸四个输入 + 保存按钮），提交在 `web/persona.html:795-803`（i2iModel 等）与 `795-829`；能力中心镜像字段 `web/models.html:322-323/544-545`，并做合法性纠正 `web/models.html:273/457-460`。
- 注意：`config.json:564` 的 `image.model` 默认为空字符串，默认路径真正生效的模型是 `i2iModel`（图生图）或各 provider 默认（文生图）；这是设计如此，不是缺失。

### 2. POV vs 自拍——三档拍摄感，已落地且多次修复

- 判定函数 `shotKindOf()` `src/imagegen.js:906-919`：自拍词（自拍/前置/镜头对着自己/自己的脸）→ `selfie`；「你在干什么/拍张照片看看/给我看看」等 + 有可看对象 → `pov`，否则 `selfie`；其余 `subject`。
- 提示词层：`composePromptWithNegatives()` 在 shotKind 非 pov/selfie 时摘掉前缀里的第一人称词（`src/imagegen.js:770-781`，注释：POV:1.5 权重过强导致每张都第一人称）；`composeMoment()` 分三档构图（`src/imagegen.js:1186-1217`、`1234-1248` pov、`1353-1357` selfie）；`buildI2IPrompt()` 同样分档（`src/imagegen.js:1540-1549/1579`）。
- 已知修复的证据链：自拍「举手机/手臂入镜」问题 → 改为不出现手机/手臂（`src/imagegen.js:1353-1357`、`1541-1546`；`src/bot.js:3383-3390`）；POV 抄进场景图里的钟 → 排除场景文字（`src/imagegen.js:128/1456/1523`）。
- bot 侧预判定：`src/bot.js:3392-3396`（显式 shotKind：自拍→selfie，第一人称/pov/你在干什么→pov），传入生图参数 `src/bot.js:3453`（`shotKind: useErrand ? 'pov' : shotOf`）。
- 网页可选：`web/persona.html:184-189` 的 `#drawShot` 下拉（自动/POV/自拍/普通出镜），服务端透传 `server.js:4284`（`shotKind: body.shotKind`）。**结论：网页端曾无法指定 POV 的缺陷（BUG-IMG-03, `server.js:4277-4279`）已修复。**

### 3. 场景参考图——已落地（图片上传 + 命中参考）

- 配置：`config.json:548-558`（`_places` 说明「正常请上传每个地方一张图到 data/persona/scenes，画图时会真的参考那张图；一张都没传才用文字 places 兜底」），places 列表 `config.json:549-558`。
- 存储层：`src/personaScenes.js:34/108/132/179/215/256`（目录/list/save/remove/setDesc/matchIn）。
- 接口：`GET /api/persona/refs` 一并返回场景（`server.js:4065`）；`/api/persona/scenes` 上传/删除等（`server.js:4065` 注释区）；参考图描述生成 prompt 见 `server.js:4111`（不支持多图的 i2i 只吃一张底图时的文字描述）。
- 命中并用于生成：`src/imagegen.js:2183-2245`（读 places、选 sceneFile、POV 时场景图在前）、`2329-2366`（POV 场景图优先排序 + 拼 prompt）。
- 前端：`web/persona.html:145-158`（一个地方一张图，loading 区 `905`），保存调用 `web/persona.html:844` 起。
- 对外反馈：`/api/image/draw` 返回 `refs/refUsed/refKinds/refFiles/place`，`server.js:4303-4308`，注释 `4293-4295` 明确「让用户核对人物三视图+地点图是否都在」——场景参考图「看不出有没有用上」的缺陷已修。**结论：已落地。**

### 4. 深沉风格——通过前后缀词可控，且命令识别已修复

- 配置：`image.promptSuffix` 默认含 `(moody atmosphere, deep emotional style:1.3), (cinematic lighting, dramatic shadows, rim lighting:1.2), low saturation, cold color palette...`，`config.json:547`；前缀含 POV:1.2（`config.json:546`）。
- 「深沉一点」等口语被当作风格描述进画面 prompt：`src/bot.js:717-729` 注释记录了真实事故——用户说「深海，给我画一张你在窗边看雨的样子，深沉一点的」，旧实现只认写死称呼（鲸鲸/鲸鱼娘/小鲸鲸/宝宝/宝贝），「深海」不在白名单 → 整句掉进普通聊天，回「深沉点的我记着了，画稿排明天下午吧」**根本没画**。修复：句首任意称呼+逗号且后面紧跟命令动词就剥掉（`VOCATIVE_CMD` `src/bot.js:725`，`voc` 匹配 `src/bot.js:727-728`）。**结论：该修复已落地。**
- 前后缀注入：`src/imagegen.js:559-562`（composePromptWithNegatives），负面词走 negative_prompt，正向只留风格词。
- 前端可编辑：`web/persona.html:137-143`（前后缀文本框 + 保存），`web/debug.html:479-480`。

### 5. 聊天命令返还（queuedAction / commandType / imageFailReason）——已落地

- `runCommand` 的 `finish` 统一构造 `{ action:'command', commandType, ...extra }`（`src/bot.js:3333`）。
- 动作类命令（poke/moments/friend/accept/read-moments/draw/video/wear 等，`src/bot.js:649`）返还 `queuedAction` 带 `kind/id/deduped/bridgeOffline`（`src/bot.js:3357/3361`）。
- SSE `done` 事件原样带回 `commandType`、`queuedAction`、`imageFailReason`（`server.js:2914-2924`）。注释 `server.js:2917-2923` 明确：命令分支以前丢掉 queuedAction、前端看不到「动作排上没/桥接在不在」，已修复。
- 失败原因可读化：`imageFailReason` 在 if 外声明（`server.js:2863-2865`），失败时 `full += '（画失败了：…）'`（`server.js:2909-2912`）。
- 命令别名：斜杠命令 `/draw 你在海边`、`/画一张…`（`src/bot.js:674/682-713`）；draw 中文别名 `src/bot.js:701`。
- 注意：`src/bot.js:3463` 仍有「衣服功能要在服务端接上才能用（现在没接上）」的兜底文案（wardrobe 命令），但同文件 `3459-3477` 已实现真读 `this.wardrobe.list()`，服务端在 `server.js` 通过 personaWardrobe 提供数据；该文案是防御性兜底，不代表功能缺失。

### 6. 设置页面与 /api/settings 鉴权

- 页面：网页「⚙️ 设置」实测分布在 `web/index.html`（聊天设置）、`web/persona.html`（生图/人设/参考图/场景/衣柜）、`web/debug.html`（全字段配置表 `464-489`）、`web/models.html`（能力中心）、`web/moments.html`、`web/friends.html`、`web/tts.html`。所有写调用都带 `X-Whale-Page: 1`（`web/persona.html:721/738/780/795/823/971`、`web/models.html:261/266`、`web/moments.html:540/564`、`web/friends.html:251-253`、`web/tts.html:409/591`、`web/debug.html:1087-1089`）。
- `/api/settings`：`GET` 无鉴权（直接 `handleSettingsGet`，`server.js:3636-3637`）；`POST` 必须过 `checkSettingsWriteAuth`（`server.js:3638-3644`）。
- 鉴权实现 `checkSettingsWriteAuth()` `server.js:3561-3571`：本站页面（X-Whale-Page:1 + 同源 Origin，`server.js:3564`）或本机脚本（先 GET /api/act-token 拿 X-Whale-Token，`server.js:3565-3569`）二选一；否则 403（`server.js:3643`）。历史缺陷注释见 `server.js:3552-3560`（原先完全无鉴权，一句 POST 就能改 provider/Key/画图模型并落盘）。
- **结论：`/api/settings` 写鉴权已落地。同类 `/api/config` 写鉴权见 `server.js:5060-5078`。** 其余复用该函数的写接口共 5 处（`server.js:3640/3699/3731/3790`，及定义处）。
- 配套：`/api/act-token` 发放限制为本机页面同源+X-Whale-Page 或本机无 Origin 直连（`server.js:6077-6095`）；`checkActAuth` `server.js:3352-3360`、`checkBridgeAuth` `server.js:3314-3341`（`strictBridgeAuth=true` 时关闭回环放行 `:3330`、`loopback` 放行 `:3333-3339`，`config.json:10-11`）。〔t4 独立复核更正：原记 `checkActAuth :3342-3349` / `checkBridgeAuth :3304-3330` 为 12-11 快照值（+10 后当前值如上）；`server.js:3320` 当前为注释非 strict 开关，开关实测在 `:3330`〕

### 7. server.js draw 分支 tgt 作用域修复是否落地——已落地（无残留 tgt 引用）

- 问题历史注释：`server.js:2856-2860` 明确记载：命令分支原来直接调 `imagegen.generateImage`，绕过 generatePortrait 全链路（参考照/场景照/shotKind 全失效）、模型错取朋友圈 cfg.imageModel；且 `logImageTarget` 用的 `tgt` 是 try 内的 `const`，作用域外引用直接 `ReferenceError`，把 SSE 打成 `ERR_HTTP_HEADERS_SENT`。
- 现状：该分支改为 `await generateChatImage(runtime, {...})`（`server.js:2869-2878`），参数含 `shotKind/noRef/forceRef/errand/outfitId/chatId`；`imageFailReason` 提到 if 外（`server.js:2865`）。
- 关键验证：对 `server.js:2846-2927`（命令分支整体）逐行检索 `\btgt\b` **无任何命中**——即作用域外 tgt 引用已彻底移除。tgt 变量现在只存在于朋友圈配图等其他函数的合法作用域（`server.js:1576-1590`、`5743-5753`）。
- 同类验证：`/api/image/draw`（`server.js:4274-4316`）也统一走 `generateChatImage`（`server.js:4280-4288`），`shotKind/outfitId` 透传，回传真实 model/refs（`server.js:4302-4307`）。
- **结论：draw 分支 tgt 作用域修复已落地，SSE 断流根因已消除。**

### 8. 图片 Key 与模型「借错家」防护（附加关注）

- `imageKeyInfo()` 按 provider 依次尝试 image.apiKeyRef → image.apiKey → providerKeys[pid] → 对应环境变量 →（allowLegacyFallback 时）moments/tts/voice 的旧 Key（`src/imagegen.js:1614-1663`），并对借来的 Key 返回 `legacy/legacyFrom` 标记（`src/imagegen.js:1647-1660`）。
- `imageTargetOf()` 生成 `keyMismatch` 中文警告给页面提前提示（`src/imagegen.js:1666-1683`）；`config.json:560` 默认 `allowLegacyFallback=true`。

---

## 三、其余功能模块（功能名 / 入口:行号 / 关键实现 / 配置 / 对外接口或页面）

1. **配置与设置双轨**：`loadConfig/config.js:818`、`loadSettings/config.js:881`、`saveSettings/config.js:935`、`resolveRuntime/config.js:1004`；影子字段 `server.js:461/583-598/623/653`；依赖 `config.json:2`；接口 `GET|POST /api/settings`（`3636-3652`）、`GET|POST /api/config`（`5041`）、`GET /api/status`（`3632`）。
2. **聊天服务（LLM）**：`src/llm.js:502`（DeepSeekClient 导出）；provider 校验 `server.js:3007-3016`、baseUrl https/内网校验 `server.js:3025`、Key 校验 `server.js:3032`、模型名正则 `server.js:3040`；配置 `config.json:4/13-24`；页面 `web/index.html:7`。
3. **能力中心**：`src/providers.js:4-32`（设计），`normalizeProviderId:122`、`listModels:646`、`buildSwitchPatch:686`、`parseImport:735`；providerKeys 见 `src/providers.js:17-25`；接口 `/api/hub*` `server.js:3674/3698/3730/3776/3789/3838`；页面 `web/models.html:151`。
4. **聊天决策与命令**：`extractCommand src/bot.js:671`、`runCommand src/bot.js:3331`；命令白名单 `649`、draw 别名 `701`、称呼剥离 `725-729`；自拍/POV `3392-3396`；返还 `3333/3357/3361`、`server.js:2914-2924`。
5. **人设系统提示**：`buildSystem src/persona.js:402`、Mock `977/1007`、口癖/拆气泡 `1095/1187`；配置 `config.json:25-70`；接口 `/api/persona*` `server.js:4040/4494/4050/4572-4574`。
6. **参考图 / 场景图 / 衣柜**：`personaRefs.js:80/104/142/155`、`personaScenes.js:108/132/179/215/256`、`personaWardrobe.js:116/145/184/242/291`；接口 `server.js:4065/4068/4222-4263`；页面 `web/persona.html:100-199`。
7. **朋友圈**：`moments.js:118/200/269/468`；接口 `server.js:5688-5957`；页面 `web/moments.html:73`。配图走 `momentImageTarget()+generateImage()`（`server.js:1576-1611`）。
8. **关怀 / 追问 / 分享 / 好友**：`care.js:121/212`、`followup.js:123/198`、`share.js:124/222`、`friends.js:34/103/176`；接口 `server.js:5593-5688/5617-5640/4012-4039/6004-6076`；页面 `web/friends.html:47`。
9. **记忆曲线 / 档案**：`memory.js:361`、`ebbinghaus.js:146/160/190`、`noteSync.js:49`、`profiler.js:76`；配置 `config.json:530-543`；接口 `server.js:6246/4944/4988/4615/4636/6217`；页面 `web/profiles.html:273`。
10. **表情包 / 贴纸策略**：`stickers.js:889`、`stickerPolicy.js:100/132`、`stickerStore.js:522`；接口 `server.js:5125-5218/5451-5572`；页面 `web/stickers.html:223`。
11. **语音 TTS / 声纹 / 看图 / 视频**：`tts.js:76/123/177`、`voiceprint.js:155`、`vision.js:155`、`video.js:1054`；接口 `server.js:5236-5450/5289-5296/3996/3977/3689`；页面 `web/tts.html:107`。视频命令 `src/bot.js:735-754`（B 站/直链/本地文件，`src/video.js:378/503/592/650`）。
12. **动作队列 / 桥接**：`src/actions.js:184`、`actionNotices.js:92`；接口 `/api/act-token|act|act/take|act/done|bridge/heartbeat` = `server.js:6077/6099/6139/6163/6260`；鉴权 `checkActAuth:3342`、`checkBridgeAuth:3304`、`config.json:10-11`；桥接适配器 `src/adapters/gateway.js`。
13. **作息 / 生活**：`src/life.js:50/259/275`、`src/routine.js:229/245/317/379`；配置 `config.json:56-65`；接口 `server.js:4438/4444`；页面 `web/persona.html:203-207`。
14. **调试台**：接口 `/api/debug/state|sessions|prompt|reset` = `server.js:5574/5577/5580/5584`；字段说明表 `web/debug.html:464-489`；页面 `web/debug.html:142`。
15. **账号切换 / 屏蔽 / 复读**：`src/accounts.js:531`、`src/control.js:173`、`src/repeat.js:165`；接口 `server.js:4876/4888`（accounts）、`4501/4512`（control）、`4549`（repeat）；页面 `web/accounts.html:62`。

---

## 四、审计员备注（供交叉对比用，非结论性缺陷）

- 源码注释里保留了大量「已修复」声明并能在当前代码中验证到对应实现，包括：tgt 作用域（`server.js:2856-2865`）、i2iModel/size 可控（`src/imagegen.js:2369-2380`）、POV/自拍（`src/imagegen.js:906-919/1353-1357/1540-1549`）、深沉命令识别（`src/bot.js:717-729`）、场景参考图回显（`server.js:4293-4308`）、/api/settings 鉴权（`server.js:3552-3571`）。这些是「对话/报告声称」与「当前源码」一致的正向证据。
- 需与对话/zip 快照进一步比对的点：`config.json` 中真实存在的 API Key 明文（`config.json:16/339/389`）属敏感信息，报告引用时应脱敏；`image.model` 默认空串（`config.json:564`）容易让阅读者误以为「模型未配置」，实际由 `i2iModel` 与 provider 默认顶上（`src/imagegen.js:2377`、`server.js:1677-1681`）。
- 版本口径：`package.json:3`=3.37.0；目录名仍为 `whale-girl-3.2.1-full`，与 zip 快照名 `whale-girl-3.2.1-full_PRE-outfit_20261211-1155.zip` 同前缀，交叉比对时注意目录名≠版本号。
