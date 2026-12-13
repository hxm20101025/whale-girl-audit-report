# 新需求独立缺口分析（唱反调优先）

- 审查员：independent-auditor（独立首席审查员）
- 时间：2026-12-13（Asia/Shanghai）
- 审查对象：`D:\whale-girl-3.2.1-full`（当前工作区）
- 方法：只读。用 `read`/`grep`/`pwsh`（`Select-String`、`[System.IO.File]::ReadAllLines`、`Get-FileHash`、zip 条目流读取）独立查证。**含密钥处一律只记录 masked 前缀/长度，不落明文。**
- 立场：默认"用户/上游认为已满足"是错的；先找缺口，再承认已具备项。
- **行号时点说明（L1 复审补充）**：本文档为 2026-12-13 12:01 时点快照，其中 `server.js` 的 hub 行号（如 `:74` 附近）为该时刻值；后续修复致行号漂移，当前权威行号以 `最终交付报告-20261213.md` 为准（`/api/hub/use`=`server.js:3817`、`models`=`3863`、`import`=`3876`）。本册行号仅作历史留痕。
- **风险状态说明（L2 复审补充）**：下文所有 BLOCKER/P0/MAJOR 判定及"公开上传前阻断清单（未勾选）"均为 12:01 时点快照，**不代表当前修复状态**；各项是否已修、是否降级，以 `最终交付报告-20261213.md` §1/§3 为准。

## 用户新需求（原文）

> 「发送上传时候副本清除我的所有API密钥，可以选择控制朋友圈的生成模型【模型导入】 服务商 Key（一家一把，所有功能共用）【不强制用什么什么厂商模型要可以自定义的】」

拆为三项能力：**(1)** 朋友圈生成模型可选择 + 模型导入；**(2)** 服务商 Key 一家一把、全功能共用、不强制厂商、可自定义；**(3)** 上传副本清除所有 API 密钥。

---

## 0. 结论总表（先看结论，再看证据）

| # | 能力 | 判定 | 一句话 |
|---|------|------|--------|
| 1 | 朋友圈模型可选择 + 模型导入 | **部分具备，接近缺失** | 后端真读 `moments.model`，但普通用户在朋友圈页**选不了**；唯一入口是隐藏的调试台，且**没有导入入口** |
| 2 | 服务商 Key 一家一把 / 全功能共用 / 不强制厂商 / 可自定义 | **大部分具备，但有硬锁定** | 核心设计到位且 UI 接通；但 ASR/看图/画图锁死特定厂商，`custom` 本地免 Key 承诺与代码矛盾 |
| 3 | 上传副本清除所有 API 密钥 | **部分具备，但有已发生的真实泄露（阻断）** | 有目录级排除，但无内容级清除/校验；历史 zip **实测含真实密钥**；当前源目录多个"漏网"文件按现有规则仍会进包 |

**阻断级（BLOCKER）共 3 条，位于第 1 节——发布到公开 GitHub 前必须处理。**

---

## 1. 阻断级缺口清单（BLOCKER）

### BLOCKER-1：历史发布 zip 已实测泄露真实 API 密钥（需求 3，最高优先级）

- **问题**：工作区归档 `D:\Users\马老板\Downloads\liaoyian\whale-girl-3.2.1-full_PRE-outfit_20261211-1155.zip`（118,146,322 B，2834 个条目）内 **root 有 `config.json`（34,788 B），第 16 行是真实密钥 `sk-c1df81…`（35 字符）**。这是已发生的泄露，不是理论风险。
- **证据**：zip 条目流读取，`config.json` skCount=1，`sk-c1df81***(35)`；同 zip 内 `server.js` 含 `sk-auditc***(20)`（测试假 key，但同样落包）。
- **加重情节**：该 zip 内含 `src\bot.js.bak-20261128-093744`、`web\models.html.bak-20261210-0522`、`examples\wechatauto_bridge.py.bak-20261209-2118` 等 `*.bak-*` 文件——而 `scripts\build-release.ps1:41` 的排除规则含 `*.bak-*`。**说明这个 zip 不是构建脚本产物，而是整目录打包**，完全绕过了排除逻辑。任何"我们已经有排除规则所以安全"的论断都被此物证推翻。
- **建议动作**：① 立刻把该 zip 移出任何待发布/待推送目录；② 视 `sk-c1df81…` 为已泄露，去服务商控制台**轮换**；③ 若已推送任何仓库，用 git-filter-repo/BFG 清历史或删仓重建；④ 发布前对产物跑内容级密钥扫描，而不是只查文件是否存在。

### BLOCKER-2：当前源目录含多处明文真实密钥，且"漏网文件"按现有打包规则仍会进包（需求 3）

- **问题**：`config.json` 当前含 3 处明文真实密钥：`:16 sk-c1df81…(35)`、`:339 sk-ws-H.YIP…(ASR)`、`:389 sk-ws-H.YIP…(TTS)`；`data\settings.json:7 custom = sk-683222…(35)`。这些本身被 robocopy 排除（`config.json`/`data/`），**但同一密钥的副本散落在不会被排除的文件里**。
- **证据**（`pwsh` 逐个文件正则 + masked 采样，均会进包 `SURVIVES=True`）：
  - `config.json.bak`（mtime 2026-12-11 07:26）→ `sk-c1df81***(35)`，文件名 `*.bak` **不匹配** `*.bak-*`
  - `config.json.bak_strictauth_20261126_070405` → `sk-c1df81***(35)`，`.bak_` 不匹配 `*.bak-*`
  - `.workbuddy\tmp\config-before-memcfg.json`、`config-before-moments.json`、`config.backup-before-groupcap.json`、`config.backup-before-prefix-clear.json` → 各含 `sk-c1df81***(35)`
  - `.workbuddy\backup-20261122-161900-store-polluted.json`（446,652 B）→ **6 把**真实 key（`sk-fCJ65***(51)` 等）
  - `_audit\gold\config.json`、`_audit\_snapshot_lead\config.json`、`_audit\restore-1796829910756\config.json`、`_audit\restore-1796829947808\config.json` 等审计快照同样含密钥
  - 注：`server.js` 的 `sk-auditc***(20)` 是测试假值，单独看风险低，但它证明"包里有明文 sk- 字符串"这件事没有内容级闸口。
- **判定说明**：这些文件在 BLOCKER-1 那个特定 zip 里 `ABSENT`（该 zip 是 12-11 快照，且与当前源目录结构不同），我不能断言"它们已在某个包里"——标注为**无法确认**。但**按 `scripts\build-release.ps1:39-42` 当前排除规则重新出包，它们会进包**，这一点由规则与文件名直接可推。
- **建议动作**：① 打包改为**内容级脱敏**：对所有入包文本执行 `scripts\scan-secrets.js` 同款正则命中即失败/自动清空，而非仅按文件名/目录排除；② 清空或移出 `.workbuddy\tmp\`、审计快照中的明文密钥；③ `*.bak` 与 `*.bak_*` 一并纳入 `/XF`；④ 发布包做一次 zip 内容扫描，-1 条命中即中止。

### BLOCKER-3：没有任何"上传/发布"环节把密钥清除做成强制闸口（需求 3）

- **问题**：`scripts\build-release.ps1`、`scripts\deploy.ps1`、`scripts\release-check.js` 三者都**没有引用** `scripts\scan-secrets.js`；`release-check.js:128-134` 的 `--release` 只检查 `data/`、`config.json`、`runtime/`、`wechatauto_db/` 是否**存在**，完全没有"内容里有没有 sk-"这一项。`package.json` 也无相关 script。
- **证据**：grep `scan-secrets|scrub|redact|sanitiz|清除.*密钥` 在上述三个脚本与 `package.json` → `none`（`scripts\scan-secrets.js` 自身存在，仅支持手工 `node scripts/scan-secrets.js`）。
- **风险**：团队目标是"最终公开发布到用户 GitHub"。若直接 push 工作区或上传 zip，`config.json.bak` 等会带明文 Key 上公开仓库。`deploy.ps1:8/29-31` 的"永不覆盖 data/config"是**保护目标机配置**，不是"清除副本密钥"——两者目标相反，不能混为一谈。
- **建议动作**：在 `build-release.ps1` 第 2/3 步之间加一步"密钥扫描"，`scan-secrets.js --json` 命中真实 Key（排除已确认占位符）即 `throw`；并把 zip 内容扫描纳入第 5 步。

---

## 2. 需求 1：朋友圈生成模型可选择 + 模型导入

**判定：部分具备，接近缺失。**

### 已具备（核验为真，不夸大也不抹黑）

- `config.json:179-188` 确有 `moments.model = "deepseek-reasoner"`、`modelTimeoutMs = 180000`、`useProfiles = true`、`imageModel`、`imageApiKey`。
- 后端**真在用**这组字段：`server.js:1961` `normalizeMoments`，`:1985` `const wantModel = cfg.model || ''`，`:1988-1993` `runtime.llm.complete({ ..., model: wantModel, timeoutMs: cfg.modelTimeoutMs || 180000 })`，`:1994-1998` 专用模型失败回退聊天默认。`server.js:1974` 用 `cfg.useProfiles` 决定是否带人物档案。
- `src/llm.js:182-186`：单次调用允许临时换模型（`model: /^[a-zA-Z0-9._\-/:]{1,80}$/.test(wantModel) ? wantModel : this.model`），不改全局配置——所以 `moments.model` 填自定义模型名**技术上可行**。
- 调试台有字段：`web/debug.html:485-487` 登记了 `moments.model`、`moments.modelTimeoutMs`、`moments.useProfiles`，经 `:992-995 collect()` → `:1063-1091 POST /api/config` → `server.js:742-794 applyConfigPatch`（仅挡 `_`/`__proto__`/`constructor`/`prototype`）可落盘。**这是唯一能改 `moments.model` 的 UI 路径。**

### 真实缺口

1. **【MAJOR】朋友圈页（/moments）没有选择模型的控件。** `web/moments.html` 全文件 grep `导入|import|/api/hub|modelTimeoutMs|useProfiles|mModel` → 全部 NONE。唯一的模型相关控件是 `:173-174` 的 `mUseModel`（只用模型 / 只用模板），`:533` 保存 patch 里只有 `useModel`，**没有 `model` 字段**。`server.js:3087-3126` 的 `/api/settings` moments 分支同样**不接受** `m.model`/`m.modelTimeoutMs`/`m.useProfiles`。→ 普通用户根本无法在"朋友圈"页面选择专用模型，必须去调试台手填点分键。
2. **【MAJOR】没有"朋友圈模型导入"入口。** `web/models.html:240` `var CAPS = ['chat','image','tts','asr','vision']`——**没有 moments**。`/api/hub/import`（`server.js:3799-3846`）只把导入作用到 `CAPABILITIES` 的 5 项能力；`parseImport` 返回的 `capability` 无法指定 moments。→ 用户粘贴一段带模型的配置，无法导入为"朋友圈专用模型"。需求原文明确点名【模型导入】，此路不通。
3. **【MAJOR】朋友圈模型没有独立的服务商绑定，实际走聊天通道。** `server.js:1988` 调的是同一个 `runtime.llm` client，只改 `payload.model`；`src/llm.js:186` 用当前聊天 provider 的 baseUrl/Key 发请求。因此把 `moments.model` 填成 `deepseek-reasoner`，而聊天服务商若已切成智谱/方舟/custom，就会拿 A 家 Key 打 B 家模型名 → 报错 → `:1996` 回退聊天默认。`providers.js:144` 也只在 chat 能力里列 `deepseek-reasoner`。→ "可选择"目前只是"填个模型名赌它属于当前聊天服务商"，不是完整的服务商+模型选择。
4. **【MAJOR｜文档与代码矛盾】** `config.json:179` 说明文字称"留空跟随聊天模型"，但 `src/moments.js:163` 实际是 `model: String(c.model || '').trim() || 'deepseek-reasoner'`——**留空不是跟随聊天，而是强制 deepseek-reasoner**。用户按说明留空会得到与预期相反的模型。
5. **【MINOR】** `server.js:3115-3117` 仍保存 `moments.imageModel`/`moments.imageApiKey`，但 `server.js:1671-1687 t2iModelOf` 已改为只认 `image.model`，注释明确说不再用 `moments.imageModel`。→ 朋友圈页若还暴露旧字段就是无效设置（当前页面未暴露，属残留）。

---

## 3. 需求 2：服务商 Key 一家一把 / 全功能共用 / 不强制厂商 / 可自定义

**判定：大部分具备，核心设计到位，但存在硬厂商锁定与承诺矛盾。**

### 已具备（核验为真）

- 设计目标在 `src/providers.js:11-31` 明示："同一家的 Key 只填一次，聊天/画图/TTS/ASR/看图全共用"。
- `KEY_PROVIDERS`（`:62-120`）含 8 家 + `PROVIDER_ALIAS`（`:46-60`）做别名归一（qwen→dashscope 等）；`ollama` `needsKey:false`（`:105-111`）。
- `readProviderKeys`（`:339-349`）从 `data/settings.json` 的 `providerKeys`（主）+ `keys`（兼容）读，`saveProviderKey`（`:355-380`）写入并校验长度/空白，`resolveProviderKey`（`:386-456`）按"显式字段→本家 providerKeys→本家环境变量→显式允许的 legacy"顺序解析，跨家借 Key 会返回 `mismatch` 提示（`:439-441`）。
- `buildSwitchPatch`（`:686-716`）换家时自动纠正模型名/尺寸/音色；`parseImport`（`:735-780`）支持 JSON / curl / URL 猜服务商。
- **可自定义模型名**：`web/models.html:315-318` 模型名是 `<input type="text" ... list=...>`（datalist 仅提示，可自由输入）；`src/providers.js:693` `extra.model != null ? extra.model : spec.model` 接受自定义值。→ 不被强制成厂商预设，属实。
- UI 全接通：`web/models.html:203-229` Key 池 / 导入 / 能力卡；`server.js:3684-3860` 对应 `/api/hub`、`/api/hub/keys`、`/api/hub/use`、`/api/hub/models`、`/api/hub/import`、`/api/hub/test`。

### 真实缺口

1. **【MAJOR】"所有功能共用"对自定义服务商不成立——多项能力锁死厂商。** `src/providers.js` 的 `CAPABILITIES`：
   - `asr.providers` **只有 dashscope**（`:263-271`，注释"目前只有这一家接好了"）；
   - `vision.providers` 只有 zhipu/dashscope（`:273-293`）；
   - `image.providers` 只有 dashscope/ark/openai（`:164-213`），**不含 custom/ollama**；
   - `tts` 的 edge/sapi/custom 免 Key（`:229-253`）但走本地/自建通道。
   - `buildSwitchPatch:690-691` 对不在 `cap.providers` 里的服务商直接抛"不支持"。→ 用户自建一个 custom 中转站，只能在**聊天**上共用；画图/ASR/看图仍需另填厂商 Key。需求"一家一把、所有功能共用、不强制厂商"在这些能力上是**落空**的。
2. **【MAJOR】custom 本地/内网免 Key 的承诺与代码矛盾。** `providers.js:118` hint 写"填接口地址和模型名。本地或内网地址会自动免 Key"，但 `KEY_PROVIDERS.custom`（`:113-119`）**没有 `needsKey:false`**；`capabilityStatus:551/565` 用 `m.needsKey !== false` 判定 → custom 被当成**需要 Key**；`resolveProviderKey` 也只对 `ollama` 免 Key（`:109`），没有对 custom 的 `127.0.0.1/内网` 做免 Key 特判（全文件 grep `127.0.0.1|localhost|本地|内网` 只有 hint/URL/URL 猜测 `:111/:118/:159/:304`，无解析逻辑）。→ 用户在能力中心给本地 custom 接口不填 Key 会显示"还没 Key"，且 `buildSwitchPatch` 后能力状态不就绪。
3. **【MINOR】新 Key 池（`data/settings.json:providerKeys`）与旧明文 `config.json` 的 `apiKey` 字段并存**（`config.json:16/339/389` 仍是明文）。同一把阿里云 Key 可能同时存在于两处，用户改了一处另一处仍旧——与"只填一次"的体验目标冲突，也是需求 3 的泄露源头。
4. **【MINOR】** 朋友圈模型不进 `CAPABILITIES`（见需求 1 缺口 2），所以"导入/切换"不覆盖朋友圈，与"所有功能共用"的完整表述有落差。

---

## 4. 需求 3：上传副本清除所有 API 密钥

**判定：部分具备，但存在已发生的泄露（见 §1 BLOCKER-1/2/3）。**

### 已具备（核验为真）

- `scripts\build-release.ps1:39-42`：robocopy 排除目录 `data`/`runtime`/`wechatauto_db`/`wechatauto_logs`/`__pycache__`/`backup`/whale-girl-*-full，排除文件 `config.json`/`*.log`/`*.png`/`*.jpg`/`*.bak-*`。
- `:62`：完整包用 `config.example.json` 覆盖成 `config.json`；实测 `config.example.json`（34,245 B）**sk- 出现次数 = 0**，所有 `apiKey` 字段为空字符串——模板是干净的。
- `scripts\deploy.ps1:29-31`：同步时排除 `data`/`config.json`/`runtime`/日志/图片/`*.bak-*`。
- `scripts\release-check.js:128-134`：`--release` 检查包树里不能有 `data/`、`config.json`、`runtime/`、`wechatauto_db/`。
- 存在专用工具 `scripts\scan-secrets.js`（只读脱敏扫描，绝不打印明文）。

### 真实缺口（除 BLOCKER 外）

1. **【MAJOR】排除是"文件级"不是"内容级"，且没有对 zip 成品做密钥扫描。** `build-release.ps1:70-89` 第 5 步"从 zip 里读文件复核"只查 5 个 feature needle（`web/index.html` 的 `visionApiKey` 等），**不查密钥**。`release-check.js` 同理。→ 一个名字普通但内容含 Key 的文件（如 `config.json.bak`）能一路过检。
2. **【MAJOR】"清除"与"排除"被混同。** 需求原文是"副本**清除**我的所有 API 密钥"——即使文件进包，也应把密钥值抹掉。当前实现没有任何 `sk- → 空` 的重写逻辑，只是不拷贝特定文件。审计快照、`.workbuddy\tmp\`、`.bak` 文件全部保有明文。
3. **【MINOR】** `deploy.ps1` 的 `-Restart`（`:55-74`）会 `Stop-Process node/python` 后重启，属目标机运维；与"上传副本清除密钥"无关，但从文档 `:8-10` 措辞看容易被误读为已覆盖密钥安全。

---

## 5. 无法确认（明确标注，不采信任何上游断言）

- **端到端真实性**：本审查全程静态（read/grep/zip 流读取），**未启动服务、未真实调用任何模型接口**。"Key 能连通""模型能生成"未验证；账号欠费等外部状态无法确认。
- **BLOCKER-1 zip 的精确生成方式**：该 PRE-outfit zip 含 `*.bak-*` 文件却被 `build-release.ps1:41` 排除，说明它不是该脚本产物（可能是整目录 `Compress-Archive`/tar）。具体生成命令与操作者**无法确认**，但其含真实密钥是实测事实。
- **BLOCKER-2 "漏网文件"是否曾随某个 zip 外发**：这些文件在当前源目录存在且按规则会进包，但在 BLOCKER-1 那个特定 zip 里 `ABSENT`。是否已随其他产物外发**无法确认**。
- **GitHub 推送范围**：`.agent-teams/`、`.git` 状态与 captain 最终推送的文件清单未提供；是否会把 `_audit\`/`.workbuddy\tmp\` 一并推送**无法确认**。已确认 `.gitignore` 忽略 `config.json`（见前次独立复算），但不能据此推断其他含密钥文件也被忽略。
- **`custom` 内网免 Key**：hint 声称支持，代码未见解析逻辑。是否在 `src/` 其他文件（如 `imagegen.js`/`tts.js`）另有绕过，本次未逐文件穷尽 → 标注为"在 `providers.js` 内不成立，全项目范围无法确认"。

---

## 6. 独立复算 / 证据清单（本人实算，不采信转述）

| 项 | 方法 | 结果 |
|----|------|------|
| `config.json` moments 段 | `ReadAllLines` :159-189 | model=deepseek-reasoner、modelTimeoutMs=180000、useProfiles=true、imageModel=wanx2.1-t2i-turbo |
| 明文密钥位置 | 逐行正则 + masked | `config.json:16/339/389`、`data/settings.json:7`，共 4 处（详见 BLOCKER-2） |
| `moments.html` 模型控件 | grep 全词 | 无 model/导入/hub 控件；仅 `mUseModel`（:173-174/:346/:533） |
| `/api/settings` moments patch | `server.js:3087-3126` 逐行 | 无 `m.model`/`m.modelTimeoutMs`/`m.useProfiles` |
| debug 台入口 | `web/debug.html:485-487` + `:1063-1091` | `moments.model` 等经 `/api/config` 可写 |
| 能力中心 CAPS | `web/models.html:240` | `['chat','image','tts','asr','vision']`，无 moments |
| CAPABILITIES 锁定 | `src/providers.js:135-294` | asr 仅 dashscope、vision 2 家、image 3 家（无 custom/ollama） |
| custom needsKey | `src/providers.js:113-119` + `:551/:565` | 未设 false → 判为需 Key，与 hint `:118` 矛盾 |
| 模型名自定义 | `web/models.html:315-318` + `providers.js:693` | text input + datalist，可自由输入 |
| 打包排除规则 | `build-release.ps1:39-42` + `deploy.ps1:29-31` | 文件级排除，无内容级脱敏 |
| 发布自检密钥项 | `release-check.js:128-134` | 只查存在性；grep 三脚本无 `scan-secrets/scrub/redact` |
| 历史 zip 泄露 | zip 条目流 + 正则 | `config.json` skCount=1 `sk-c1df81***(35)`；含 `*.bak-*` 证明绕过脚本 |
| 漏网进包文件 | 逐文件正则 + 规则比对 | `.bak`/`.bak_*`/`.workbuddy\tmp\*` 等 7+ 文件含真实 key 且 SURVIVES |

---

## 7. 给 captain / 下游修复方的最小动作清单（按阻断级）

1. **先隔离并轮换**：移出 PRE-outfit zip，轮换 `sk-c1df81…` 与两只 `sk-ws-…`、`custom` key；确认是否已推送任何远端。
2. **内容级密钥闸口**：在 `build-release.ps1` 加 `scan-secrets.js --json` 硬失败 + zip 内容扫描；`release-check.js` 增 `--release` 密钥命中项。
3. **清理副本**：删除/清空 `.workbuddy\tmp\config*`、`config.json.bak*`、`_audit\` 快照里的明文 Key；`/XF` 增 `*.bak`、`*.bak_*`。
4. **补 UI（需求 1）**：在 `web/moments.html` 加"朋友圈专用模型"输入/下拉 + `/api/settings` moments patch 增 `model`/`modelTimeoutMs`/`useProfiles`；在能力中心 CAPS 增 moments 或在朋友圈页接入 `/api/hub/import`。
5. **修正承诺（需求 2）**：要么给 custom/ollama 打通 image/asr/vision，要么在 UI 明示"自定义 Key 仅聊天/语音合成可用"；给 `custom` 补 `needsKey:false` 或实现内网免 Key 解析；修正 `config.json:179` 与 `src/moments.js:163` 的"留空"矛盾。
6. **发布前三级审核**：本报告 BLOCKER 未清零前，不应执行"公开发布到 GitHub"。

---

*本报告为独立唱反调结论：三项需求没有一项可以无保留宣布完成。已具备部分如实承认，缺口与已发生泄露按阻断级排序，无法确认处绝不脑补。*
