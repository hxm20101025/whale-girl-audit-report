# 独立事实来源核查报告（newreq-fact-source）

核查人：newreq-facts（独立 subagent）
时间：2026-12-13 12:09–12:34 Asia/Shanghai
范围：`D:\whale-girl-3.2.1-full`（Node.js + 微信桥接 Python 项目）；会话工作目录 `D:\Users\马老板\Downloads\liaoyian`
原则：全程只读被审项目文件（未改 config.json、未改任何被审文件）；所有密钥只以 `sk-****后4位` 形式打印；无法确认的明确标注【无法确认】。
内置 node：`C:\Users\马老板\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe`。辅助扫描脚本写在会话工作区 `_audit-refine\_*.js`，**不写进被审项目**。

> **需求编号对照（L2 复审补充）**：本报告内部使用的「需求1=净化副本清密钥、需求2=朋友圈模型可选、需求3=Key 池共用」与最终交付报告/gap-analysis 的编号不同。权威对照以最终交付报告为准：**需求一=朋友圈模型可选+导入（对应本报告 §C）；需求二=服务商 Key 池共用（对应本报告 §D）；需求三=上传副本清除密钥（对应本报告 §A/B）**。请按主题而非编号查阅。

> **重要时序警告（影响 B3 判定）**：核查过程中，被审项目的 `scripts/build-release.ps1`、`scripts/release-check.js`、`scripts/scrub-secrets.ps1`、`scripts/lib/secret-scan.js` 于 **12:22–12:28 被别的进程修改**（非本 agent 所为；证据：文件 LastWriteTime，见下）。12:17 首次读取的 build-release.ps1 与 12:32 再读内容不同。本报告对 B 项给出「12:17 快照」与「12:32 当前态」两版；其它事实以当前态为准。当前态版本引入了一个凭据扫描 gate，直接推翻了前序 B3「无内容级密钥扫描 gate」的结论——但它是**核查中途才出现的**，需 lead 注意这一变动是否合理、是否有人正在并行修补。

文件时间戳（命令：`Get-Item ... | Select LastWriteTime,Length`）：
```
build-release.ps1  2026/12/13 12:28:39  7192
release-check.js   2026/12/13 12:28:03  9451
secret-scan.js     2026/12/13 12:22:02  7434
scrub-secrets.ps1  2026/12/13 12:28:40  3763
package.json       2026/11/29 15:39:09  1029
```
（`git -C D:\whale-girl-3.2.1-full status` 报 `fatal: not a git repository`，无法用 git 追踪改动来源。【无法确认】是谁/哪个进程改的。）

---

## A. 真实密钥分布（masked；只列路径+行号+是否会被打包）

扫描方法：node 正则 `/sk-[A-Za-z0-9_.\-:]{8,}/gi` 逐文件扫描；值一律经 `mask()` 输出 `sk-****<后4位>`。复现命令见每节末尾。

### A1. 当前生效配置（源目录）
| 文件:行 | masked | 说明 | 会不会被打包 |
|---|---|---|---|
| `config.json:16` | sk-****c7b8 | deepseek.apiKey | 否——build-release `/XF config.json` 排除（两版都排） |
| `config.json:339` | sk-****lZeQ | voice.apiKey（sk-ws- 阿里云百炼 ASR） | 否（同上） |
| `config.json:389` | sk-****FpPc | tts.apiKey（sk-ws- 阿里云百炼 TTS） | 否（同上） |
| `data/settings.json:7` | sk-****6d67 | keys.custom | 否——`/XD data` 排除 |
| `data/settings.json:9` | `d177****077b.ZOL5lV0Q8zJfVGMQ`（非 sk- 前缀，智谱风格 key，masked 截断） | visionApiKey | 否（同上） |

**信源**：node 掩码扫描 `_audit-refine\_scan_secrets.js` / `_show_lines.js` 输出；`config.json:16/339/389`、`data/settings.json:7/9` 均有结构可见（key 名可读、value 已遮蔽）。置信度：高。是否【无法确认】：否。

前序 B2 说「config.json:16/339/389 + data/settings.json:7」——**逐条核实全部属实**（行号精确匹配）。补充：settings.json:9 还有一个非 sk- 前缀的真 key（visionApiKey），前序未列。

### A2. 归档 zip（B1 对象）
归档路径：`D:\Users\马老板\Downloads\liaoyian\whale-girl-3.2.1-full_PRE-outfit_20261211-1155.zip`，Length=118146322（约 118 MB），由 `Get-ChildItem -Filter *.zip` 确认存在。
包内 `config.json`（用 .NET ZipFile OpenRead 直接读，未解压）含 3 把真 key：
```
config.json:16|sk-****c7b8
config.json:339|sk-****lZeQ
config.json:389|sk-****FpPc
```
包内还含 `newlife\_backup-3.4.0\config.json`（9555 B）、`examples\wechatauto_bridge.py.bak-20261209-2118`、`src\*.bak-*` 多个、`web\*.bak-*` 多个、**未逐文件验证这些 .bak 内是否含真 key**（【无法确认】具体内容，但同名备份在源目录普遍含 key，见 A3，风险高）。
**结论**：B1 属实——归档含真 key（至少 config.json 三把）。置信度：高。是否【无法确认】：仅包内 .bak 明细内容未逐一验证。

### A3. 源目录明文 key 副本（均含 3 把同款 c7b8/lZeQ/FpPc，除非另注）

根目录 bak 文件（node 掩码扫描复现）：
```
config.json.bak:16|sk-****c7b8 ; :340|sk-****lZeQ ; :390|sk-****FpPc
config.json.bak-20261117-221454:14|sk-****c7b8 ; :260|sk-****lZeQ ; :304|sk-****FpPc
config.json.bak-audit:16|sk-****c7b8 ; :335|sk-****lZeQ ; :384|sk-****FpPc
config.json.bak-i2itest:16|sk-****c7b8 ; :335|sk-****lZeQ ; :384|sk-****FpPc
config.json.bak_strictauth_20261126_070405:14|sk-****c7b8 ; :326|sk-****lZeQ ; :375|sk-****FpPc
_backup_20261106/config.json:14|sk-****c7b8 ; :195|sk-****lZeQ ; :230|sk-****FpPc
_backup_20261115-093207/config.json:14|sk-****c7b8 ; :235|sk-****lZeQ ; :277|sk-****FpPc
_backup_20261115-093207/tests/llm.test.js:23|sk-****7890  （疑似合成占位符 sk-test-…7890，非真 key）
_backup_20261115-093207/tests/presets.test.js:52|sk-****pass （疑似 sk-should-not-…-pass，占位符）
```

`.workbuddy/` 快照（节选；每个 backup-*/config.json 都有 3 把）：
```
.workbuddy/backup-20261101/config.json:14|sk-****c7b8 ; :178|sk-****lZeQ ; :207|sk-****FpPc
.workbuddy/backup-20261101-083813/config.json:14/180/209 同上
.workbuddy/backup-20261108-8items/config.json:14/201/239 同上
.workbuddy/backup-20261108-档案安静归纳/config.json:14/202/240 同上
.workbuddy/backup-20261109-生日与在线时段/config.json:14/203/241 同上
.workbuddy/backup-20261122-094012/config.json:14/317/361(≈) 同上
.workbuddy/backup-20261122-094012/config.json:14|sk-****c7b8 ; :317|sk-****lZeQ ; :361|sk-****FpPc
.workbuddy/backup-20261122-094012/config.json 另含 data/settings.json:8|sk-****6d67（见 .workbuddy/backup-20261122-094012 下）
.workbuddy/backup-20261122-105035/config.json:14/... ; data/settings.json:8|sk-****6d67
.workbuddy/backup-20261122-161900-store-polluted.json:1 含 6 把不同尾号（51Um/RhQC/ltey/zV4k/51z2/VyUC）
.workbuddy/tmp/config-before-memcfg.json:14/325/373
.workbuddy/tmp/config-before-moments.json:14/316/360
.workbuddy/tmp/config.backup-before-groupcap.json:14/316/360
.workbuddy/tmp/config.backup-before-prefix-clear.json:14/316/360
```
（`.workbuddy/tmp/edge-cdp*/` 下大量 `sk-****xxx` 是浏览器缓存里的字符串片段，多为误报/非完整 key，未逐条确认真伪——【无法确认】其性质，但不属于 API 配置。）

`_audit/` 快照（节选，**明确含真 key 的配置副本**）：
```
_audit/chat/raw/config.snapshot1.json:16/334/383  (c7b8/lZeQ/FpPc)
_audit/chat/raw/snap_attempt3/config.before.json:16/334/383 + settings.before.json:8|sk-****6d67
_audit/gold/config.json:16/335/384 + data__settings.json:8|sk-****6d67
_audit/restore-1796829910756/config.json:16/335/385 + data__settings.json:8|sk-****6d67
_audit/restore-1796829947808/config.json:16/335/385 + data__settings.json:8|sk-****6d67
_audit/settings/config.json.before-audit / before-csrf2:16/334/383
_audit/settings/data-settings.json.before-audit / before-provider-probe:8|sk-****6d67
_audit/image/config_snapshot_now.json:20|sk-****7890（占位符）
_audit/image/probe_*.json:13|sk-****FpPc（探针记录里含真 key 尾号）
_audit/team/cmd/evidence/config.before-restore-20261207-214218.json:16/335/384 + settings...json:8
_audit/team/fix/bak/config.json.pre-inject-20261207-2320:16/335/384 + settings...:8
_audit/team/fix/round3/config.before-C9-model-test.json:16/339/389
_audit/team/lead/restore-before-2026-12-10T12-58-09-286Z-config.json:16/339/389
_audit/team/settings/baseline-at-2026-12-07T13-45-49-314Z.json:17/336/385/565
_audit/team/settings/baseline-at-2026-12-10T10-07-48-560Z.json:17/340/390/584
_audit/team/settings/evidence/config.json.BASELINE-20261207.json:16/335/384
```
`_audit/` 里其余 `edge-profile*/`、`edge_cases.json`、probe 脚本等多为合成占位符（sk-test-1234 / 0000 / 7890 / cdef 等）或浏览器缓存噪声，**不逐条计入真 key**。

**A 小结**：真 key（c7b8 / lZeQ / FpPc / 6d67 四把）广泛散布在源目录 config、data/settings、多个 .bak、`.workbuddy/` 与 `_audit/` 的历史副本中；前序 B2「源目录多处明文 key + 多个 .bak/.workbuddy 快照含 key 且不匹配现有排除规则」——**旧规则下属实**；但"不匹配现有排除规则"需按 B 项分时段看待（当前态规则已加入排除）。置信度：高。是否【无法确认】：归档 zip 内 .bak 明细、浏览器缓存片段真伪未逐一确认。

复现命令（掩码，无真实值输出）：
```
node D:\Users\马老板\Downloads\liaoyian\_audit-refine\_scan_secrets.js
node D:\Users\马老板\Downloads\liaoyian\_audit-refine\_show_lines.js config.json 10:20 335:395
node -e "... ZipFile.OpenRead(zip).Entries ... regex sk-... -> mask ..."
```

---

## B. build-release.ps1 排除规则 / release-check.js --release / package.json 脚本

### B0. 文件被并行修改——两个快照

**12:17 快照（前序审计报告所依据的旧态）**——`scripts/build-release.ps1`：
```
30: Step '2/5 暂存（排除 data / config.json / runtime / 日志）'
39: $rcArgs = @($root, $stage, '/E', '/NFL', '/NDL', '/NJH', '/NJS', '/NP', '/XD',
40:   'data', 'runtime', 'wechatauto_db', 'wechatauto_logs', '__pycache__', 'whale-girl-*-full', 'backup',
41:   '/XF', 'config.json', '*.log', '*.jpg', '*.bak-*')
```
旧态 `/XF` 只排 `config.json`、`*.log`、`*.jpg`、`*.bak-*`；**未排** `config.json.bak`（无 -日期后缀，不匹配 `*.bak-*`）、`.workbuddy/`、`_audit/`、`_backup*/`、`*.png`、`*.zip`。旧态 script 无凭据扫描步骤（45-49 行仅 release-check --release）。此快照下 B2/B3 的说法成立。

**12:32 当前态（已被别人改过）**——`scripts/build-release.ps1`（行号来自重新读取）：
```
39: # /XD 排除的目录：... 一律不进包。
42: $rcArgs = @($root, $stage, '/E', ... '/XD',
43:   'data', 'runtime', 'wechatauto_db', 'wechatauto_logs', '__pycache__', 'whale-girl-*-full', 'backup',
44:   '_audit', '_audit-*', '.workbuddy', '_backup_*', '_backup-*', '_probe_*', 'newlife',
45:   'node_modules', '.git', 'dist', 'build',
46:   '/XF', 'config.json', 'config.before.json', 'config.now.json', 'config.*.json',
47:   '*.log', '*.png', '*.jpg', '*.bak', '*.bak-*', '*.corrupt-*', '*.snapshot', '*.zip', '*.tgz', '*.tar.gz')
51: Step '3/5 发布自检（--release + 凭据扫描）'
53: & ... node 'scripts\release-check.js' --release ...
55: & ... node 'scripts\lib\secret-scan.js' --dir $stage --fail-on-real ...
56: if ($LASTEXITCODE -ne 0) { ... throw '暂存目录扫出真实凭据，不出包' }
```
当前态已把 `.workbuddy`、`_audit`、`_backup_*` 全部 `/XD`，`config.json.bak` 由 `*.bak` 覆盖，并新增两道内容级 gate。`scripts/lib/secret-scan.js`（7434 B）存在；`--dir` 模式实测：把 config.json 复制到临时目录后扫描输出「命中 3 处（其中真凭据 3 处）」，3 把 c7b8/lZeQ/FpPc 均被识别为真 key（复现命令见 A）。

结论：
- 旧态 B2「备份/快照不匹配排除规则」——旧态**属实**；当前态**已修复**（但仍需验证 robocopy 通配如 `_audit-*` 是否真能匹配 `_audit-refine` 类目录，【无法确认】边界情况）。
- 旧态 B3「无内容级密钥扫描 gate」——旧态**属实**；当前态**已不成立**（release-check.js 有 5b 凭据 gate，build-release.ps1 有 secret-scan.js --fail-on-real）。

### B1. release-check.js 的 --release 分支到底检查什么
当前态 `scripts/release-check.js:129-151`（行号来自 12:31 读取）：

line 129 `const release = argv.includes('--release');`
line 130-134：
```
check('没有 data/ 目录', !fs.existsSync(path.join(root, 'data')), ...)
check('没有 config.json', !fs.existsSync(path.join(root, 'config.json')), ...)
check('没有 runtime/', !fs.existsSync(path.join(root, 'runtime')), ...)
check('没有 wechatauto_db/', !fs.existsSync(path.join(root, 'wechatauto_db')), ...)
```
line 136-148（**新增的 5b 凭据 gate**）：
```
const scan = require('./lib/secret-scan');
const result = scan.scanDir(root);
const real = scan.realFindings(result);
check('发布树无真实凭据', real.length === 0, ...);
```
即：检查发布树中不存在 data/、config.json、runtime/、wechatauto_db/，并用 secret-scan 模块做内容级真 key 扫描（位置 136-148）。12:17 旧态的 release-check.js 只有 131-134 四项存在性检查，**没有** 5b（前序 B3 依据的应是旧态）。置信度：高。是否【无法确认】：5b 的确切生效时间（只知文件 12:28 被改）。

### B2. package.json 有没有 scan-secrets/scrub 脚本
`package.json:8-16` 的 scripts（当前态，LastWriteTime 2026/11/29，未被改）：
```
start, doctor, test, release-check, deploy, release, bump
```
**没有** scan-secrets / scrub 脚本。置信度：高。是否【无法确认】：否。
注：虽然 package.json 没有对应 npm script，但 `scripts/scrub-secrets.ps1` 文件存在（见下），可通过 powershell -File 直接调用。

### B3. scrub-secrets.ps1（对应需求1「只净化副本」）现状
`scripts/scrub-secrets.ps1`（12:28 被改/新增）关键逻辑（行号来自 12:33 读取）：
```
2: 上传副本清除密钥：扫描一个目录里的真实 API Key / 凭据。
4: 默认只报告，不改任何文件；加 -Apply 才把命中值换成占位符。
5: 和 build-release.ps1 / release-check.js 共用 scripts\lib\secret-scan.js 的判定逻辑
9: powershell -File scripts\scrub-secrets.ps1 -Dir C:\some\copy  # 只报告
10: powershell -File scripts\scrub-secrets.ps1 -Dir C:\some\copy -Apply  # 报告 + 替换
13: param([Parameter(Mandatory=$true)][string]$Dir, [switch]$Apply, [string]$Placeholder='<REDACTED>', [string]$NodeExe='')
28: $json = & $NodeExe $scanner --dir $target --json
31: $real = @($report.findings | Where-Object { $_.real })
39-43: if (-not $Apply) { ... exit 1 if real found ... }
47-82: 按文件分组、打印清单、要求人工输入 Y 确认、逐 token Literal 替换、保留 BOM
```
**结论**：需求1「发送/上传副本时清除所有真实 API 密钥、只净化副本不改原 config.json」——当前态已有 `scrub-secrets.ps1 -Dir <副本目录> -Apply` 实现（默认只报告，需确认才替换，保留 BOM）。置信度：高。是否【无法确认】：它是否已被集成到上传/发送流程（未在 UI/一键脚本中发现调用）——【无法确认】，需 lead 核实是否接了调用点。

---

## C. 朋友圈模型现状

### C1. web/moments.html 有无模型控件
- 有「用模型写/只用模板」开关：`web/moments.html:173-175` `<select id="mUseModel"><option value="true">用模型</option><option value="false">只用模板</option></select>`。
- **没有**选择具体聊天/文本模型的下拉框（grep `select|model|模型` 仅见上面 mUseModel、mImageSource、导航链接，无 `mModel` 之类控件）。
- 保存时提交字段（`web/moments.html:523-538`）：enabled/windows/freq/everyMinutes/jitterMinutes/maxPerDay/quietAfterMinutes/maxChars/useModel/useSummary/summaryDays/kinds/imageSource；**无 model 字段**。
置信度：高。是否【无法确认】：否。

### C2. server.js 的 patch 分支（约 3087-3126）接受哪些字段
实际路径是 `POST /api/settings` 的 `body.moments` 分支（`server.js:3087-3126`），逐行确认接受：
```
3089 enabled(bool) 3090 windows(array) 3091 jitterMinutes 3092 maxPerDay 3093 quietAfterMinutes
3094 maxChars 3095 useModel 3098-3103 freq/everyMinutes 3105 summaryDays 3106 useSummary
3108 replyChance 3109 replyMaxPerDay 3110 replyCheckMinutes
3112-3113 imageSource 3115-3116 imageModel 3118-3120 imageApiKey 3122-3124 kinds
```
**不接受 `moments.model`、`moments.modelTimeoutMs`、`moments.useProfiles`**（grep 3087-3126 段无这些赋值）。
注意：任务描述里写「/api/moments patch 分支」——实际 `/api/moments` 只有 GET（`server.js:5846`），PATCH/POST 配置走的是 `/api/settings`。置信度：高。是否【无法确认】：否。

### C3. server.js composeMoment 如何取 model
`server.js:1960-2009`：
```
1961 cfg = moments.normalizeMoments(runtime.config)
1967 if (!cfg.useModel || runtime.llm.isMock) -> 返回模板 mock
1985 const wantModel = cfg.model || '';
1988-1989 runtime.llm.complete({ ..., model: wantModel, temperature: 0, timeoutMs: cfg.modelTimeoutMs || 180000 })
1994-1997 失败则回退 runtime.llm.complete({...}) 不带 model（用聊天默认模型）
2002 返回 model: wantModel || runtime.llm.model || ''
```
即：文本模型取 `cfg.model`（来自 moments normalise），失败回退聊天模型。置信度：高。是否【无法确认】：否。

### C4. src/moments.js 默认值
`src/moments.js:161-166`：
```
161: // 默认 deepseek-reasoner（会先读懂这一周的记忆和人物关系再动笔）；
162: // 想省钱/换模型就在 config.moments.model 里改，留空表示跟随聊天模型。
163: model: String(c.model || '').trim() || 'deepseek-reasoner',
165: modelTimeoutMs: ... : 180000,
```
置信度：高。是否【无法确认】：否。

### C5. web/models.html:240 CAPS 数组
`web/models.html:240`：`var CAPS = ['chat', 'image', 'tts', 'asr', 'vision'];`（五项能力；朋友圈文本模型属于 chat 能力范畴，无独立 cap）。置信度：高。是否【无法确认】：否。

### C6. 模型导入
`web/models.html` 有「③ 自主导入（粘一段就能配好）」区（209 行）、按钮 `btnImport`（228 行）、调用 `/api/hub/import` 并带 `capability` 字段（558 行 `writeJson('/api/hub/import', { text, capability: $('impCap').value })`）。即**能力中心已有通用模型导入**（chat/image/tts/asr/vision 任选 capability）。但目前朋友圈页面无独立模型选择控件，导入的是能力中心聊天模型，不是专门的「朋友圈模型」入口。置信度：高。是否【无法确认】：导入的模型是否会直接影响 moments（因 moments 用 config.moments.model 而非 chat model）——需实测，标注【无法确认】。

**C 小结（需求2）**：朋友圈生成模型在选择/导入方面的现状是——默认 deepseek-reasoner（`src/moments.js:163`）、可改 `config.moments.model` 但无 UI（moments.html 无 model 控件、/api/settings 不接受 model 字段）、composeMoment 用 cfg.model 失败回退聊天模型；能力中心有通用模型导入（`web/models.html:209/558`，CAPS 五项）。置信度：高。

---

## D. 服务商 Key 池（需求3：一家一把、全功能共用、不强制厂商、可自定义）

### D1. src/providers.js CAPABILITIES 五项能力各自支持哪些 provider
定义于 `src/providers.js:135-294`：

| 能力 | 行号 | providers（键） |
|---|---|---|
| chat | 136-162 | deepseek, zhipu, siliconflow, dashscope, ollama, custom（152） |
| image | 164-213 | dashscope, ark, openai（**无 custom/ollama**） |
| tts | 215-255 | dashscope, edge, sapi, custom（245，needsKey:false, customUrl:true） |
| asr | 257-271 | **仅 dashscope**（264-269，note「目前只有这一家接好了」）——**无 custom/ollama** |
| vision | 273-293 | zhipu, dashscope（**无 custom/ollama**） |

**关键**：asr / image / vision 三个能力**不含 custom 也不含 ollama**；custom 只在 chat 与 tts 出现，ollama 只在 chat 出现。置信度：高。是否【无法确认】：否。

### D2. custom 是否 needsKey
- `KEY_PROVIDERS.custom`（`src/providers.js:113-119`）：无 `needsKey:false` 字段 → 默认视为需要 key（`capabilityStatus` 用 `provMeta.needsKey !== false`，535 行）。但 hint 写「本地或内网地址会自动免 Key」。
- `CAPABILITIES.tts.providers.custom`（245-253）：明确 `needsKey: false, customUrl: true`。
- `KEY_PROVIDERS.ollama`（105-112）：明确 `needsKey: false`。
- `KEY_PROVIDERS.edge/sapi`（234/242 via CAPABILITIES）：needsKey:false。
结论：custom 在 KEY_PROVIDERS 层**默认 needsKey（未标 false）**，只有 tts 能力内的 custom 标了 false；且提示本地/内网地址自动免 Key。置信度：高。是否【无法确认】：未找到实际「本地地址自动免 Key」的判定代码位置（只在 hint 文本中）——【无法确认】实现细节。

### D3. src/config.js resolveRuntime 是否读 providerKeys（约 1013-1018）
`src/config.js:1004-1028`：
```
1004 function resolveRuntime(cfg, settingsOverride) {
1005   const saved = loadSettings(cfg);
1009   const provider = String(settings.provider || cfg.provider || legacy.provider || 'deepseek');
1013-1018 const apiCandidates = [ ['settings.apiKey', settings.apiKey], ['llm.apiKey', llmCfg.apiKey],
        ['deepseek.apiKey', legacy.apiKey], ['env.DEEPSEEK_API_KEY', ...] ];
1021-1027 逐个 resolveSecret，第一个有值的作为 apiKey
```
**resolveRuntime 的 apiCandidates 不直接读 providerKeys**。`loadSettings(cfg)`（881-894）只返回 settings.json 原样对象；当前 `data/settings.json:19` 为 `"providerKeys": {}`（空）。`saveSettings`（935-982）会维护 `keys` 对象（965-982），但那是 `keys` 不是 `providerKeys`。`providerKeys` 的读写集中在 `src/providers.js:338-407`（readProviderKeys 等，供能力中心 UI 使用），以及 `server.js:3818` 的展示。
结论：**resolveRuntime 主聊天路径目前不读 providerKeys**（读的是 settings.apiKey / keys[provider] 经 saveSettings 回填的 apiKey）。「providerKeys 一家一把全功能共用」在能力中心 UI 层已建模（`src/providers.js:17-22/338-407`），但 `data/settings.json` 当前 providerKeys 为空，实际聊天运行参数未从 providerKeys 取值。置信度：高。是否【无法确认】：server.js 中是否有别的路径把 providerKeys 注入 settings.apiKey（如 /api/hub/apply）——未在本次核查中穷尽，标注【无法确认】；但 resolveRuntime 本身的代码路径明确不读。

**D 小结（需求3）**：「一家一把、全功能共用、不强制厂商、可自定义」——能力中心已建模 providerKeys 与 6 家 provider（含 custom/ollama），但五项能力中 asr/image/vision 不支持 custom/ollama，且 resolveRuntime 不读 providerKeys。与用户理想的「全功能共用、不强制厂商」仍有差距。置信度：高（除标注项）。

---

## E. 前序口径矛盾（config.json:179 vs src/moments.js:163）是否属实

- `config.json:179`（原文）：`"_编辑模型说明": "model=朋友圈专用模型，默认 deepseek-reasoner...；留空跟随聊天模型；这个模型不可用时自动回退聊天模型。..."`
- `src/moments.js:162`：`// ...留空表示跟随聊天模型。`
- `src/moments.js:163`：`model: String(c.model || '').trim() || 'deepseek-reasoner',`

**判定**：两处口径**一致**，都表示「留空 → 跟随聊天模型」。前序审计报告所称「config.json:179 留空跟随聊天 vs src/moments.js:163 留空=deepseek-reasoner」的矛盾**不成立**——前序把 `src/moments.js:163` 的 `|| 'deepseek-reasoner'` 误读为「留空=deepseek-reasoner」，但代码语义是「显式空字符串 c.model='' 时回落到默认值 deepseek-reasoner」；而运行时要跟随聊天模型，应让 `cfg.model` 取到空并被 `composeMoment`（`server.js:1985/1997`）当作「不传 model」处理。这里存在一个**真实的设计歧义**：`src/moments.js:163` 把空字符串替换成 deepseek-reasoner，而注释说空=跟随聊天——若用户把 `config.moments.model` 手动设为 `""`，normalizeMoments 会输出 `deepseek-reasoner` 而非空，导致「跟随聊天」实际上走不到（除非 `composeMoment` 另有判断，但 1985 行直接用 cfg.model）。所以矛盾**不在前序说的两处文本之间**，而在 **src/moments.js:162 注释与 :163 实现之间**（留空的语义未真正落地）。

置信度：高。是否【无法确认】：前序报告原文未逐字复核（仅据任务描述引述），但两处文件本身内容已精确读取。

---

## 与 B1/B2/B3 一致或冲突对照表

| 前序结论 | 本次独立核查 | 一致性 | 备注 |
|---|---|---|---|
| B1 归档 zip 含真实 key | 属实：`..._PRE-outfit_20261211-1155.zip` 内 config.json 有 3 把（c7b8/lZeQ/FpPc） | **一致** | 包内 .bak 明细未逐一验（【无法确认】） |
| B2 源目录多处明文 key（config.json:16/339/389 + settings.json:7）+ .bak/.workbuddy 快照含 key 且不匹配现有排除规则 | 前四行号精确属实；.bak/.workbuddy/_audit 大量副本属实。「不匹配排除规则」在 12:17 旧态成立；12:32 当前态规则已加入这些目录的 /XD 与 *.bak 排除 | **部分一致/部分过时** | settings.json:9 另有一把非 sk- 前缀真 key（前序漏列）；当前态排除规则已修复 |
| B3 build-release.ps1/release-check.js 无内容级密钥扫描 gate | 12:17 旧态属实；12:32 当前态**不成立**：release-check.js:136-148 有 5b 凭据 gate，build-release.ps1:55 有 secret-scan.js --fail-on-real，且 scrub-secrets.ps1 存在 | **冲突（因文件被并行修改而过时）** | 需在报告中明确标注这一变动；【无法确认】修改者 |
| 配置矛盾 config.json:179 vs src/moments.js:163 | 前序描述不准确：两处文本语义一致（都称留空跟随聊天）。真正歧义在 src/moments.js:162 注释 vs :163 实现（空字符串被替换为默认值，跟随聊天走不到） | **冲突（前序指错了对象）** | 见 E 节详述 |

---

## 总体判定（供 lead 决策）
1. **密钥泄露风险真实存在**：源目录与归档中有大量真 key 副本；但打包链路在核查中途已被第三方加入排除规则 + 内容级 gate + scrub 脚本。需确认这些改动是否被授权、是否完成集成（尤其 scrub 是否接到上传流程）。
2. **需求1（净化副本）**：`scrub-secrets.ps1` 已经实现「默认只报告、-Apply 才改、保留 BOM、需人工确认」，但未发现调用点——集成是缺口。
3. **需求2（朋友圈模型选择+导入）**：后端支持 `config.moments.model` 但前端无控件、API 不接受该字段；能力中心有通用导入但非朋友圈专用。缺口明确。
4. **需求3（provider Key 池）**：能力中心已建模但 asr/image/vision 不支持 custom/ollama，resolveRuntime 不读 providerKeys。缺口明确。
5. 前序三 blocker 中 B1 完全成立、B2 部分成立（旧态）、B3 已过时（因并行修改）；配置矛盾描述指错对象但底层确有设计歧义。

（报告完）
