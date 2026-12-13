# 事实来源与核定信源核查（fact-source-audit）

> 生成时间：2026-12-13（Asia/Shanghai）
> 核查者：fact-source-checker（AgentTeams whale-girl-final-1213 / t2）
> 性质：**独立只读核查**。本核查未修改任何源文件、D 盘文档、config、密钥或台账；唯一写入为本文件（核查产出）。
> 核查对象：`检查报告-whale-girl-对比-20261211.md`（283 行）、`_audit-crosscheck/` 四份台账、`_audit-refine/` 各日志中声明的数据/事实断言。
> 实测对象：`D:\whale-girl-3.2.1-full`（下称 D 盘）与 `_audit-crosscheck/_zip_snapshot`。

## 0. 核查口径

按团队约定信源优先级逐条核验：**源码本体(file:line) > package.json/CHANGELOG > 实际运行/实测命令输出 > 带 mtime+hash 的快照 > 对话台账**。
- 实测命令一律为只读：PowerShell `[System.IO.File]::ReadAllLines(...,UTF8)` 计行、`Get-FileHash -Algorithm SHA256`、`Get-Item.LastWriteTime`、`Get-ChildItem` 计数。未读取/引用任何明文 Key。
- 严格区分【历史快照 12-11】与【当前事实 12-13】：报告正文多处把 12-11 取值写成现在时，是本次核查的重点问题区。
- 结论分级：**PASS**=引用可解析且数值与实测一致；**P-n（问题）**=引用不可解析 / 数值与实测不一致 / 时点标注缺失；**U-n（无法确认）**=超出只读实测能力或属对话台账层、无法独立复现。

---

## 1. 通过清单（PASS — 引用可解析 + 数值与 12-13 实测一致）

| # | 断言（报告出处） | 核定信源 | 实测结果 | 判定 |
|---|---|---|---|---|
| P-01 | 版本 `package.json:3`=3.37.0（报告 :37/:91/:223） | `D:\whale-girl-3.2.1-full\package.json:3` | `"version": "3.37.0",`，文件 34 行 | ✅ PASS |
| P-02 | 根 `CHANGELOG.md:3`=3.37.0、167533 B、mtime 2026-11-29（:91/:224） | `D:\whale-girl-3.2.1-full\CHANGELOG.md:3` | `## 3.37.0`，167533 B，mtime 2026-11-29 15:39:34 | ✅ PASS |
| P-03 | 【当前事实】server.js=6695 行 / 338768 B（:29/:252/:231 历史值 6685/337737） | `server.js` | 6695 行、338768 B、mtime 2026-12-12 11:03:32 | ✅ PASS（当前值对；历史值另见 P-1） |
| P-04 | 【当前事实】src/bot.js=4486 行 / 267574 B（:29/:253） | `src\bot.js` | 4486 行、267574 B、mtime 2026-12-12 12:18:53 | ✅ PASS |
| P-05 | src/video.js=1351 行 / 57163 B，无漂移（:139/:230/:254） | `src\video.js` | 1351 行、57163 B、mtime 2026-12-10 15:34:03 | ✅ PASS |
| P-06 | 【当前事实】tests\*.test.js=110 个（:29/:244/:255） | `tests\` 目录实测 | 110 个 `*.test.js` | ✅ PASS |
| P-07 | 50 分钟 TTL = `50*60*1000`，行号未漂移（:125/:199/:228） | `src\bot.js:64` | `const VIDEO_STATE_TTL_MS = 50 * 60 * 1000;`（另 :2562 引用同一常量） | ✅ PASS |
| P-08 | 称呼两步证据 VOCATIVE_CMD 原 :717 → 当前 :725（+8）（:198） | `src\bot.js:725` | 行 725 为 `const VOCATIVE_CMD = /^(?:画一张…/;`，:717 为历史修复注释 | ✅ PASS |
| P-09 | 模型可控 `model: img.i2iModel||img.model||DEFAULT_I2I_MODEL`、`size: img.size||DEFAULT_SIZE`（:119/:225） | `src\imagegen.js:2377/2379`（块 :2376-2380） | 两行与断言逐字一致 | ✅ PASS |
| P-10 | `config.json:125-126` burstTimes:12 / burstSeconds:60（:123/:240） | `config.json:125/126` | `"burstTimes": 12,` / `"burstSeconds": 60,` | ✅ PASS |
| P-11 | `config.json:563-564` provider=dashscope / model=""（:119/:239） | `config.json:563/564` | `"provider": "dashscope",` / `"model": "",` | ✅ PASS |
| P-12 | config 明文 Key 行 16/339/389（:6/:179/:260） | `config.json:16/339/389` | 三行均存在且为 key 类字段（仅测存在性，未读明文） | ✅ PASS |
| P-13 | 图片删除/改名接口 `server.js:4413/4425`→当前 +10=4423/4435（:123/:242/:252） | `server.js:4423/4435` | `/api/image/delete`、`/api/image/rename` 均命中 | ✅ PASS |
| P-14 | `bot.js:3519-3522`→+8 的 names:[] 修复注释（:123/:241） | `src\bot.js:3527` | `// 以前这里传的是 names: []…` | ✅ PASS |
| P-15 | `src/genGallery.js:300-314` 导出含 rename（:123/:243） | `src\genGallery.js:300/314` | `module.exports = {` … `rename,` | ✅ PASS |
| P-16 | `shotKindOf()`=`src/imagegen.js:906`（:72/:120/:225） | `src\imagegen.js:906` | `function shotKindOf(scene, {...}) {` | ✅ PASS |
| P-17 | Key 借家防护 `src/imagegen.js:1614-1683`（:78） | `src\imagegen.js:1614/1683` | `function imageKeyInfo(...)` 起止，块存在 | ✅ PASS |
| P-18 | 场景参考图 `src/personaScenes.js:108/132`（:73） | `src\personaScenes.js:108/132/256` | :108 `list()`、:132 `save()`、:256 `matchIn()` 均存在 | ✅ PASS |
| P-19 | F-01 tgt 可执行代码零命中，仅 :2858 历史注释（:117） | `server.js:2866-2935`（+10 后） | 该区间 `\btgt\b` 仅 :2868 一处注释命中，可执行代码零命中 | ✅ PASS |
| P-20 | 写鉴权 `checkSettingsWriteAuth`=:3571，GET 无鉴权/POST 鉴权（:76/:121） | `server.js:3571/3646/3650` | 定义于 :3571；调用点 :3650/3709/3741/3800；:3646 `/api/settings` | ✅ PASS |
| P-21 | web 页面 10 个（:132/N-01） | `web\` 实测 | 10 个 `*.html` | ✅ PASS |
| P-22 | config.json=582 行（source-features:5） | `config.json` | 582 行 | ✅ PASS |
| P-23 | newlife 备份 CHANGELOG=3.4.0（:92/:236） | `newlife\_backup-3.4.0\CHANGELOG.md:3`（D 盘 + zip 双份） | 两份均 `## 3.4.0` | ✅ PASS |
| P-24 | team.json:245=`Get-Item`（:14） | `.agent-teams/archive/whale-diff-audit-1211/team.json:245` | `"command": "Get-Item _audit-crosscheck/agent-conversations.md",` | ✅ PASS（内容对，路径见 P-4） |
| P-25 | 台账引用行 agent-conversations :41/:46/:52/:65/:66/:83/:210/:225/:233/:261（多处） | `_audit-crosscheck\agent-conversations.md` 对应行 | 逐行读取，内容均与断言（0x00 破损3451/3431B、t3/t4 描述、C4 撤回、D1/D9 等）一致 | ✅ PASS |
| P-26 | 台账行数 agent-conversations=264、workbuddy=169（:212/:213） | 实测 | 264 / 169 | ✅ PASS |
| P-27 | 6 份源码/config SHA256 与 t2 备份逐一一致（:258） | `server.js/config.json/package.json/imagegen.js/bot.js/video.js` 实测 SHA256 | C46BD84A3020 / 7438839B6631 / 84649E9E194B / 58651401487C / 189769C388CC / AC741496A283，与 current-state-check §1.1、fix-log §3.1 前12位一致 | ✅ PASS |
| P-28 | 8 项功能均已落地（:67-78、:163、current-state-check §6） | 逐项 file:line（P-07～P-20 覆盖） | 8 项核心行全部命中，无退化 | ✅ PASS |
| P-29 | §6.2.1 server.js 行号迁移表 3355→3365/2856→2866/3561→3571/3636→3646/4413→4423/4425→4435（:252） | `server.js` 实测 | 3365=web 路由 10 页 dispatch；2866=generateChatImage 注释；3571=鉴权定义；3646=/api/settings；4423/4435=图片接口 — 全部命中 | ✅ PASS |
| P-30 | zip 快照 `设置说明.md`=21337 B/262 行、SHA `7881E762…B52`、:82=`## 魔咒 admin`（:36/:154/:245） | `_audit-crosscheck\_zip_snapshot\docs\设置说明.md` | 21337 B、262 行、SHA 7881E762…C4B52、:82=`## 魔咒 admin` | ✅ PASS（快照值对；D 盘当前值见 P-2） |

---

## 2. 问题清单（P — 需返工，每条带 file:line 或「无法确认」标注）

### P-1【HIGH】「8 份 docs 7/8 逐字节一致」为 12-11 历史快照，被写成当前事实，且当前实测已不成立
- 断言位置：`检查报告-whale-girl-对比-20261211.md:36`（§1.3）、`:154`（C-09）、`:162`（§4.1）、`:212`（§6.1 隐含）、`_audit-crosscheck/doc-inventory.md:10/24/26/174`。
- 断言原文：「D 盘 8 份文档与 zip 内对应文件 7/8 逐字节一致，唯一例外 = 设置说明.md」。
- 实测（2026-12-13，SHA256 全量比对 D 盘 `docs\` vs `_zip_snapshot\docs\`）：**仅 2/8 一致**（接入抖音.md=43347C73、看视频.md=19E67267）；**6 份不一致**：GATEWAY.md、接入微信.md、维护手册.md、设置说明.md、检查报告-20261121.md、检查报告-20261122.md（D 盘 mtime 均为 2026-12-13 00:22–00:27）。
- 原因：t4 修复阶段（fix-log §1.1–1.6）改动了上述 6 份文档。报告 §6.3 虽记载了这些修复，却未回写 §1.3/§4 的「7/8」结论。
- 判定：7/8 在【历史快照 12-11】成立；【当前事实 12-13】为 2/8。报告缺少时点标注，且与本报告 §6.3 自述相互矛盾。**须改为「【历史快照 12-11】7/8；【当前事实 12-13】2/8（仅接入抖音/看视频一致，其余 6 份经 t4 修复改动）」**。

### P-2【HIGH】`设置说明.md`「当前值」实为 12-11 中间版，12-13 实测已再次改变
- 断言位置：`检查报告-whale-girl-对比-20261211.md:36/:154/:182/:245`（C-09/U-06/§6.2），及 `doc-inventory.md:10/26/100/174`。
- 断言：「D 盘 `docs\设置说明.md` = 23528 B / 284 行 / mtime 2026-12-11 13:48:57 / SHA-256 `4B45EF5D…E98E`，首差 line 82 = 新增记忆存储章节」。
- 实测（2026-12-13）：D 盘该文件 = **24947 B / 289 行 / mtime 2026-12-13 00:27:33 / SHA-256 `5A988CC5…DA043`**；line 82 现为空行，「记忆到底存在哪个文件夹」已移至 **line 87**；与 zip 的**首差已前移至 line 3**（t4 新增的版本标注行）。
- 判定：23528/284/4B45EF5D 是【历史快照 12-11 13:48:57】的值，正确；但报告在 §6.2「主笔独立复核」与 C-09「当前事实」语境下反复以现在时呈现，且与 §6.3 自述「改后 289 行 / 24947 B」直接冲突。**须把三组值分别标注历史快照（23528/284/4B45EF5D）与当前事实（24947/289/5A988CC5），并更新首差行号**。

### P-3【MEDIUM】报告与台账多处自声明行数已过时（报告 283 行、doc-inventory 187 行、source-features 119 行）
- 断言位置：`检查报告-whale-girl-对比-20261211.md:212`（doc-inventory 186 行）、`:213`/`:215`（source-features 118 行）、`:63`（doc-inventory 186 行）；`_audit-refine/optimization-log.md:6`（报告 t4 后 250 行）、fix-log §1.8（250 行）。
- 实测：报告=**283 行**、doc-inventory.md=**187 行**、source-features.md=**119 行**。
- 判定：这些是「写日志当时」的行数（t4 后报告确为 250 行），但报告 §6.1 作为「证据索引」给读者的是当前可解析性承诺，数字已变。**建议在 §6.1/§6.2 表头加「行数为 t4/t5 前记录，当前以实测为准」，或更新为当前值**。

### P-4【MEDIUM】team.json 引用路径缺 `archive/` 段，按原文不可解析
- 断言位置：`检查报告-whale-girl-对比-20261211.md:14`、`:246`（§1.1、§6.2 表）；多处写 `.agent-teams/whale-diff-audit-1211/team.json`。
- 实测：该路径**不存在**；真实文件为 `.agent-teams\archive\whale-diff-audit-1211\team.json`（601 行）。
- 内容本身正确（:4 description 含用户原话；:245 为 Get-Item 命令），但**路径按原文无法定位**。**须在报告所有引用处补 `archive/`**（§1.1 与 §6.2 表两处）。

### P-5【MEDIUM】N-01 建议处的 server.js 行号仍是历史值，未迁移
- 断言位置：`检查报告-whale-girl-对比-20261211.md:132`（N-01 建议列：「当前以 `server.js:3355` 路由表的 10 页为准」）。
- 实测：`server.js:3355` 当前为鉴权同源代码行；10 页路由 dispatch 在 **`server.js:3365`**（§6.2.1 已给出 +10 迁移表）。
- 判定：同一报告内 §6.2.1 已声明迁移，N-01 建议列却仍给旧行号，属内部不一致。**须改为 server.js:3365（当前事实）/3355（历史快照）**。

### P-6【LOW】bot.js 3383 迁移映射在两份审计文档间不一致
- 断言位置：`检查报告-whale-girl-对比-20261211.md:253`（3383→3391）、`_audit-refine/current-state-check.md:51`（3383→3393）。
- 实测：`src\bot.js:3391`=`if (/^(图片|图)$/.test(scene))…`；POV「手机/手臂」修复实际在 **3392–3398**（:3398 `scene += '，像自拍那样的近景构图（画面里不出现手机和手臂）'`）。
- 判定：+8 算术（3383→3391）正确，但当前-state-check 写 3393、报告写 3391，两者指向不同内容；且报告 F-04（:120）引「bot.js:3383-3390 改为不出现手机/手臂」对应的当前块应为 3391–3398。**属低风险行号漂移标注不一致，建议统一为「历史 3383-3390 → 当前 3391-3398」**。

### P-7【LOW】报告标题/说明中的「主笔复核 file:line」未区分哪些在修复后已变
- 断言位置：`检查报告-whale-girl-对比-20261211.md:217-219`（§6.2 表头「本表行号/数值是 12-11 审计当时取值【历史快照】」）与同表 :223（package.json:3=3.37.0）、:224（CHANGELOG）等确未漂移。
- 判定：§6.2 表头已明确「历史快照」，但 :245（D 盘 设置说明 23528/284）被归入同一「历史快照」表，读者易与 §6.3 当前值混淆（见 P-2）。此为标注清晰度问题，随 P-2 一并修正即可，不单列返工。

---

## 3. 无法确认项（U — 超出只读实测 / 仅对话台账层，未独立复现）

| 编号 | 对象 | 报告出处 | 核查结论 |
|---|---|---|---|
| U-01 | 测试运行总数序列 1246/1334/1335/1298、UI 票型 1446/437/947/60/0、模型可控 13/13、t12 8/8、7/7、11/11 | 报告 :133-135/:166/:168/:122/:126 | 这些数字来自 agent 对话台账（agent-conversations.md :57/:197/:226/:228），对应行确实存在且内容一致；但**本核查未实际执行 npm test / release-check**，不能升级为「实测事实」。定为【对话台账层】，对外引用须注明「台账记载，未独立复跑」。 |
| U-02 | D-T07：t5 最终合同是否同步删除「无鉴权 P0」 | 报告 :107 | 归档未含 t5 最终合同文本；报告自述「无法从归档确认」。本核查同样**无法确认**，维持 U。 |
| U-03 | 29 条网关拦截的归因（400 code 11128 / 502 transport error）与「非工作失败」定性 | 报告 :57-59/:101/:169 | 属对话台账层定性，未接入网关日志实测。台账行存在，但**无法独立验证技术归因**。维持【对话台账层】。 |
| U-04 | U-01（报告原列）：newlife 三份文档是否为最新 | 报告 :177 | 本核查确认 newlife 目录存在 README-使用说明.md(7026 B)、插件选择性安装指南.md(10492 B)、_backup-3.4.0\CHANGELOG.md(22600 B)；但**是否与 zip 快照内容一致未逐字节比对**，维持原 U 性质。 |
| U-05 | report :36 所述「其它快照后变更未被发现」的范围 | 报告 :182 | 本核查对 8 份 docs 全量哈希比对后已发现 6 份变动（见 P-1），故该 U 项**部分转为已知事实**；是否还有 docs 之外（newlife/config/web）的快照后变更，本核查未覆盖，维持 U。 |
| U-06 | S8:1/S9:1 两条 0x00 破损 inbox 原话 | 报告 :178 | agent-conversations.md :41/:261 确认存在破损标注，但原始字节不可恢复，**无法确认原话**。维持 U。 |

---

## 4. 核查结论

1. **核心数值类断言（版本、测试文件数、行数、TTL、8 项功能、config 值、SHA256 基线）全部与 12-13 实测一致，PASS。** 报告的「当前事实」列（§6.2.1）与源码本体吻合，可放心作为对外基准。
2. **最严重问题是「时点混淆」**：报告把 12-11 快照的 7/8 文档一致性与 设置说明.md 旧值，以现在时写入 §1.3/§4/C-09；而 t4 修复已使这两项在 12-13 失效（实测 2/8、设置说明.md 已变为 24947 B/289 行）。**P-1、P-2 为 RETURN-TO-UPPER-LEVEL（返回上一级重改）级**，须先修这两条，再进入逻辑性/合理性三级审核。
3. **路径可解析性**：team.json 引用缺 `archive/`（P-4），需全部补正，否则核定信源「不可解析」，违反报告自身「禁止无证据推断」承诺。
4. **台账层数字（测试运行票型等）不可冒充实测**（U-01），对外表述必须带「台账记载、未独立复跑」。
5. 本核查未发现任何源码、config、密钥被改动（SHA256 与基线一致，PASS），符合团队硬边界。

> 核查结束。核查者：fact-source-checker / t2 / attempt 3c52e44b-36a7-4a38-b322-efc94c29eb7a。全程只读，未修改任何源文件或台账。
