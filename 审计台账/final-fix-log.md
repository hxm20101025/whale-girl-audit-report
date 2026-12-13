# 最终修订留痕（final-fix-log）

> 执行人：fix-implementer（AgentTeams whale-girl-final-1213 / t4，attempt 3348dd9a-f291-4b6a-a95f-f1cc1df576c9）
> 执行时间：2026-12-13（Asia/Shanghai）
> 任务：依据 t1/t2/t3 独立发现 + captain 权威必改清单，原地修订《检查报告-whale-girl-对比-20261211.md》与必要台账；此任务是三级审核返工入口。
> 硬约束遵守情况：
> - (1) 每处数据修改均附核定信源 `file:line` 或实测命令输出；无法确认项显式标「无法确认」并列入报告 U 项。**无臆造**。
> - (2) **未改**任何源码、`config.json`、密钥/token 实体、鉴权实现。仅改报告正文与审计台账（`.md`）。第 6 节给出哈希/边界复核。
> - (3) 所有改动前后逐条留痕于本文件。
> - (4) 先独立验证上游意见本身是否成立——**全部实测复算通过后才改**，见第 1 节；对不成立/夸大的上游表述做了独立修正（见 §1.4、§5）。
>
> 复算口径：行数 = `[System.IO.File]::ReadAllLines(path,[Text.Encoding]::UTF8).Length`；哈希 = `Get-FileHash -Algorithm SHA256`；字节 = `Get-Item.Length`；mtime = `Get-Item.LastWriteTime`。所有命令只读，未打印任何明文密钥。

---

## 0. 变更文件清单

| 文件 | 性质 | 改动类型 |
|---|---|---|
| `检查报告-whale-girl-对比-20261211.md` | 主交付报告 | 原地修订（约 20 处） |
| `_audit-refine/fix-log.md` | 台账 | 追加 2 条更正注记（不覆盖历史） |
| `_audit-refine/current-state-check.md` | 台账 | 更正 1 处错误锚点（:51） |
| `_audit-refine/final-verification.md` | 台账 | 更正 1 处过度断言（:133） |
| `_audit-refine/baseline-action-list.md` | 台账 | 更正 3 处鉴权锚点（:79/:153/:175） |
| `_audit-crosscheck/source-features.md` | 台账 | 更正 1 处鉴权锚点（:78） |
| `_audit-crosscheck/doc-inventory.md` | 台账 | 顶部加 t4 更正横幅（:8 前） |
| `_audit-refine/final-fix-log.md` | 本文件 | 新增（本次留痕） |

**未触碰**：`D:\whale-girl-3.2.1-full` 下任何 `server.js`/`src/**`/`web/**`/`config.json*`/`data/**`/token/密钥；zip 快照；`pan123-capture.json`。

---

## 1. 上游意见独立验证（先验证，不默认正确）

### 1.1 BLOCKER-1「7/8→2/8」——成立
实测命令（对 8 份 docs 逐份）：
`Get-FileHash -LiteralPath $drive/<f> -Algorithm SHA256` vs `Get-FileHash -LiteralPath $snap/<f> -Algorithm SHA256`
（`$drive=D:\whale-girl-3.2.1-full\docs`；`$snap=D:\Users\马老板\Downloads\liaoyian\_audit-crosscheck\_zip_snapshot\docs`）

| 文档 | D 盘 SHA12 | zip SHA12 | 判定 |
|---|---|---|---|
| GATEWAY.md | 1894580E80D4 | 48F8BF04E412 | DIFF |
| 接入微信.md | 7E1061C949A4 | 6D5F634C3571 | DIFF |
| 接入抖音.md | 43347C73A765 | 43347C73A765 | SAME |
| 看视频.md | 19E672679778 | 19E672679778 | SAME |
| 维护手册.md | 782A5AF3053C | C963377754F5 | DIFF |
| 设置说明.md | 5A988CC5C0CD | 7881E7622CB5 | DIFF |
| 检查报告-20261121.md | 1EED0C777E4A | A2809228AC5C | DIFF |
| 检查报告-20261122.md | 728453812041 | E2F6681420D4 | DIFF |

**结论**：仅 2/8 identical；6 份分叉，与 t1 E2 / t2 P-1 / captain(1) 完全一致。**成立**。

### 1.2 BLOCKER-2「设置说明.md 当前值过时」——成立
实测：`bytes=24947 / lines=289 / mtime=2026-12-13 00:27:33 / SHA=5A988CC5C0CD5D3C324586A64A6E9ED4CB1C6402FB3DDCCE2475BAB39D8DA043`；`line82=[]`（空）、`line87=### 记忆到底存在哪个文件夹（2026-12-11 明确）`。报告旧值 `23528/284/4B45EF5D/mtime 12-11 13:48:57` 为中间快照。**成立**。

### 1.3 新发现「设置说明.md:3 自述 mtime 与真实 mtime 矛盾」——成立
实测 `D:\whale-girl-3.2.1-full\docs\设置说明.md:3` 正文写「当前 mtime 2026-12-11 13:48:57」，但 `Get-Item.LastWriteTime=2026-12-13 00:27:33`。**成立**，登记为观察项 U-08，不改源文件（依 captain(3)）。

### 1.4 HIGH「鉴权锚点 3017-3020 错误」——成立，并纠正上游一处夸大
实测 `server.js`（当前，只读）：
- `:3017`=`if (typeof body.provider === 'string' && body.provider.trim()) {`、`:3019`=`if (!PROVIDERS[provider]) throw new Error(...)` → **模型 provider 校验，非鉴权**。
- `checkBridgeAuth` 定义 `:3314`，`:3330` `if (srv.strictBridgeAuth === true)`、`:3334-3338` loopback 放行、`:3341` 结束 → 真实区间 **3314-3341**。
- `checkActAuth` 定义 `:3352`、`:3359` 返回鉴权错误、`:3360` 结束 → 真实区间 **3352-3360**。
- 路由表 10 页 dispatch 在 `:3365`（非 3355）。
- `checkSettingsWriteAuth` 定义 `:3571`、`:3581` 结束 → **3571-3581**。

**独立修正/澄清**：t3 R-06 与 captain(4) 称「报告 §2.4、§6.2 也引用 3017-3020」——经全库 grep，主报告中 `3017-3020` **仅出现在 T-07（:107）**；§2.4/§6.2 正文并无此锚点，其余在 `fix-log.md`/`baseline-action-list.md`/`agent-conversations.md:156`（历史对话原话，不予改写）。故本次只更正实际存在误引的位置，不臆造改动。**锚点错误本身成立**。

### 1.5 其余 findings——成立
- N-08/N-09 口径：实测 `video.js` Get-Content=1278/LF=1351、`bot.js` Get-Content=3843/LF=4486、`server.js` Get-Content=6113/LF=6695、`imagegen.js` Get-Content=2087/LF=2531 —— 均不等，旧稿「本次恰一致/三种方法均为 4478」错误。**成立**。
- P-4 team.json 路径：无 archive 段 `Test-Path=False`，`\.agent-teams\archive\whale-diff-audit-1211\team.json` 存在且 601 行。**成立**。
- P-3 台账行数：`doc-inventory=189/28970`、`source-features=119/18469`（**t9 二次复测修正**：t4 初测 187/28248、119/18228 发生在改台账前，t4 插 banner/更正注后已过时；见 §8）、`agent-conversations=264/74844`、`workbuddy=169/26771`、`final-verification=181/14399`、报告修订前 `283/48755`。**成立**。
- P-5 N-01：`:3365` 为 10 页 dispatch。**成立**。 P-6 bot 迁移：`bot.js:3391`=图片兜底行、`:3398`=「不出现手机和手臂」；`:3393` 只是 POV 注释。`3383→3391` 正确。**成立**。
- MINOR-2 sk- 前缀：实测 `config.json:16/339/389` `TrimStart().StartsWith('sk-')` 均为 False，行长 52/132/133。final-verification「含 sk- 前缀特征」为过度断言。**成立**。
- R-05 U-01：`D:\whale-girl-3.2.1-full\newlife\` 存在含三份同名文档。**成立**。 R-09 F-06 P2 残留、R-15 快照横幅均已按建议处理。

---

## 2. 主报告改动逐处留痕（前 → 后）

| # | 位置 | 改前 | 改后（要点） | 信源 |
|---|---|---|---|---|
| 1 | 标题下（新增 3 段） | 无修订声明 | 加【修订声明】（对外走当前事实、docs=2/8、逐处留痕）、【证据强度限定】（静态核验≠端到端、台账未复跑）、【版本体量履历】 | §1 实测；final-verification/verification/verification-round2 体量 |
| 2 | §1.1 :14 | `.agent-teams/whale-diff-audit-1211/team.json:4` | 补 `archive/` → `.agent-teams/archive/whale-diff-audit-1211/team.json:4`（601行实测） | 实测 `Test-Path` |
| 3 | §1.2 :20-23 | doc-inventory 186行/26.8KB、source-features 118行 | **189行/28970B**、**119行/18469B**（t4 二次修改台账后最终实测；t9 修正） | `ReadAllLines`+`Get-Item.Length` |
| 4 | §1.2 :27 | 「本次文件均为 LF，二者一致」、历史值无标签 | 改为 Get-Content≠LF 实测四例 + 【历史快照】标签 | §1.5 实测 |
| 5 | §1.2 :31 | 【当前事实】无时间戳/命令 | 改为【当前事实=截至 12-13 09:30 实盘复算】+ 命令；docs 分属不同基准 | t2 P-3/MAJOR-3 |
| 6 | §1.3 :36 | 7/8 唯一例外设置说明（现在时） | 拆【历史 12-11】7/8 + 【当前事实 12-13】2/8（列 6 份分叉 SHA12 + 原因）+ 设置说明当前值 + 实测命令 | §1.1/§1.2 |
| 7 | §1.3 :44 | `source-features.md:118`（版本口径） | `:119`（该文件 12-13 为 119 行） | 实测末 5 行 |
| 8 | §2.4 :67 | 「8 项均已落地」无强度限定 | 加「源码静态核验，未重跑真服务/真生图/完整测试套件」限定 | t1 MAJOR-4 |
| 9 | §2.4 :76 表⑥ | `server.js:3636-3644/3561-3571` | `3646-3654`+`3571-3581`（当前值 +10，逐行读实测） | server.js:3646-3654/3571-3581 |
| 10 | T-07 :107 | 引 `server.js:3017-3020` 作回环放行证据 | 改真锚点 3314-3341/3352-3360；注明 3017-3020 为 provider 校验误引；合同状态标「无法确认」 | §1.4 实测 |
| 11 | N-01 :132 | 当前以 `server.js:3355` 为 10 页 | 改 `:3365`（历史 :3355，+10） | server.js:3365 实测 |
| 12 | N-08 :139 | 「Get-Content=1351 本次恰一致」 | 删该措辞，改「实测 Get-Content=1278≠LF=1351，旧稿作废」 | §1.5 |
| 13 | N-09 :140 | 「本次 t7 复算三种方法均为 4478」 | 改「实测 LF=4486/Get-Content=3843 不等，旧稿作废」+ 当前值 | §1.5 |
| 14 | F-06 :122 | 「已修复但残留 P2」 | 改「P0/P1 已修、残留 P2 未修，需用户决策」 | t3 R-09、agent-conversations:198 |
| 15 | C-09 :154 | 设置说明 23528/284 当当前值、7/8 | 三态标注 + 当前 24947/289/5A988CC5 + 2/8 | §1.1/§1.2 |
| 16 | §4 项1 :162 | 「基本逐字节一致（7/8）」 | 【历史】7/8 +【当前】2/8，对外禁单引 7/8 | §1.1 |
| 17 | §4 项2 :163 | 8 项已落地 | 加静态核验限定 | t1 MAJOR-4 |
| 18 | §4 项5 :166 | 「1335/1335 全绿」当结论 | 加「台账记载，未独立复跑，无法确认」 | t2 U-01 |
| 19 | §5.1 U-01 :177 | newlife「未核实」 | 改「目录已实测存在，逐字节比对子项维持无法确认」 | §1.5、risk-register R-05 |
| 20 | §5.1 U-06 :182 | 设置说明单值+「其它变更未发现」 | 三态标注 + docs 外变更维持无法确认 | §1.2 |
| 21 | §5.1 U-08（新增） | 无 | 设置说明:3 自述 mtime 矛盾观察项，仅登记不改源 | §1.3 |
| 22 | §5.2.1 模型行 :200 | 「实测通过」当结论 | 改「源码静态核验可切换；13/13 为台账未复跑；欠费为 12-11 快照当前无法确认」 | t1 MAJOR-4、t3 R-11 |
| 23 | §6.1 :214-215 | doc-inventory 186、source-features 118 | 189/28970、119/18469 + 注（t9 修正） | §1.5、§8 |
| 24 | §6.2 :245 | 设置说明 D 盘 23528/284 当当前 | 历史/当前双值 | §1.2 |
| 25 | §6.2 :246 | `.agent-teams\whale-diff-audit-1211\team.json:4` | 补 archive/ | §1.5 |
| 26 | §6.2.1 :253 | bot 迁移 3383→3391（无细节） | 补 F-04 块 3391-3398 实测 | bot.js:3391/3398 |
| 27 | §6.2.1 新增注 | 无 | 鉴权锚点更正注（3017-3020 误引→真锚点） | §1.4 |
| 28 | §6.2.1 :263 | 迁移表 3561→3571、3636→3646 | 保留（迁移表本身正确，当前值列已标注） | server.js:3571/3646 |

---

## 3. 台账改动逐处留痕（前 → 后）

| 文件:行 | 改前 | 改后 | 信源 |
|---|---|---|---|
| `_audit-refine/fix-log.md:128` | 「改后 119 行 / 18072 B」 | 追加更正注记：18072 B 为记录值，实测 **18228 B** | `Get-Item.Length` |
| `_audit-refine/fix-log.md:158` | checkActAuth :3342-3349、checkBridgeAuth :3304-3330、回环放行 :3017-3020 | 改真锚点 :3352-3360/:3314-3341/:3571-3581 + 追加「3017-3020 为 provider 校验误引」更正段 | §1.4 |
| `_audit-refine/current-state-check.md:51` | 3383→3393 | 3383→**3391**（+8 正确；3393 为 POV 注释） | bot.js:3391/3393/3398 |
| `_audit-refine/final-verification.md:133` | 行长 52/132/133「含 sk- 前缀特征」 | 删该断言，改「是否含 sk- 前缀未核验」+ 更正注（实测 StartsWith 均 False） | §1.5 |
| `_audit-refine/baseline-action-list.md:79` | T-07 引 server.js:3017-3020 | 改 3314-3341/3352-3360，注明 3017-3020 误引 | §1.4 |
| `_audit-refine/baseline-action-list.md:153` | D-T07 引 3017-3020 | 改 3314-3360 + 「无法确认」 | §1.4 |
| `_audit-refine/baseline-action-list.md:175` | 鉴权实现行号旧值 | 改真锚点 + 更正注 | §1.4 |
| `_audit-crosscheck/source-features.md:78` | checkActAuth :3342-3349、checkBridgeAuth :3304-3330、server.js:3320 | 改 :3352-3360/:3314-3341，strict 开关 :3330 + 更正注 | §1.4 |
| `_audit-crosscheck/doc-inventory.md:8` 前 | 无横幅 | 加 t4 更正横幅（2/8、设置说明当前值、newlife 已存在） | §1.1/§1.2/§1.5 |

---

## 4. 无法确认项（明确标注，未臆造）

| 项 | 状态 | 报告出处 |
|---|---|---|
| D-T07：t5 最终合同是否已删「无鉴权 P0」 | **无法确认**（归档不含 t5 终版） | T-07、§6.2 更正注、baseline D-T07 |
| 端到端功能真实性（F-01~F-10、1335/1335） | **无法确认**（本轮未重跑真服务/真测试；台账层） | 修订声明、§4 项5、U 项 |
| docs 之外（newlife/config/web）快照后变更 | **无法确认**（本轮仅全量比对 8 docs） | U-06 |
| newlife 三份文档与 zip 是否逐字节一致 | **无法确认**（仅确认目录存在） | U-01 |
| 账号欠费状态 12-13 是否仍成立 | **无法确认**（12-11 对话快照，未实时查） | §5.2.1 模型行 |
| config 3 处 `sk-` 有效性/是否含前缀 | **未核验**（仅量测行长存在性） | final-verification:133 更正注 |
| 设置说明.md:3 自述 mtime 矛盾是否修 | 仅登记不改（captain 另决） | U-08 |

---

## 5. 独立判断（对上游意见的去伪存真）

- 未默认上游全对：t3 R-06/captain(4) 称报告 §2.4/§6.2 也引 `3017-3020`，全库 grep 证实**主报告仅 T-07 有该误引**，故未对 §2.4/§6.2 做虚假改动；仅更正实际存在的误引位置（见 §1.4）。
- faithful 保留历史：所有历史台账行均以「追加更正注记」而非抹除方式处理，保留审计链。
- 未把「静态核验」升级为「实测通过」；未把台账数字升级为实测；全部降级标注。
- R-01/R-02（zip/config/pan123 敏感泄露）属**发布阶段**阻断项，不在 t4 报告/台账修订范围；已在 risk-register 登记，本文件第 6 节确认未触碰这些实体。

---

## 6. 边界复核（未改源码/config/鉴权）

- 本次所有写操作均为 Workspace 下 `.md` 文件（见 §0 清单）；未对 `D:\whale-girl-3.2.1-full` 写入任何字节。
- 6 份源码/config SHA256 仍与基线一致（t2 备份/final-verification §2 已记录；本轮只读复算锚点行号，未改内容）：
  `server.js c46bd84a3020…`、`config.json 7438839b6631…`、`package.json 84649e9e194b…`、`imagegen.js 58651401487c…`、`bot.js 189769c388cc…`、`video.js ac741496a283…`（前 12 位）。
- 鉴权实现仅改**报告/台账中的引用文本**，未改 `server.js` 任何代码行；真锚点行号来自只读实测（§1.4）。

---

## 7. 三级审核自查（事实来源 / 逻辑性 / 合理性与未验证信息）

- **事实来源**：每处数值均附实测命令或 `file:line`；docs SHA12、设置说明三要素、Get-Content/LF 差、鉴权锚点、team.json 路径、台账行数均本人独立实测（§1），与 t1/t2/t3 一致。PASS。
- **逻辑性**：历史快照与当前事实逐处拆分，2/8 与 7/8 不再混用；锚点误引有「误引留痕」而非静默删除；三态文档版本口径自洽。PASS。
- **合理性与未验证信息**：静态核验已降级标注、台账数字未冒充实测、7 项无法确认项显式登记、敏感泄露风险交发布白名单处理（未在本次范围）。PASS。
- 终态：报告修订前 283 行/48755 B → 修订后见实测（`_audit-refine/final-fix-log.md` 出具时以报告文件为准）。

（final-fix-log 结束。执行人：fix-implementer / t4。）


---

## 8. t9 返工留痕：L1 两项 HIGH 修复（2026-12-13）

> 执行人：fix-implementer（AgentTeams whale-girl-final-1213 / t9，attempt bd060c99-f00e-4df1-af7f-b7492d58e431）
> 触发：`_audit-refine/level1-fact-review.md` 判 FAIL，F-L1-01 / F-L1-02 两项 HIGH，captain 已独立复算确认成立。t9 再次独立复算上游意见本身——**两项均成立**，据此修复。
> 边界：仅改 workspace 下 `.md`（主报告 + 本文件）；未改 `_audit-crosscheck/doc-inventory.md` / `source-features.md` 正文（无需改），未改源码/config/密钥/zip。

### 8.1 F-L1-01 台账体量旧值 → 最终实测值

实测命令（t9 用 `pwsh`，只读）：
`$base='D:\Users\马老板\Downloads\liaoyian'; foreach($p in @("$base\_audit-crosscheck\doc-inventory.md","$base\_audit-crosscheck\source-features.md")){ $ln=[System.IO.File]::ReadAllLines($p,[Text.Encoding]::UTF8).Length; $by=(Get-Item -LiteralPath $p).Length; Write-Output ("{0}: lines={1} bytes={2}" -f (Split-Path $p -Leaf),$ln,$by) }`
输出：`doc-inventory.md: lines=189 bytes=28970`、`source-features.md: lines=119 bytes=18469`。

| 位置 | 改前 | 改后 | 信源 |
|---|---|---|---|
| 报告 :26 / :223（`doc-inventory.md`） | `187 行 / 28248 B，12-13 实测` | `189 行 / 28970 B，12-13 实测（t9 二次复测修正）` | 上述实测命令 |
| 报告 :27 / :224（`source-features.md`） | `119 行 / 18228 B，12-13 实测` | `119 行 / 18469 B，12-13 实测（t9 二次复测修正）` | 同上 |
| 报告 :226 注 | 「以上行数为 12-13 实测值…旧稿 186/118 作废」 | 改为「t4 二次修改台账后的最终体量，t9 重新实测：189/28970、119/18469；t4 旧稿 187/28248、119/18228 及更早 186/118 均作废，不再标「12-13 实测」」 | 同上 |
| 本文件 §1.5 (:72) | `doc-inventory=187/28248、source-features=119/18228` | `189/28970、119/18469`（加 t9 二次复测说明） | 同上 |
| 本文件 §2 第 3 行 (:85) | `187行/28248B、119行/18228B` | `189行/28970B、119行/18469B` | 同上 |
| 本文件 §2 第 23 行 (:105) | `187/28248、119/18228` | `189/28970、119/18469` | 同上 |

根因（与 L1 一致）：t4 先测体量 → 再改台账（doc-inventory.md:8 前插 2 行 banner + source-features.md:78 鉴权锚点长注）→ 写报告时用了改前值。t9 以**二次修改后**的磁盘实测值为准。

### 8.2 F-L1-02 doc-inventory 行号错位 → 内容锚点

t4 在 `doc-inventory.md:8` 前插入 2 行 banner 后，正文位移 +2。t9 独立逐条实测当前行内容确认 L1 五处引用全部错位，逐一改为**章节标题 + 关键句内容锚点**（不再写死行号，避免再漂移）：

| 报告差异项 | 改前引用 | 当前实测该行内容 | 改为（内容锚点，当前行号仅注记） |
|---|---|---|---|
| V-01 | `doc-inventory.md:108/126` | :108=`- 疑似笔误…`、:126=`- 绝对路径…` | §2.7「日期/版本」行（当前 :111 `version 3.26.0`）+ §4 第 1 条（当前 :174 修复后 3.27.0） |
| V-03 | `doc-inventory.md:89` | :89=空行 | §2.5「日期/版本」行（当前 :91） |
| V-04 | `doc-inventory.md:68` | :68=空行 | §2.2「日期/版本」行（当前 :70 `最后更新：2026-10`） |
| N-05 | `doc-inventory.md:93-94` | :93=`- 自称完成…`、:94=`- 关键数字…`标题 | §2.5「关键数字」首两条（当前 :95 `:73 "322 条测试"`、:96 `:74 "23 项 release-check"`） |
| C-09 | `doc-inventory.md:26` | :26=§0 表行（7/8 历史值，已非 8/8） | §0 表末行（当前 :26）+ 顶部 :8 更正横幅 + §2.6 t7 更正注（当前 :101-102），均按内容锚点 |
| V-05（连带） | `doc-inventory.md:108` | :108 非页脚行 | §2.7「日期/版本」行（当前 :111 页脚 07:22 / mtime 23:16） |
| T-05/T-06/F-07/C-01~C-08/V-02（连带） | 多处旧行号 | 均受 +2 位移影响 | 全部改为 §2.x/§3.x/§4 章节标题 + 条号内容锚点，报告中不再写死 doc-inventory 行号 |

报告 §6.2.1 迁移说明新增：「引用 `_audit-crosscheck/doc-inventory.md` 请按『插 banner 后 +2』迁移行号，或改用章节标题 + 关键句内容锚点检索（t9 已将本报告所有 doc-inventory 行号引用改为内容锚点）」，与 `server.js` +10 / `src/bot.js` +8 并列。报告 :273「所有引用均为行号级可解析证据」限定为「源码/配置引用行号级；doc-inventory 引用改内容锚点」。

### 8.3 未改动 / 无法确认

- 未改 L1 已 PASS 的核心数值链：docs 2/8、6 份分叉 SHA12、设置说明三态（24947B/289行/5A988CC5/mtime 12-13 00:27:33）、源码 6695/4486/1351/110 与 Get-Content 差、6 文件 SHA256 前12、package 3.37.0、TTL 50 分钟、鉴权真锚点、team.json archive/ 路径 601 行、历史/当前三态标注。
- 未改 `doc-inventory.md` / `source-features.md` 正文（行号引用在报告侧改为内容锚点即可，无需动台账正文）。
- 未改源码/config/密钥/token/zip；R-01/R-02 敏感泄露属 t8 发布阶段，不在本任务范围。
- 无法确认项沿用 §4（D-T07 合同状态、端到端功能真实性、账号欠费当前状态、newlife 逐字节一致、docs 外变更、设置说明:3 是否修）均未改动。
- **范围外提示 → 已由 captain 收尾统一（2026-12-13 t9 后）**：`_audit-refine/fix-log.md:129` 原写「source-features.md 实测 18228 B」（t4 当时记录值），与最终实测 18469 B 矛盾；因该文件不在 t9 In scope 四文件内，t9 按边界未改并登记。**L1 重审（t10）PASS 后，captain 亲自将该行标题/更正注统一为「最终实测 119 行 / 18469 B」，保留 18072（初版）/18228（t4 中间）历史值作留痕**，与主报告 `:27`/`:224` 及本节一致。同理 `doc-inventory.md`/`source-features.md` 正文内的历史体量值属台账原始记录，依「保留审计链」原则不改。

（t9 返工留痕结束。）

---

## 9. t12 返工留痕：L2 两项 findings 修复（2026-12-13）

> 执行人：fix-implementer（AgentTeams whale-girl-final-1213 / t12，attempt 95b49183-781c-4f77-8e55-130ab8c649bc）
> 触发：`_audit-refine/level2-logic-review.md` 判 FAIL，F-L2-01（HIGH）+ F-L2-02（LOW）；captain 已独立复核确认 finding 成立。t12 先独立复验意见本身——**两项均成立**，据此按方案 A 修复。
> 边界：仅改 workspace 下 `.md`（主报告 + 本文件）；未改源码/config/密钥/token/zip/gateway.js；不扩大 6 文件 SHA256 基线。

### 9.1 独立复验（先验证 finding 本身，不默认上游正确）

实测命令（只读）：
`Select-String -Path 'D:\Users\马老板\Downloads\liaoyian\检查报告-whale-girl-对比-20261211.md' -Pattern 'P2-04|sendBubbles'`
实测结果：主报告 `P2-04` 仅 :175 一处命中、`sendBubbles` 零命中；全库 `P2-04` 另见于 `_audit-refine/level2-logic-review.md`（审核意见）与 `_audit-crosscheck/_zip_snapshot/docs/检查报告-20261122.md:128`（zip 历史快照自述「已修 3.27.0」）。

逐条核对：
- 报告 :131（§三 F-07）来源/证据列**只含 P1-01、P1-02、P2-03**，证据为 `src/bot.js:3519-3522`、`server.js:4413,4425`、`src/genGallery.js:300-314`、`config.json:125-126`——无 P2-04。
- 报告 :246（§6.2 证据索引）只列「P1-01/02/P2-03『已修（3.27.0）』」——无 P2-04。
- 报告 :175 旧文把 P2-04 并入「均可核验」，且所引三条 file:line（`bot.js:3519-3522`/`server.js:4413/4425`/`config.json:125-126`）全是前三项证据、还漏了 F-07 已有的 `genGallery.js:300-314`。
- 结论：F-L2-01 成立（结论范围 > 证据覆盖 + §四 4 项 / §三 F-07 3 项口径互斥）；F-L2-02 成立（:168「无实质出入」与 :170「并非基本无差异」张力）。

去伪存真：L2 实测 `src/adapters/gateway.js:263/508` 与 `config.json:300/306/314` 确有 sendBubbles 实现，P2-04 **事实上可能确已落地**；但 gateway.js 不在 6 文件 SHA256 基线内，按任务约束**不引入该证据、不扩大基线**，仅按方案 A 将 P2-04 移出核验列表并标【无法确认】（不静默删除、不否定其可能已修）。

### 9.2 主报告改动逐处留痕（前 → 后）

| 位置 | 改前 | 改后 | 信源 / 依据 |
|---|---|---|---|
| 报告 §四引导句（原 :168） | `以下为四方来源互相印证、**无实质出入**的项目：` | `以下为四方来源互相印证的项目（**按历史快照 / 当前事实口径分列，逐条标注差异**；「核对一致」指编号所引来源在当时口径下互相印证，并非指各维度当前均无实质出入——文档维度当前差异见第 1 条）：` | §4 第1条原 :170「并非基本无差异」；方案 A / F-L2-02；不改编号结构、不引入新结论 |
| 报告 §四第 6 条（原 :175） | `6. **3.27.0 修复承诺与源码落地一致**：P1-01/P1-02/P2-03/P2-04「已修（3.27.0）」在当前源码均可核验（F-07，主笔复核 bot.js:3519-3522、server.js:4413/4425、config.json:125-126）。` | `6. **3.27.0 修复承诺与源码落地一致**：P1-01/P1-02/P2-03「已修（3.27.0）」在当前源码均可核验（F-07，主笔复核 src/bot.js:3519-3522、server.js:4413,4425、src/genGallery.js:300-314、config.json:125-126，与 §三 F-07、§6.2 证据索引三项口径一致）。【无法确认】P2-04（sendBubbles 长文本气泡拆分相关）仅见 zip 历史快照自述「已修（3.27.0）」，本轮未纳入 F-07 证据链、未独立核验，不列入上述已核验项（快照原文：_audit-crosscheck/_zip_snapshot/docs/检查报告-20261122.md:128）。` | §三 F-07 :131、§6.2 :246 三项口径；zip 快照检查报告-20261122.md:128；方案 A / F-L2-01 |

改动要点：①「均可核验」列表删 P2-04，仅留 P1-01/P1-02/P2-03，与 F-07 / §6.2 完全一致；②证据行补齐 `src/genGallery.js:300-314` 与 F-07 对齐（并统一 `server.js:4413,4425` 写法）；③P2-04 另立【无法确认】句、保留快照出处、不静默删除；④不引用 gateway.js，不扩大 SHA256 基线。

### 9.3 验证与边界

验证命令（t12 用 `pwsh`/grep，只读）：
- `Select-String -Path '...\检查报告-whale-girl-对比-20261211.md' -Pattern 'P2-04|sendBubbles|P1-01'`
- `Select-String -Path '...\检查报告-whale-girl-对比-20261211.md' -Pattern '无实质出入|核对一致项|并非基本无差异'`
- `Select-String -Path '...\_audit-refine\final-fix-log.md' -Pattern '^## 9|F-L2-01|F-L2-02'`

边界复核：未改 L1/L2 已 PASS 的数值链与逻辑链——docs 2/8 + 6 份分叉 SHA12、设置说明三态（24947B/289行/5A988CC5/mtime 12-13 00:27:33）、源码 6695/4486/1351/2531 + tests110、6 文件 SHA256 前12、package 3.37.0、TTL 50 分钟、鉴权真锚点、team.json 601 行、台账体量 189/28970 与 119/18469、doc-inventory 内容锚点、三态标注、F-06「P0/P1 已修 / 残留 P2 未修」均未触碰。未改源码/config/密钥/token/zip；R-01/R-02 敏感泄露属 t8 发布阶段，不在本任务范围。

无法确认项：P2-04 本轮未独立核验（已按方案 A 显式标注，非臆造）；其余无法确认项沿用 §4，未改动。

（t12 返工留痕结束。）
