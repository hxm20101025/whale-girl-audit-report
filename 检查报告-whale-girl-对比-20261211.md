# 检查报告：whale-girl 四方交叉对比（对话 / 文档 / 源码 / zip 快照）

> 生成时间：2026-12-11（Asia/Shanghai）
> 主笔：diff-comparator（AgentTeams whale-diff-audit-1211 / t5）
> 性质：只读审计。本报告不修改任何源文件；所有「出入」均给出可解析路径 + 行号，禁止无证据推断。
> 敏感信息声明：`D:\whale-girl-3.2.1-full\config.json:16/339/389` 含明文 API Key，本报告**一律脱敏**，不引用原文。

> **修订声明（2026-12-13，fix-implementer / t4 独立复核）**：本报告主体成文于 2026-12-11，含 12-13 修订。【历史快照 12-11】与【当前事实 12-13】已逐处标注，**对外引用一律走【当前事实】**；正文未特别标注的 `file:line` 多为 12-11 快照值，引用前须按 §6.2.1 迁移（`server.js` +10 / `src/bot.js` +8）。当前 docs 一致性为 **2/8**（非历史值 7/8），详见 §1.3 / C-09。所有数据修订均附实测命令与信源，逐项留痕于 `_audit-refine/final-fix-log.md`。
> **证据强度限定**：§2.4 / §4 / §5.2.1 的「已落地 / 实测通过」均为**源码静态核验（file:line + 哈希）**，本轮未重跑真服务 / 真生图 / 完整测试套件；「1335/1335」等测试票型为对话台账记载，未独立复跑；「模型可控」指代码层可切换，**不代表账号欠费状态下可真实出图**。
> **版本体量履历**：12-11 初稿 35403 B/224 行 → 12-12 二次复核 41339 B/236 行 → t4 后 44393 B/250 行 → 本次最终修订前 48755 B/283 行（2026-12-13 00:40:35 实测；本次修订后体量以实测为准）。

---

## 一、检查范围与方法

### 1.1 用户诉求

用户原话（`.agent-teams/archive/whale-diff-audit-1211/team.json:4` 的 `description` 字段；`:245` 是 t1 验收命令中的 `Get-Item`，非用户原话；路径实测 = 601 行，无 `archive/` 段则不存）：「检查工作区所有关于 D 盘:whale girl……,的对话/文件/源文件的内容,对比出入写出检查报告」；补充：「对话的是 agent 里面的对话文件」。据此，本次检查对象 = **工作区内关于 `D:\whale-girl-3.2.1-full` 的 agent 对话归档 + 报告/文档 + 实际源码/config + zip 快照**四类来源，目标是交叉比对四类来源之间的「出入」。

### 1.2 四类来源与检查方法

| 类 | 来源 | 采集方式 | 台账产物 |
|---|---|---|---|
| A 类·agent 对话 | `.agent-teams/**/team.json` 与 `inbox/*.jsonl`（两个归档/全量审计会话共 19 个来源） | 逐行只读，毫秒时间戳换算 UTC+8，逐条可回指 | `_audit-crosscheck/agent-conversations.md`（264 行 / 74.8 KB） |
| B 类·workbuddy 对话时间线 | 同上的网关拦截/重发消息（29 条失败 + 25 唯一 requestId） | 关键词检索 + 时间排序 | `_audit-crosscheck/workbuddy-conversations.md`（169 行 / 26.8 KB） |
| C 类·文档与 zip 快照 | zip `whale-girl-3.2.1-full_PRE-outfit_20261211-1155.zip` 内 8 份 `docs\*` + 3 份 `newlife\*`；D 盘当前 `docs\*` | 解压 + 逐字节比对 + 版本/主张提取 | `_audit-crosscheck/doc-inventory.md`（**189 行 / 28970 B，12-13 实测**） |
| D 类·实际源码/config | `D:\whale-girl-3.2.1-full` 下 `server.js`、`src/**/*.js`、`web/**/*.html`、`config.json`、`package.json` | 只读实读 + 关键行独立复核 | `_audit-crosscheck/source-features.md`（**119 行 / 18469 B，12-13 实测**） |

主笔在 t1–t4 台账之上，对**进入结论的关键源码/文档行做了独立二次复核**（复核证据见第六节「主笔独立复核」小节），避免只采信下游转述。

**行数与文件数统计口径（全报告统一）**：所有源码/文档「行数」一律采用 **LF 换行符计数 = `[System.IO.File]::ReadAllLines(..., UTF8).Length`**；**不采用 `Get-Content.Count`**（12-13 实测二者**并不一致**：`src/video.js` Get-Content=1278 vs LF=1351、`src/bot.js` Get-Content=3843 vs LF=4486、`server.js` Get-Content=6113 vs LF=6695、`src/imagegen.js` Get-Content=2087 vs LF=2531；初版「二者一致」的说法已作废，实测命令见 `_audit-refine/final-fix-log.md`）。测试文件数按 `tests\*.test.js` 实际文件个数统计。【历史快照 12-11】主笔 t7 复算：`server.js`=**6685**、`src/video.js`=**1351**、`src/bot.js`=**4478**、`tests\*.test.js`=**108**；【当前事实 12-13】见下方。

> **2026-12-13 修复阶段复算更新（t4）**：12-12 报告发布后、备份前源码发生非本轮漂移（已被 t2 备份覆盖），当前实测 `server.js`=**6695 行**（较本报告值 +10）、`src/bot.js`=**4486 行**（较本报告值 +8）、`src/video.js`=**1351 行**（无变化）、`tests\*.test.js`=**110 个**（较本报告值 +2）。本报告正文引用的 `server.js` 行号需 **+10**、`src/bot.js` 行号需 **+8** 才是当前值；`source-features.md:5` 旧值已在 t4 同步更正（U-07）。
>
> **口径标签（2026-12-13 t5 统一，t4 独立复算确认）**：【历史快照 12-11】= 本报告正文 N-04/N-08/N-09/§6.2 所列 6685 / 4478 / 1351 / 108（12-11 当时 LF/ReadAllLines 实测值）；【当前事实 = 截至 2026-12-13 09:30 实盘复算值】= **6695 / 4486 / 1351 / 110**（复算口径 `[System.IO.File]::ReadAllLines($p,[Text.Encoding]::UTF8).Length`；测试数 `Get-ChildItem tests\*.test.js | Measure-Object`；t3 复算、t2 备份覆盖、captain 与 t4 独立确认，权威）。源码数字与 docs 一致性分属不同基准，docs 见 §1.3，禁止共用「当前事实」标签。对外引用一律以【当前事实】为准，历史值仅作时点留痕。

### 1.3 快照 vs 当前事实的硬性区分

- zip 命名 `…20261211-1155` 是**归档快照**，只能证明打包瞬间状态，**不等于当前事实**。
- **【历史快照 12-11】**`D:\whale-girl-3.2.1-full\docs\` 下 8 份文档与 zip 内 `docs\` 对应文件 **7/8 逐字节一致，唯一例外 = `设置说明.md`**（初版记为 8/8，t7 按 captain 与主笔复算更正；详见差异 C-09）。当时 `设置说明.md` D 盘 = 23528 B / 284 行 / mtime 2026-12-11 13:48:57 / SHA-256 `4B45EF5D…E98E`，zip = 21337 B / 262 行 / SHA-256 `7881E762…B52`，首差在 line 82：D 盘新增「### 记忆到底存在哪个文件夹（2026-12-11 明确）」节，zip 同位置仍是「## 魔咒 admin」。
- **【当前事实 12-13（权威，对外一律用此值）】**逐份 `Get-FileHash -Algorithm SHA256` 实测：**仅 2/8 identical**（`接入抖音.md`=`43347C73A765`、`看视频.md`=`19E672679778`）；**6 份已分叉**：`GATEWAY.md`（drive `1894580E80D4` / zip `48F8BF04E412`）、`接入微信.md`（`7E1061C949A4` / `6D5F634C3571`）、`维护手册.md`（`782A5AF3053C` / `C963377754F5`）、`设置说明.md`（`5A988CC5C0CD` / `7881E7622CB5`）、`检查报告-20261121.md`（`1EED0C777E4A` / `A2809228AC5C`）、`检查报告-20261122.md`（`728453812041` / `E2F6681420D4`）。**原因**：这 6 份在 12-13 t4 文档修复阶段被本团队改动（见 §6.3、fix-log §1.1–1.6），D 盘 mtime 均为 2026-12-13 00:22–00:27；**属文档修复，非源码/config 问题**。zip 快照仅代表打包瞬间，**不再有资格作为「逐字节一致」的现状基准**。
- **【当前事实 12-13】`设置说明.md` D 盘 = 24947 B / 289 行 / mtime 2026-12-13 00:27:33 / SHA-256 `5A988CC5C0CD5D3C324586A64A6E9ED4CB1C6402FB3DDCCE2475BAB39D8DA043`**；记忆节已移至 line 87（`### 记忆到底存在哪个文件夹（2026-12-11 明确）`），line 82 现为空行，与 zip 首差前移至 line 3（t4 新增的版本标注行）。`23528/284/4B45EF5D/mtime 12-11 13:48:57` 为 12-11 快照后、12-13 修复前的**中间值**，不得再标「D 盘当前」。
- 实测命令（只读，可复算）：`Get-FileHash -LiteralPath <drive|snap>/<file> -Algorithm SHA256`；`[System.IO.File]::ReadAllLines($p,[Text.Encoding]::UTF8).Length`；`Get-Item $p | Select Length,LastWriteTime`。详见 `_audit-refine/final-fix-log.md`。
- 版本口径：目录名 `whale-girl-3.2.1-full` 是**目录名非版本号**（`source-features.md:119`，该文件 12-13 实测 119 行，旧稿 `:118` 为 118 行时点值）；真实版本以 `package.json:3` = **3.37.0** 为准（主笔复核 `package.json:3`）。

### 1.4 已识别并排除的范围（依 captain 判定）

工作区根目录的 `方案.md`、`使用说明.md`、`云盘分类脚本-使用说明.md`，以及 `123pan-classifier.user.js`、`local_organizer/organize.py`、`dist/FileClassifier.exe`、`pan123-capture.json` 属于 **FileClassifier（123 云盘分类工具）线，不是 whale-girl 本体**，已识别并排除，**未纳入差异判定**。doc-inventory.md §0「注意」注（当前 :30，按内容锚点检索；旧引 :28 插 banner 后已错位）已如实标注其存在。归档 `.agent-teams/archive/file-classifier-exe/` 亦与 whale-girl 主题无关（agent-conversations.md:33、workbuddy-conversations.md:167）。

---

## 二、四类来源清单摘要

### 2.1 A 类·agent 对话（t1）

两个会话构成主线：

- **归档会话 `whale-audit-1205`**（`agent-conversations.md:46-96`，对应 `…/archive/whale-audit-1205/team.json` 397 行 + 5 个 inbox）：用户四大原始诉求在此固化——模型可控 / POV 非自拍 / 场景参考图生效 / 深沉图片真出图（`agent-conversations.md:52`、`:65`）。该会话**唯一 completed 的任务是 t4 设置核查**（`:66`），t1/t2/t3 因网关拦截 failed，t5–t9 修复/验证链全部 `pending`、attempt=0、handoff 已生成但未执行（`:75`、`:237`）。
- **全量会话 `whale-girl-full-audit`**（`agent-conversations.md:99-199`，对应 `…/whale-girl-full-audit/team.json` 2115 行 + 12 个 inbox）：规划 t1–t19，含新增「看视频」能力（`:105`），多任务经过「网关拦截 → 队长接管/成员重试 → 成功」。
- 台账另附**承诺→兑现链 11 条**（`:203-217`）与**对话内部数字/口径差异 13 条 D1–D13**（`:221-237`），是本报告「任务状态差异」「数字口径差异」维度的主证据。

### 2.2 B 类·workbuddy 对话时间线（t2）

- 29 条失败报告消息：whale-girl-full-audit 19 条 `channel_reject` + whale-audit-1205 4 条 502 + 6 条 400；横跨 **2026-12-06 01:37 → 2026-12-11 06:35**，覆盖 t1/t2/t3/t4/t5/t6/t8/t10/t11/t12/t13/t18/t19 共 13 个任务号（workbuddy-conversations.md:1、:154）。25 个唯一 requestId 清单见其 §3（`:119-121`）。
- 技术定性：`400 code 11128` 网关按消息前缀/正文指纹拦截 system 与 assistant 消息，「与账号、额度、网络无关，换账号不改变结果」；`502 transport error` 为上游 fetch 失败穷尽 5 账号池（`:109-117`）。
- 补偿与成功对照：t4/t5/t6/t8/t12/t18/t19 后续 attempt 成功（`:83-101`），队长在 team.json 反复标注「非工作失败」（`:130-141`）。

### 2.3 C 类·文档与 zip 快照（t3）

14 份文档：8 份 `docs\*`（GATEWAY / 接入微信 / 接入抖音 / 看视频 / 维护手册 / 设置说明 / 检查报告-20261121 / 检查报告-20261122）+ 3 份 `newlife\*`（README-使用说明 / 插件选择性安装指南 / 3.4.0 CHANGELOG）+ 工作区根 3 份（已排除）。版本/主张/日期提取见 doc-inventory.md §2.1–§2.8（当前 :61–:138，按章节标题检索），跨文档冲突线索 12 条见其 §4（当前 :172–:186，按章节标题检索；插 banner 后旧引 :59-165/:169-182 已整体位移）。

### 2.4 D 类·实际源码/config（t4，经主笔复核）

D 类为本次判定的「当前事实基准」。用户关心的 8 项经实读源码**均已落地**（source-features.md:26-91，主笔复核关键行）。
> **限定（t4 独立复核）**：下表「已落地 / 已修复」均为**源码静态核验（file:line + 哈希）**，本轮**未重跑真服务 / 真生图 / 完整测试套件**，不构成端到端实测通过；「模型可控」指代码层可切换，不代表账号欠费状态下可真实出图。

| 用户诉求 | 落地结论 | 核心证据 |
|---|---|---|
| ①图片模型可控 | 已落地（i2iModel 优先、image.model 兜底、size 透传） | `src/imagegen.js:2376-2380`（主笔复核） |
| ②POV vs 自拍 | 已落地（三档 shotKind + 提示词分档） | `src/imagegen.js:906-919/1353-1357/1540-1549` |
| ③场景参考图 | 已落地（上传/命中/回显） | `server.js:4293-4308`、`src/personaScenes.js:108/132` |
| ④深沉风格 | 已修复（任意称呼+逗号剥离） | `src/bot.js:717-729` |
| ⑤命令返还 | 已落地（queuedAction/commandType/imageFailReason） | `server.js:2914-2924`、`src/bot.js:3333/3357` |
| ⑥设置鉴权 | GET 无鉴权、POST 已鉴权 | `server.js:3646-3654`（`/api/settings` 路由：GET `:3647` 无鉴权、POST `:3648-3654` 调 `checkSettingsWriteAuth`）+ `:3571-3581`（函数定义，当前值，原 `3636-3644/3561-3571` +10） |
| ⑦draw 分支 tgt 作用域 | 已修复（走 generateChatImage，无残留 tgt） | `server.js:2856-2878`（主笔复核 :2856-2865） |
| ⑧Key 借家防护 | 已落地（按 provider 解析 + 中文告警） | `src/imagegen.js:1614-1683` |

---

## 三、出入对照表

> 严重度：**高** = 影响用户对项目现状/版本/测试可信度的判断；**中** = 口径不一致但可解释，需澄清；**低** = 文档瑕疵/笔误。
> 「来源 A / 来源 B」为对立的两方证据；证据列给出**可解析路径 + 行号**。所有 D 盘路径前缀省略为 `D:\whale-girl-3.2.1-full\`。

### 维度一：版本 / 日期差异

| 编号 | 来源 A | 来源 B | 差异 | 证据路径 + 行号 | 严重度 | 建议 |
|---|---|---|---|---|---|---|
| V-01 | 检查报告 21/22 自称检查对象 **3.26.0**，修复后 **3.27.0**（doc-inventory.md §2.7「日期/版本」行，即当前 :111「体检对象 version 3.26.0」及 §4 第 1 条「修复后 3.27.0」；旧引 :108/:126 插 banner 后已指向「疑似笔误」「绝对路径」行，作废） | 当前真实 `package.json:3` = **3.37.0**，根 `CHANGELOG.md` 顶部 = 3.37.0 | 报告版本线（3.26/3.27）远落后于实际源码版本（3.37），相差 10 个小版本；报告是历史快照 | `_audit-crosscheck/doc-inventory.md` §2.7「日期/版本」行（当前 :111）+ §4 第 1 条（当前 :174，按内容锚点检索，不写死行号）；`D:\whale-girl-3.2.1-full\package.json:3`（主笔复核）；根 `CHANGELOG.md:3` | 高 | 报告加注「历史快照，非当前版本」；当前版本一律以 `package.json:3` 为准 |
| V-02 | `newlife\_backup-3.4.0\CHANGELOG.md` 最高 **3.4.0**（doc-inventory.md §3.3「日期/版本」+「版本冲突」条，按内容锚点检索；旧引 :155/:160 已错位） | 根 `CHANGELOG.md` 顶部 3.37.0、`package.json:3` 3.37.0 | `_backup-3.4.0` 目录的是**另一条版本线**（备份目录），与主版本线的 3.37.0 不一致，易被误读为「最新版本才 3.4.0」 | `_audit-crosscheck/doc-inventory.md` §3.3「版本冲突」条（当前 :167，按内容锚点检索）；`package.json:3`；根 `CHANGELOG.md:3`（主笔复核） | 中 | 明确 `_backup-3.4.0` 为历史备份，非主版本线；避免用它判断当前版本。（**t4 标注**：该 CHANGELOG 位于 `newlife\` 子目录、超出本轮「仅改 docs/ 与台账」写入范围，故未直接改其正文；此处明确其性质为 `newlife` 插件的**历史备份版本线**，与 whale-girl 主程序 `package.json:3`=3.37.0 无关，不得用它判断当前版本。） |
| V-03 | 维护手册版本规则举例 3.0.4→3.0.5、3.1.0→4.0.0（doc-inventory.md §2.5「日期/版本」行，按内容锚点检索；旧引 :89 插 banner 后为空行） | `package.json:3` = 3.37.0（主笔复核） | 维护手册举例停留在 3.0.x/4.0.0，与实际的 3.37.0 三段式版本实践不符（举例的 4.0.0 从未出现） | `_audit-crosscheck/doc-inventory.md` §2.5「日期/版本」行（当前 :91，按内容锚点检索）；`package.json:3` | 低 | 更新维护手册的版本规则示例为当前实际格式 |
| V-04 | `docs\接入微信.md:3` 标「最后更新 2026-10」 | 同文 `:247` 含 3.2.4、`:262` 含 3.0.13，内容明显晚于 2026-10（doc-inventory.md §2.2「日期/版本」行，按内容锚点检索；旧引 :68 插 banner 后为空行） | 文档标注日期与正文内容版本自相矛盾 | `_audit-crosscheck/doc-inventory.md` §2.2「日期/版本」行（当前 :70，按内容锚点检索）；主笔复核 `D:\whale-girl-3.2.1-full\docs\接入微信.md:3` | 低 | 更新文档头部的最后更新日期 |
| V-05 | 检查报告 21 页脚「报告生成 2026-11-21 07:22」（doc-inventory.md §2.7「日期/版本」行，按内容锚点检索；旧引 :108 已错位） | 同报告正文按时间线写到 23:16，文件 mtime 2026-11-21 23:16:11（doc-inventory.md §2.7「日期/版本」行，按内容锚点检索；主笔复核文件 mtime） | 同一份报告首尾时间矛盾：页脚 07:22 vs 正文/mtime 23:16 | `_audit-crosscheck/doc-inventory.md` §2.7「日期/版本」行（当前 :111，按内容锚点检索）；主笔复核 `D:\whale-girl-3.2.1-full\docs\检查报告-20261121.md:1255` 与文件 mtime | 中 | 报告页脚时间改为实际完成时间或删除精确时间 |

### 维度二：任务状态 / 基础设施差异

| 编号 | 来源 A | 来源 B | 差异 | 证据路径 + 行号 | 严重度 | 建议 |
|---|---|---|---|---|---|---|
| T-01 | 归档会话 t1/t2/t3 因 `400 code 11128`/`502` 判 failed，t4 首次 failed 后 attempt 2 成功（agent-conversations.md:83-92） | 同批任务在 team.json 记为「网关拦截、非工作失败」，多个后续 attempt 成功（workbuddy-conversations.md:83-101） | 「failed」是基础设施拦截面，非工作质量结论；若只读任务状态会误判成员未交付 | `_audit-crosscheck/agent-conversations.md:83-92`；`workbuddy-conversations.md:154-155` | 中 | 审计结项时区分「任务失败」与「网关拦截」；引用失败记录须附带 attempt 成功链 |
| T-02 | 归档会话 t5–t9 修复/验证链全部 `status=pending`、`attempt=0`、handoff 已生成（agent-conversations.md:75/237） | 全量会话 `whale-girl-full-audit` 重新规划 t1–t19，未引用 S1 的 handoffId（agent-conversations.md:237/D13） | 归档会话承诺的修复/验证链在该会话内从未执行，被下一会话整体重做；跨会话的 handoff 断裂 | `_audit-crosscheck/agent-conversations.md:70-75,237` | 中 | 明确「归档会话是中断的历史尝试」，当前事实以全量会话 t1–t19 为准 |
| T-03 | 29 条网关失败消息集中在 2026-12-06 01:37→12-11 06:35（workbuddy-conversations.md:158） | 最后一次拦截后 t12/t19 于 07:04/07:46 由 verifier2/advisor2 成功（workbuddy-conversations.md:74-75） | 大量「失败」消息与最终成功并存；对话档案的失败密度不能代表任务完成度 | `workbuddy-conversations.md:154-158,74-75` | 中 | 引用对话档案时以终态 attempt 为准，失败消息仅作基础设施证据 |
| T-04 | 同一任务 t12/t18/t19 既有队长补充结项（12-10 22:27，agent-conversations.md:133/140/142） | 又有成员正式完成（verifier2 12-11 07:04 / design-reviewer 06:37 / advisor2 07:46，agent-conversations.md:198/197/199） | 「谁完成的」口径并存；结论一致但归属与体量口径不同（见 D-05/D-06） | `_audit-crosscheck/agent-conversations.md:133,140,142,197-199` | 低 | 结项说明注明「队长补偿版 + 成员正式版」并存，最终以成员正式产物为准 |
| T-05 | 检查报告 21 称「没重启服务/没发消息/只删 41MB 日志」（doc-inventory.md §2.7「自称完成/未完成」第 2 条，按内容锚点检索；旧引 :112 已错位） | 同报告第 17/18/22/25/26/27 节多次写「服务+桥接已重启」「真的发了朋友圈」「端到端实测通过」（doc-inventory.md §2.7「自称完成/未完成」第 2 条，按内容锚点检索；主笔复核 `:780/782/887`） | 同一报告内「没做」与「已做」并存；实为不同时点累积记录，但开篇总述会被误读为单一时点事实 | `_audit-crosscheck/doc-inventory.md` §2.7「自称完成/未完成」第 2 条（当前 :115，按内容锚点检索）；主笔复核 `D:\whale-girl-3.2.1-full\docs\检查报告-20261121.md:6,780,782,887` | 中 | 开篇总述改为「首轮未做，后续章节按时间推进记录重启/发送」 |
| T-06 | 检查报告 22 检查时主服务 8787 全程未启动、HTTP=000（doc-inventory.md §2.8「自称完成/未完成」第 2 条，按内容锚点检索；旧引 :130 已错位） | 检查报告 21 服务在跑（pid 8932/17596 等，doc-inventory.md §4 第 5 条，按内容锚点检索；旧引 :175 已错位） | 两份报告的服务状态相反；系不同检查时点，不可混用为同一状态 | `_audit-crosscheck/doc-inventory.md` §2.8「自称完成/未完成」第 2 条（当前 :133）+ §4 第 5 条（当前 :178），按内容锚点检索 | 低 | 引用时标注各自检查时点，不合并为单一事实 |
| T-07（承诺链补强·C4） | 队长 S15:1（12-07 23:34）**撤回**「`/api/act` 与 `/api/act-token` 无鉴权 = P0」，回环放行 + 无 CORS 头、测试 7/7（`agent-conversations.md:210`、`:156`） | 全量会话 t5 任务书 description（S6:355）**仍保留**「GET /api/act 与 GET /api/act-token 目前裸 GET…」原文（`agent-conversations.md:210`） | **对话内部自相矛盾**：同一 P0 判定一处已撤回、一处仍写在任务书；t5 是否已修订合同无法从归档确认（MAJOR 级遗漏，t7 补入）。**鉴权锚点更正（t4 独立实测）**：旧稿引 `server.js:3017-3020` 作「回环放行」证据是**误引**——该处当前为 `if (typeof body.provider === 'string' …)` / `if (!PROVIDERS[provider]) throw`（模型 provider 校验，非鉴权）；真正锚点为 `checkBridgeAuth` `server.js:3314-3341`（`strictBridgeAuth` 开关 `:3330`、回环放行 `:3333-3339`）与 `checkActAuth` `server.js:3352-3360` | `_audit-crosscheck/agent-conversations.md:156,210`；`server.js:3314-3341`（checkBridgeAuth）、`:3352-3360`（checkActAuth）、`:3017-3020`（实为 provider 校验，误引留痕）；`tests/act-auth.test.js`（agent-conversations.md:156 引） | 高 | 核对 t5 最终合同是否同步删除该 P0（**无法确认**，归档不含 t5 终版）；对外不得再以「无鉴权 P0」引用；鉴权引用统一走 `server.js:3314-3360` |
| T-08（承诺链补强·C3） | 12-07 断电致 5 份配置全 0x00、`src/config.js:652-658` 静默返回 {}（agent-conversations.md:148/209/C3） | t10 新增 `src/safeFile.js`，7 项全 PASS；fixer 报 `fs.writeFileSync` 命中 0 处（agent-conversations.md:130/183/209） | 承诺→兑现闭环（正向）；初版仅由 F-06 间接提及，此处单列 | `_audit-crosscheck/agent-conversations.md:148,183,209` | 低 | 正向闭环证据，作为「事故→修复」示例 |
| T-09（承诺链补强·C5/C10） | C5：中文斜杠命令 P1 + `tests/slash-cn-command.test.js`（agent-conversations.md:157/211）；C10：blockText 误伤面（agent-conversations.md:189/216） | C5 兑现 11/11（agent-conversations.md:211）；C10 修复 0/10 + 独立复核 7/7（agent-conversations.md:216） | 两条承诺均兑现（正向），初版漏列，并入本行 | `_audit-crosscheck/agent-conversations.md:157,189,211,216` | 低 | 正向闭环证据；命令语义类修复已完成 |

### 维度三：修复承诺 vs 源码落地（本次核心价值）

> 本维度结论：**用户关心的 8 项功能，对话/报告中的「缺陷描述」多为早期快照，当前源码已修复落地**。差异属于「文档/对话过时、源码已改」，而非「承诺未兑现」。以下逐条给出「早期说法 → 当前源码」的对照。

| 编号 | 来源 A（早期对话/报告说法） | 来源 B（当前源码实测） | 差异 | 证据路径 + 行号 | 严重度 | 建议 |
|---|---|---|---|---|---|---|
| F-01 | t3 描述：`server.js:2524 logImageTarget(tgt)` 抛 `ReferenceError: tgt is not defined`，SSE 断流（agent-conversations.md:65） | 当前 `server.js:2856-2878` 改走 `generateChatImage`，命令分支 2846-2927 `\btgt\b` 在**可执行代码中零命中**（仅 `:2858` 历史注释提及「logImageTarget 用的 tgt 是 try 里的」），`imageFailReason` 提到 if 外 | **已修复**：作用域外 tgt 引用已消除，SSE 断流根因不存在；早期说法过时 | `_audit-crosscheck/agent-conversations.md:65`；`source-features.md:79-85`；主笔复核 `D:\whale-girl-3.2.1-full\server.js:2856-2865,2869-2878` | 高 | 结论标注「早期缺陷已修，当前源码无此问题」 |
| F-02 | t3：`generateImage` 纯文生图，参考照/场景照/shotKind 全失效；模型取 `moments.imageModel`（agent-conversations.md:65） | `server.js:2869-2878` 传 `shotKind/noRef/forceRef/errand/outfitId`；场景图命中见 `src/imagegen.js:2183-2245/2329-2366` | **已修复**：走 generatePortrait 全链路；早期说法过时 | `_audit-crosscheck/agent-conversations.md:65`；`source-features.md:46-53,82-85` | 高 | 同上，标注为历史缺陷 |
| F-03 | t4 硬伤 S1：`image.model` 在默认路径完全不参与，设成 `THIS-MODEL-DOES-NOT-EXIST` 仍 200 出图；S2 `image.size` 不透传，设 1024*1024 仍出 1472×1104（agent-conversations.md:66；`config.json:564` model 默认空串） | `src/imagegen.js:2376-2380`：`model: img.i2iModel || img.model || DEFAULT_I2I_MODEL`，`size: img.size || DEFAULT_SIZE`，注释 `:2369-2375` 明确记录这两项修复 | **已修复**：i2iModel 优先、image.model 兜底、size 透传；`image.model=""` 是设计默认（由 i2iModel/provider 默认顶上）非缺失 | `_audit-crosscheck/agent-conversations.md:66`；主笔复核 `D:\whale-girl-3.2.1-full\src\imagegen.js:2369-2380`、`config.json:563-564` | 高 | 明确「model 空串非缺陷」；早期 S1/S2 结论标注已修 |
| F-04 | t3 缺陷：自拍场景文案「手机可以入镜」，`bot.js:2934` 补「手机自拍视角（前置镜头，手臂伸出…）」（agent-conversations.md:65） | `src/imagegen.js:1353-1357/1541-1546`、`src/bot.js:3383-3390` 改为不出现手机/手臂；`shotKindOf()` `imagegen.js:906-919` 三档判定 | **已修复**：POV/自拍分档重构；早期说法过时 | `_audit-crosscheck/agent-conversations.md:65`；`source-features.md:38-44` | 中 | 标注历史缺陷已修 |
| F-05 | t4 硬伤 S3：`web/debug.html:840-844` 兜底分支把 71 个非密钥短字符串字段渲染成密码框；S5 `POST /api/settings` 无鉴权（agent-conversations.md:66） | `server.js:3561-3571` 实现 `checkSettingsWriteAuth`（本站页面/本机 token 二选一，否则 403），`server.js:3638-3644` 调用；debug.html 兜底分支修复（source-features.md:71-76） | **已修复**：写鉴权已落地；早期 S3/S5 结论过时 | `_audit-crosscheck/agent-conversations.md:66`；`source-features.md:71-76` | 高 | 标注历史缺陷已修 |
| F-06 | t9 独立验收发现 R1 P0：拉黑名单被 config 热重载冲掉；R2 P1：看视频失败 notice 是哑弹；R3 P0：settings 断电损坏后再保存丢 Key（agent-conversations.md:185） | t12 复验 R1 PASS 8/8、R2 PASS、R3 PASS 7/7（残留 P2：.bak/.snapshot 同时不存在仍丢 visionApiKey/repeat/providerKeys）（agent-conversations.md:198） | **P0/P1 已修、残留 P2 未修**：三条 P0/P1 已闭环，但 R3 在「.bak 与 .snapshot 同时不存在」边界下仍丢键，该 P2 超出本轮对比范围**未修**（U-04，非完全闭环） | `_audit-crosscheck/agent-conversations.md:185,198`；`_audit-refine/risk-register.md` R-09 | 中 | 对外不得表述为「R3 完全修复」；明确「P0/P1 已修、残留 P2 边界未修，需用户决策」 |
| F-07 | 检查报告 22 的 P1-01「通过好友一条都同意不了」（`bot.js:2694-2695` 传 `names: []`）、P1-02 生成图无删除/改名/导出、P2-03 缺 burstTimes/burstSeconds（doc-inventory.md §2.8「自称完成/未完成」一句话结论，按内容锚点检索；旧引 :129 已错位）均标「已修（3.27.0）」 | 当前源码：`src/bot.js:3519-3522` 注释确认 `names: []` 已改走 `/api/friends/requests`；`server.js:4413/4425` 新增 `/api/image/delete`、`/api/image/rename`；`src/genGallery.js:300-314` 导出 `rename`；`config.json:125-126` 已有 `burstTimes:12/burstSeconds:60`（主笔复核） | **已兑现**：3.27.0 的修复承诺在当前源码可核验，非空头承诺 | 主笔复核 `D:\whale-girl-3.2.1-full\src\bot.js:3519-3522`、`server.js:4413,4425`、`src\genGallery.js:300-314`、`config.json:125-126`；`_audit-crosscheck/doc-inventory.md` §2.8「自称完成/未完成」一句话结论（当前 :132，按内容锚点检索） | 中 | 作为「修复承诺→源码落地」正向闭环证据 |
| F-08 | 队长指令称网页默认称呼「你」导致动作命令失效，隐含「改称呼即可」（agent-conversations.md:164/D7） | advisor2 端到端实测：改 `userName` 只写 data/settings.json，不动 config 的 `persona.master.names`；必须「加名单 + 填同一名字」两步（agent-conversations.md:199/D7） | **队长一句话修法被实测推翻**；最终 ADVICE.md 已按实测改写 | `_audit-crosscheck/agent-conversations.md:164,199,231` | 高 | 以实测结论为准；对外说明必须强调两步 |
| F-09 | 报告草稿称视频错误状态「2 小时过期」（agent-conversations.md:233/D9） | 实测 `src/bot.js:64 VIDEO_STATE_TTL_MS = 50*60*1000` = **50 分钟**（主笔复核） | **草稿数字错误**：2 小时 vs 实际 50 分钟；design-reviewer 已纠正 | `_audit-crosscheck/agent-conversations.md:233`；主笔复核 `D:\whale-girl-3.2.1-full\src\bot.js:61-64` | 中 | 以源码常量为准，报告已纠正 |
| F-10 | 生图状态说法 A：模型可控性 13/13 真测（agent-conversations.md:123/232） | 说法 B：阿里云账号欠费，5 模型全 Arrearage，现在画不出图（agent-conversations.md:197/232） | **两者并存但不矛盾**：「能控制模型」是代码能力，「画不出图」是账号欠费，报告已明确拆成两件事（agent-conversations.md:232） | `_audit-crosscheck/agent-conversations.md:123,197,232` | 低 | 对外说明区分「功能可用」与「账号欠费」 |

### 维度四：功能描述 / 数字口径差异（对话内部，已与源码/文档交叉）

| 编号 | 来源 A | 来源 B | 差异 | 证据路径 + 行号 | 严重度 | 建议 |
|---|---|---|---|---|---|---|
| N-01 | t1 说「8 个页面」但列 9 个路径；S5 列 /gallery /memory /settings /help（agent-conversations.md:225/D1） | 全量 t1 说「9 个页面」列 10 个；t18 说「10 页 / 2073 控件」（agent-conversations.md:225） | 页面口径 8→9→10 漂移 | `_audit-crosscheck/agent-conversations.md:225`（D1）；`source-features.md:21-22`（当前 web 路由 10 页）；`server.js:3365` 实测 10 页 dispatch（历史快照 `:3355`） | 中 | 当前以 `server.js:3365` 路由表的 10 页为准（历史快照 `:3355`，+10 迁移；t4 实测） |
| N-02 | t18/t19 描述 1447 控件 / 429 passed / 14 exonerated（agent-conversations.md:226/D2） | t11 output 与 t18 design-reviewer：1446 控件 / 437 passed / 947 skipped / 60 exonerated / failed 0（agent-conversations.md:226；主笔复核 workbuddy-conversations.md 对应 team.json:304） | UI 票型三套口径；design-reviewer 明确旧草稿数字过时 | `_audit-crosscheck/agent-conversations.md:226`（D2）；`workbuddy-conversations.md` §2 对应 t11 行 | 中 | 采用 t11/t18 最终口径 1446/437/947/60/0 |
| N-03 | t1 output 216 张 PNG（agent-conversations.md:227/D3） | t11「1002 个文件（236 PNG + 766 JPG）」、t18 草稿「897 张 PNG」（agent-conversations.md:227） | 截图数量三套口径（统计对象不同：PNG / 全部图片 / 某目录） | `_audit-crosscheck/agent-conversations.md:227`（D3） | 低 | 统一口径：注明统计目录与文件类型 |
| N-04 | 基线 1246 pass（agent-conversations.md:57）；t5/t9 为 1334/1334（agent-conversations.md:228） | t13/t14/t15 1335/1335；t16 为 1298（pass 1295/cancelled 3）（agent-conversations.md:228） | 测试总数随新功能递增，且 cancelled 口径影响分母；与文档侧 322/1065/1090 又不同（见 N-05） | `_audit-crosscheck/agent-conversations.md:57,228`（D4）；`source-features.md`（【历史快照 12-11】tests 目录当时 108 个 *.test.js，主笔 t7 复算；【当前事实 12-13】110 个） | 中 | 报告引用测试数须带「时点 + 是否含 cancelled」 |
| N-05 | 维护手册「322 条测试 / 23 项 release-check」（doc-inventory.md §2.5「关键数字」首两条，按内容锚点检索；旧引 :93-94 插 banner 后为标题/空行） | 检查报告 22「1065 项测试 / 60 项自查」，另「1090 项」；检查报告 21 从 982 递增到 1064（doc-inventory.md §2.7「关键数字」测试数递增条 / §2.8「一句话结论」/ §2.8「日期/版本」1090 条 / §4 第 2 条，按内容锚点检索） | 测试/自检数跨文档严重不一致（322 vs 1065/1090/1064）；文档彼此是不同时点快照 | `_audit-crosscheck/doc-inventory.md` §2.5「关键数字」首两条（当前 :95-96）+ §2.7「关键数字」测试数递增条（当前 :119）+ §2.8「一句话结论」（当前 :132）+ §2.8「日期/版本」1090 条（当前 :134）+ §4 第 2 条（当前 :175），按内容锚点检索；主笔复核 `D:\whale-girl-3.2.1-full\docs\维护手册.md:73-74` 与 `检查报告-20261122.md:13/32` | 高 | 以最新实测为准，旧文档数字标注「历史快照」 |
| N-06 | FINAL-REPORT.md 队长版 67328 B / 855 行 / 140+ 引用（agent-conversations.md:229/D5） | 成员重写版 105423 B / 1008 行 / 281 引用（agent-conversations.md:197/229） | 同一交付物两套体量口径（队长补偿版 vs 成员正式版） | `_audit-crosscheck/agent-conversations.md:140,197,229` | 低 | 以成员正式版为准，队长版仅作过程记录 |
| N-07 | ADVICE.md 队长版 10746 B / 旧版 40186 B（agent-conversations.md:230/D6） | 成员版 54957 B / 297 行（agent-conversations.md:199/230） | 同一路径三个体量口径 | `_audit-crosscheck/agent-conversations.md:142,199,230` | 低 | 以 advisor2 版 54957 B 为准 |
| N-08 | video.js 1185 行（t6 output，agent-conversations.md:234/D10） | **1351 行**（t7 按 LF/ReadAllLines 复算；t18 曾说 1278 行，系 Get-Content 口径，agent-conversations.md:197/234） | 行数随迭代增长且受统计口径影响；早期数字过时 | `_audit-crosscheck/agent-conversations.md:180,197,234`；主笔 t7 复算 `D:\whale-girl-3.2.1-full\src\video.js` LF=ReadAllLines=**1351**；**t4 12-13 实测 Get-Content.Count=1278（≠LF=1351），旧稿「本次恰一致」已作废** | 低 | 统一以 LF/ReadAllLines 为准（见 §1.2 口径说明） |
| N-09 | bot.js 报告/dialog 3766 行（t18 纠正，agent-conversations.md:197）及草稿 4387 行（agent-conversations.md:235/D11） | 【历史快照 12-11】主笔 t7 复算 `src/bot.js`=**4478 行**（LF=ReadAllLines）/ 266662 B，mtime 2026-12-11 13:52:53；【当前事实 12-13】= **4486 行** / 267574 B | 多个口径且文件继续增长（3766→4387→4478→4486）；初版曾误记 `Get-Content.Count`=3839 为偏差值。**t4 12-13 实测三种方法并不相同：LF/ReadAllLines=4486、Get-Content=3843**（旧稿「本次 t7 复算三种方法均为 4478」已作废），统一采用 LF/ReadAllLines（见 §1.2） | `_audit-crosscheck/agent-conversations.md:197,235`；主笔 t7 复算 + t4 12-13 实测 `D:\whale-girl-3.2.1-full\src\bot.js` | 中 | 报告引用行数须注明统计时点与方法；以 LF/ReadAllLines 当前值为准 |

### 维度五：文档说法 vs 代码实现 / 文档内部矛盾

| 编号 | 来源 A | 来源 B | 差异 | 证据路径 + 行号 | 严重度 | 建议 |
|---|---|---|---|---|---|---|
| C-01 | GATEWAY.md 强制 token 规则：config 只留 `inboundTokenRef`、不手填 `change-me-*`、没配 token 一律 403（doc-inventory.md §2.1「自称完成/未完成」+「内部张力」条，按内容锚点检索；旧引 :62/:65 已错位） | 同文配置示例仍写 `"inboundToken": "随机字符串-随便起"`、curl 示例用 `token=change-me-wechat`（doc-inventory.md §2.1「内部张力」条，按内容锚点检索；主笔复核 `:141/170/183`） | **文档内部张力**：强制规则与示例的 `change-me-*` 并存（历史示例未同步） | `_audit-crosscheck/doc-inventory.md` §2.1「内部张力」条（当前 :67，按内容锚点检索）；主笔复核 `D:\whale-girl-3.2.1-full\docs\GATEWAY.md:32,35,141,170,183` | 中 | 示例改用占位符并注明「须替换为真实 token」，与强制规则一致 |
| C-02 | GATEWAY.md 旧 token 保留 24 小时 `rotationGraceSec`（doc-inventory.md §2.1「自称完成/未完成」条，按内容锚点检索；旧引 :63 已错位） | 同文 `:34`「老配置里的 change-me-* 只在轮换窗口内兼容，窗口过后一律拒绝」（doc-inventory.md §2.1「内部张力」条，按内容锚点检索） | 表述可共存但易误读为矛盾；需明确「宽限期」适用范围 | `_audit-crosscheck/doc-inventory.md` §2.1「自称完成/未完成」+「内部张力」条（当前 :64/:67，按内容锚点检索）；主笔复核 `docs\GATEWAY.md:34,38` | 低 | 统一措辞，明确宽限期仅针对轮换 token |
| C-03 | 设置说明.md 声称「存盘即生效、自动重新加载」（doc-inventory.md §2.6「自称完成/未完成」条，按内容锚点检索；旧引 :102 已错位） | 对话实测：Node 不热重载代码，只有 config.json 变化触发 fs.watch 重新加载；改 bot.js/video.js 后必须重启服务（agent-conversations.md:160/S15:5） | **说法 vs 实现有边界**：配置存盘自动重载成立，但代码改动不生效需重启；文档未区分配置与代码 | `_audit-crosscheck/doc-inventory.md` §2.6「自称完成/未完成」条（当前 :105，按内容锚点检索）；`_audit-crosscheck/agent-conversations.md:160` | 中 | 设置说明补注「配置改动即时生效，源码改动须重启服务」 |
| C-04 | 设置说明.md 疑似笔误：「untime\ffmpeg\bin」缺首字母 r（`设置说明.md:207`）、`:209` `vision.maxTokens` 处出现控制字符（初版记 :185/:187，t7 按 grep 更正；doc-inventory.md §2.6「疑似笔误」条，按内容锚点检索） | — | 文档字面瑕疵 | `_audit-crosscheck/doc-inventory.md` §2.6「疑似笔误」条（当前 :108，按内容锚点检索）；主笔复核 `D:\whale-girl-3.2.1-full\docs\设置说明.md:207,209` | 低 | 修正笔误与控制字符 |
| C-05 | 真 @（send_at）从未成功、OCR 关闭、成功 0 次（doc-inventory.md §2.7「明确未闭环」条 + §4 第 10 条，按内容锚点检索；旧引 :114/:180 已错位） | 检查报告 21 第 25 节曾说「send_at 现成能力」初稿（doc-inventory.md §4 第 10 条，按内容锚点检索） | 报告内自我更正；文档侧最终承认未闭环 | `_audit-crosscheck/doc-inventory.md` §2.7「明确未闭环」条（当前 :117）+ §4 第 10 条（当前 :183），按内容锚点检索 | 低 | 保持「未闭环」结论，避免引用初稿 |
| C-06 | 人设优先级：config 的 age=18/masterRoast=true 被 data/persona.json 旧快照 age=23/masterRoast=false 覆盖（doc-inventory.md §2.7「明确未闭环」条 + §4 第 11 条，按内容锚点检索） | 设置说明.md:201-204 亦记载此现象（doc-inventory.md §4 第 11 条，按内容锚点检索） | 文档间一致，但与「config 是唯一真源」的直觉不符，属实现层的快照覆盖 | `_audit-crosscheck/doc-inventory.md` §2.7「明确未闭环」条（当前 :117）+ §4 第 11 条（当前 :184），按内容锚点检索 | 中 | 对外说明「旧 persona.json 快照会覆盖 config」，提示清理旧快照 |
| C-07 | 素材库数量：插件指南「27 张」、README「15 张 GIF」（doc-inventory.md §3.2「自称完成/未完成」+ §3.1「coverage/关键数字」，按内容锚点检索；旧引 :150/:144 已错位） | 检查报告 21「data/stickers/ 2828 文件/2.0GB」（doc-inventory.md §2.7「数据体积」条，按内容锚点检索；旧引 :119 已错位） | 口径不同（导入表情数 vs 目录文件总数），不可直接比较 | `_audit-crosscheck/doc-inventory.md` §2.7「数据体积」条（当前 :122）+ §3.1「关键数字」条（当前 :147）+ §3.2「自称完成/未完成」条（当前 :153），按内容锚点检索 | 低 | 区分「本次导入数」与「目录汇总数」 |
| C-08 | 多个盘符/版本目录并存：`D:\whale-girl-3.2.1-full`（报告对象）、`D:\whale-girl-3.0`（维护手册唯一源码目录）、`F:\whale-girl-3.0-full`（运行目录）、`D:\黄星铭2026 10 24\…`（搬家前旧目录）（doc-inventory.md §4 第 12 条，按内容锚点检索；旧引 :182 已错位） | 当前事实基准取 D:\whale-girl-3.2.1-full，package.json:3=3.37.0 | 文档指向多个目录实例，读者难以判断「当前事实」是哪一份 | `_audit-crosscheck/doc-inventory.md` §4 第 12 条（当前 :185，按内容锚点检索）；主笔复核 `package.json:3` | 中 | 明确唯一权威目录 = `D:\whale-girl-3.2.1-full`，其余标注历史/旁支 |
| C-09 | zip 快照 `docs\设置说明.md`：21337 B / 262 行 / SHA-256 `7881E762…B52`，line 82 为「## 魔咒 admin」（初版 `doc-inventory.md:26` 误记为全体 8/8 identical；插 banner 后该文件 :8 顶部更正横幅 + :26 历史 7/8 注 + :101-102 §2.6「t7 更正」注均已标注历史性） | 【历史 12-11】D 盘：23528 B / 284 行 / mtime 2026-12-11 13:48:57 / SHA-256 `4B45EF5D…E98E`，line 82 新增记忆节；【当前事实 12-13】D 盘：**24947 B / 289 行 / mtime 2026-12-13 00:27:33 / SHA-256 `5A988CC5…DA043`**，记忆节移至 line 87、line 82 空行、首差前移至 line 3 | **快照后 D 盘文档两次更新**：【历史 12-11】8 份 docs 7/8 一致（仅设置说明例外）；【当前事实 12-13】**2/8 一致，6 份因 t4 文档修复分叉**（见 §1.3）。快照与当前事实不可混用 | `_audit-crosscheck/doc-inventory.md` §0 表末行（当前 :26，初版 8/8 说法已过时）+ 顶部 :8 更正横幅 + §2.6 t7 更正注（当前 :101-102），按内容锚点检索；主笔复核 + t4 实测 `D:\whale-girl-3.2.1-full\docs\设置说明.md`（24947 B/289 行/SHA 5A988CC5）与 `_audit-crosscheck\_zip_snapshot\docs\设置说明.md`（21337 B/262 行/SHA 7881E762） | 高 | 报告与台账统一：【历史 12-11】7/8、【当前事实 12-13】2/8；引用设置说明内容标注「快照版 / 12-11 中间版 / 12-13 当前版」三态 |

---

## 四、核对一致项

以下为四方来源互相印证的项目（**按历史快照 / 当前事实口径分列，逐条标注差异**；「核对一致」指编号所引来源在当时口径下互相印证，并非指各维度当前均无实质出入——文档维度当前差异见第 1 条）：

1. **【历史快照 12-11】zip 快照 docs 与 D 盘 docs 7/8 逐字节一致**（唯一例外 `设置说明.md`，新增记忆存储章节；详见 C-09、§1.3）；**【当前事实 12-13】仅 2/8 identical，6 份因 t4 文档修复分叉**（`接入抖音.md`/`看视频.md` 仍一致；分叉 6 份见 §1.3，实测 SHA256 见 final-fix-log）。故「文档 vs 文档」维度当前**并非基本无差异**，对外不得再单引 7/8；其余文档出入仍为「主张 vs 源码」。
2. **用户 8 项功能当前均已落地（源码静态核验）**：voice/视频/网关等模块清单与源码行号一一对应（`source-features.md:26-111`），主笔复核 8 项核心行（见第六节），与 t4 结论一致；**本轮未重跑真服务 / 真生图 / 完整测试套件，不构成端到端实测**。
3. **「本会话唯一 completed 的归档任务」一致**：t4 设置核查完成（attempt 2），t1/t2/t3 failed 均归因网关（`agent-conversations.md:66/83-92`、`workbuddy-conversations.md:86`）。
4. **多任务「失败→重试→成功」链一致**：t4/t5/t6/t8/t12/t18/t19 均有后续成功证据（`workbuddy-conversations.md:83-101`、`agent-conversations.md:122/125/128/137/139/141`）。
5. **t12/t13/t17 复验结论口径一致（对话台账层）**：R1/R2/R3 PASS、R6/R7 误报成立、1335/1335 全绿在对话与 team.json 结项中口径一致（`agent-conversations.md:132/134/138/198`）；**【无法确认】本轮未独立复跑 npm test，票型数字为台账记载，不得升级为「实测事实」**。
6. **3.27.0 修复承诺与源码落地一致**：P1-01/P1-02/P2-03「已修（3.27.0）」在当前源码均可核验（F-07，主笔复核 `src/bot.js:3519-3522`、`server.js:4413,4425`、`src/genGallery.js:300-314`、`config.json:125-126`，与 §三 F-07、§6.2 证据索引三项口径一致）。【无法确认】P2-04（sendBubbles 长文本气泡拆分相关）仅见 zip 历史快照自述「已修（3.27.0）」，本轮未纳入 F-07 证据链、未独立核验，不列入上述已核验项（快照原文：`_audit-crosscheck/_zip_snapshot/docs/检查报告-20261122.md:128`）。
7. **命令/测试口径的最终版一致**：t18 design-reviewer 明确旧草稿数字过时，最终采用 1446/437/947/60/0、1335/1335（`agent-conversations.md:197/226`）。
8. **网关拦截为基础设施故障定性一致**：队长在 team.json 与 t2 台账均记「非工作失败」（`workbuddy-conversations.md:130-141/155`）。

---

## 五、未决与建议

### 5.1 未决事项

- **U-01（t4 12-13 实测已部分关闭）**：`newlife\*` 三份文档是否在当前目录——**已实测确认 `D:\whale-girl-3.2.1-full\newlife\` 目录存在**且含 `README-使用说明.md`、`插件选择性安装指南.md`、`_backup-3.4.0\CHANGELOG.md`（t2/t3 独立实测，risk-register R-05）；但**与 zip 快照内容是否逐字节一致未比对**，此子项维持【无法确认】。原「未核实目录是否存在」的保守表述已作废。
- **U-02**：S8:1 / S9:1 两行 inbox 是 0x00 破损记录（3451/3431 字节），原话不可恢复（`agent-conversations.md:41/261`）；涉及 cmd-auditor/image-auditor 的部分早期对话无法交叉核对。
- **U-03**：`config.json:16/339/389` 明文 API Key 的敏感级别与是否已轮换，本报告不核查（已脱敏），需安全侧单独处理。
- **U-04**：F-06 残留 P2（.bak/.snapshot 同时不存在时丢 visionApiKey/repeat/providerKeys）是否继续修，超出本次对比范围。
- **U-05**：检查报告 21 中「没重启」与「已重启」的时间分界点，需原作者按章节时点标注才能彻底消歧（T-05）。
- **U-06（t7 新增；t4 12-13 更新）**：快照后 D 盘 `docs\设置说明.md` 经两次更新：12-11 中间版 23528 B / 284 行 / mtime 12-11 13:48:57 / SHA `4B45EF5D`（新增记忆节）；**12-13 当前版 24947 B / 289 行 / mtime 12-13 00:27:33 / SHA `5A988CC5`**（记忆节移至 line 87）。zip 仍为 21337 B / 262 行旧版。后续引用需明确「快照版 / 12-11 中间版 / 12-13 当前版」三态。**docs 之外（newlife/config/web）是否还有快照后变更：本次未扩大范围，维持【无法确认】**。
- **U-08（t4 12-13 新增，观察项）**：D 盘 `docs\设置说明.md:3`（文件正文自身）仍写「当前 mtime 2026-12-11 13:48:57 / 本文件是 12-11 更新版」，与该文件的**真实 mtime 2026-12-13 00:27:33** 自相矛盾（t4 实测：文件 line3 文本 vs `Get-Item.LastWriteTime`）。此为文档内容瑕疵，t4 仅登记**不改源文件**；是否修订该行由 captain 另行决定。
- **U-07（t7 新增；2026-12-13 t4 已修复）**：行数口径曾未统一——初版报告/t1–t4 台账存在 `Get-Content.Count` 与 LF/ReadAllLines 混用（如 server.js 曾记 6111、video.js 曾记 1278）。本报告已统一为 LF/ReadAllLines；t4 已将 `source-features.md:5` 旧值更正为当前实测值（server.js 6695、video.js 1351、bot.js 4486、tests 110，均 2026-12-13 复算，LF/ReadAllLines 口径），并补充 server.js +10 / bot.js +8 的行号迁移说明。全队口径已对齐。

### 5.2 总体建议

1. **以源码为唯一当前事实基准**：所有「版本 / 测试数 / 功能状态」对外表述统一引用 `package.json:3`（3.37.0）、当前实测行数与 `source-features.md`，历史报告/对话数字一律标注「历史快照 + 时点」。
2. **修复类结论统一标注「早期缺陷已修」**：F-01～F-07 的早期对话/报告缺陷描述，避免被当作当前现状；这 7 条是本次检查的核心价值——**出入来自文档/对话过时，而非源码未兑现**。
3. **区分基础设施失败与工作失败**：引用 29 条网关拦截消息时，必须并列后续 attempt 成功链，避免误判任务完成度。
4. **规范数字口径**：测试数、控件票型、截图数、文件行数均须带「统计时点 + 统计方法（含 cancelled / 文件类型 / 换行计数）」。
5. **文档一致性整改**：GATEWAY 示例 token、接入微信日期、设置说明笔误与「配置 vs 代码重载」边界、维护手册版本示例与测试数，按第三节 C/V 类逐条修订。
6. **对外口径纠偏**：称呼/主人判定必须讲「加名单 + 填同一名字」两步（F-08）；视频 TTL 以 50 分钟为准（F-09）；区分「模型可控」与「账号欠费画不出图」（F-10）。

#### 5.2.1 对外口径纠偏详表（t5 补充，三条均以源码/实测为准）

| 主题 | 错误/易混口径（勿再用） | 正确对外口径【当前事实】 | 证据（file:line，已按 +8 迁移） |
|---|---|---|---|
| 称呼 / 主人判定（F-08） | 队长一句话「改网页默认称呼『你』即可」「把 userName 改成名字就行」 | 必须**两步**：①在 `config.json` 的 `persona.master.names` **加名单**；②网页「设置」里把 `userName` **填成同一名字**。只改 `userName` 仅写 `data/settings.json`，不动 `persona.master.names`，动作命令仍不认主人 | `agent-conversations.md:164,199,231`；`src/bot.js:725`（VOCATIVE_CMD，原 `:717`+8）；结论已入 ADVICE.md |
| 视频错误状态 TTL（F-09） | 草稿「视频错误状态 2 小时过期」 | TTL = **50 分钟**（`50 * 60 * 1000` ms），不是 2 小时 | `src/bot.js:64` `const VIDEO_STATE_TTL_MS = 50 * 60 * 1000;`（行号未漂移） |
| 模型可控 vs 账号欠费（F-10） | 把「13/13 模型可控真测」与「现在画不出图」混为一谈，或据后者断言功能坏了 | 拆成两件事：**能力上**模型可控（代码层可切换 i2iModel/model/size，源码静态核验可切换；「13/13 真测」为对话台账记载，本轮未独立复跑）；**账号状态**上阿里云百炼欠费（5 模型全 Arrearage，报错 `Access denied…`，为 12-11 对话快照，当前状态【无法确认】），故当前画不出图≠功能缺陷 | `agent-conversations.md:123,197,232`（台账层）；`src/imagegen.js:2377/2379`（+0/+0，哈希未变，静态核验）；`server.js:1677-1681` |

> 以上三条属低风险对外口径纠偏，t4/t5 仅在文档层说明，**未改任何鉴权实现、源码或 config**。

---

## 六、证据索引

### 6.1 引用台账（工作区相对路径）

| 文件 | 用于本报告第几节 |
|---|---|
| `_audit-crosscheck/agent-conversations.md`（264 行） | §2.1、维度二/三/四/五（D1–D13、C1–C11 引用），行号见各差异证据列 |
| `_audit-crosscheck/workbuddy-conversations.md`（169 行） | §2.2、T-01/03/04，行号见证据列 |
| `_audit-crosscheck/doc-inventory.md`（**189 行 / 28970 B，12-13 实测**） | §2.3、维度一/五，行号见证据列 |
| `_audit-crosscheck/source-features.md`（**119 行 / 18469 B，12-13 实测**） | §2.4、维度三/四，行号见证据列 |

> 注（t4，t9 二次复核更新）：以上行数为 t4 二次修改台账后的最终体量，于 2026-12-13 t9 重新实测（`[System.IO.File]::ReadAllLines(...,UTF8).Length` + `Get-Item.Length`）：doc-inventory=**189 行/28970 B**（t4 在 :8 前插 2 行更正横幅后）、source-features=**119 行/18469 B**（t4 更正 :78 鉴权锚点长注后）；agent-conversations=264、workbuddy-conversations=169、final-verification=181 与自述一致。t4 旧稿 doc-inventory=187/28248、source-features=119/18228 及更早的 186/118 均已作废，不再标「12-13 实测」。

### 6.2 主笔独立复核的源码/文档行

除特别标注「zip 快照 / _audit-crosscheck」者外，下列路径前缀均为 `D:\whale-girl-3.2.1-full\`；行数按 §1.2 的 LF/ReadAllLines 口径（t7 已统一）。本表行号/数值是 **12-11 审计当时取值【历史快照】**；【当前事实】见本节末「快照 vs 当前事实对照」。引用当前源码请按 server.js +10 / bot.js +8 迁移行号；**引用 `_audit-crosscheck/doc-inventory.md` 请按「插 banner 后 +2」迁移行号（t4 在该文件 :8 前插入 2 行更正横幅），或改用 §2.x/§4 章节标题 + 关键句内容锚点检索（t9 已将本报告所有 doc-inventory 行号引用改为内容锚点，以免再次漂移）。**

| 复核对象 | 行号/值 | 支撑结论 |
|---|---|---|
| `package.json:3` | `3.37.0` | V-01/V-02/V-03 |
| 根 `CHANGELOG.md:3` | `## 3.37.0`（文件 167533 B / mtime 2026-11-29） | V-01/V-02 |
| `src/imagegen.js:2369-2380` | `model: img.i2iModel || img.model || DEFAULT_I2I_MODEL`、`size: img.size || DEFAULT_SIZE` | F-03 |
| `server.js:2856-2865` | tgt 作用域问题历史注释 + `let imageFailReason = ''` | F-01 |
| `server.js:2869-2878` | `await generateChatImage(runtime, {...shotKind, outfitId...})` | F-01/F-02 |
| `src/bot.js:61-64` | `const VIDEO_STATE_TTL_MS = 50 * 60 * 1000` | F-09 |
| `src/bot.js:4478 行 / 266662 B`（LF=4478, UTF-8 ReadAllLines=4478, mtime 2026-12-11 13:52:53） | 实际行数 | N-09 |
| `src/video.js` = **1351 行**（LF/ReadAllLines，t7 复算；57163 B，mtime 2026-12-10 15:34:03） | 实际行数 | N-08 |
| `server.js` = **6685 行**（LF/ReadAllLines，t7 复算；337737 B） | 实际行数 | §2.4 |
| `docs\维护手册.md:73-74` | `322 条`、`23 项` | N-05 |
| `docs\检查报告-20261121.md:3/4/6/7/1255` | 体检时间 01:45~08:45、version 3.26.0、没重启/没发消息、唯一删 41MB、页脚 07:22（mtime 23:16:11） | V-05/T-05 |
| `docs\检查报告-20261121.md:780/782/887` | 「服务+桥接已重启」「真的发了朋友圈」「端到端实测通过」 | T-05 |
| `docs\检查报告-20261122.md:13/17/32/35/125-128` | 1065 项/60 项、261.7s、package=3.26.0、P1-01/02/P2-03「已修（3.27.0）」 | N-05/F-07 |
| `_audit-crosscheck\_zip_snapshot\newlife\_backup-3.4.0\CHANGELOG.md:3`（**zip 快照**；初版误列于 D 盘标题下，t7 修正：D 盘 `D:\whale-girl-3.2.1-full\newlife\_backup-3.4.0\CHANGELOG.md` 实际也存在且同为 `## 3.4.0`，但本报告核对的是快照件） | `## 3.4.0` | V-02 |
| `docs\GATEWAY.md:32/34/35/38/141/170/183` | 强制 token 规则 + change-me 示例 | C-01/C-02 |
| `docs\接入微信.md:3` | `最后更新：2026-10` | V-04 |
| `config.json:563-564` | `"provider": "dashscope"`、`"model": ""` | F-03 |
| `config.json:125-126` | `"burstTimes": 12`、`"burstSeconds": 60` | F-07 |
| `src/bot.js:3519-3522` | 注释：`以前这里传的是 names: []` → 改走 `/api/friends/requests` | F-07 |
| `server.js:4413/4425` | `/api/image/delete`、`/api/image/rename` 接口 | F-07 |
| `src/genGallery.js:300-314` | module.exports 含 `rename` | F-07 |
| `tests\*.test.js` | 【历史快照 12-11】**108 个**测试文件（t7 复算，初版误记 107）；【当前事实 12-13】110 个 | N-04 |
| `docs\设置说明.md`（D 盘）vs `_audit-crosscheck\_zip_snapshot\docs\设置说明.md`（zip 快照） | 【历史 12-11 中间版】D 盘 23528 B/284 行/mtime 12-11 13:48:57/SHA `4B45EF5D…E98E`（首差 `:82`）；【当前事实 12-13】D 盘 **24947 B/289 行/mtime 12-13 00:27:33/SHA `5A988CC5…DA043`**（记忆节 line87、首差 line3）；zip 21337 B/262 行/SHA `7881E762…B52` | C-09 / 一致性 BLOCKER |
| `.agent-teams\archive\whale-diff-audit-1211\team.json:4` | description 字段 = 用户原话（初版误引 `:245`；路径实测 601 行，缺 `archive/` 段不可解析） | MAJOR-1 / P-4 |

#### §6.2.1 快照 vs 当前事实对照（t5 统一，LF/ReadAllLines 口径）

| 对象 | 【历史快照】本报告 12-11 取值 | 【当前事实】12-13 复算（t2 备份覆盖、captain 确认，权威） | 行号迁移 |
|---|---|---|---|
| `server.js` | 6685 行 / 337737 B | **6695 行 / 338768 B** | 报告内 server.js 行号 +10（3355→3365、2856→2866、3561→3571、3636→3646、4413→4423、4425→4435） |
| `src/bot.js` | 4478 行 / 266662 B | **4486 行 / 267574 B** | 报告内 bot.js 行号 +8（717→725、3383→3391、3519→3527）；F-04 POV 修复块当前 3391–3398（t4 实测 `:3391`=图片兜底行、`:3398`=「不出现手机和手臂」） |
| `src/video.js` | 1351 行 / 57163 B | **1351 行 / 57163 B**（无漂移） | 无 |
| `tests\*.test.js` | 108 个 | **110 个** | — |
| 版本 `package.json:3` | 报告当时记 3.26.0 / 3.27.0 | **3.37.0**（无漂移，报告成文时已是 3.37.0，属报告记载滞后） | 无 |

> **台账行号位移（t9 新增，与 `server.js` +10 / `src/bot.js` +8 并列的第三类迁移）**：t4 在 `_audit-crosscheck/doc-inventory.md:8` 前插入 2 行更正横幅，使该文件全部行号整体 **+2**；本报告所有指向 doc-inventory.md 的引用在 t9 已统一改为「§2.x/§3.x/§4 章节标题 + 关键句内容锚点」，不再写死行号（写死会随插入再次错位）。若需按行号跳转，按「旧行号 +2」迁移；关键落点：V-01 → §2.7 :111 / §4 :174，V-03 → §2.5 :91，V-04 → §2.2 :70，N-05 → §2.5 :95-96，C-09 → §0 :26 + :8 横幅 + §2.6 :101-102。

> 6 份源码/config 文件 SHA256 与 t2 备份逐一一致（见 `_audit-refine/fix-log.md` §3.1、本轮 `_audit-refine/optimization-log.md`）：漂移发生在 12-12 备份前，**非本轮改动**。所有对外引用以【当前事实】列为准。

> **鉴权锚点更正（t4 独立实测，仅改引用不碰实现）**：旧稿将 `server.js:3017-3020` 引作「回环放行 / 无鉴权 P0 已撤回」证据，实测该处为**模型 provider 校验**（`if (typeof body.provider === 'string' …)` / `if (!PROVIDERS[provider]) throw`），非鉴权代码。真锚点：`checkBridgeAuth` `server.js:3314-3341`（`strictBridgeAuth` 开关 `:3330`、回环放行 `:3333-3339`）、`checkActAuth` `server.js:3352-3360`；路由表 10 页 dispatch 在 `:3365`。T-07（维度二）已据此更正；`_audit-refine/fix-log.md`、`baseline-action-list.md` 同类误引见 final-fix-log。
>
> 说明：所有源码/配置引用均为**行号级可解析证据**；`_audit-crosscheck/doc-inventory.md` 的引用在 t9 已统一改为**章节标题 + 关键句内容锚点**（t4 在该文件 :8 前插 banner 致行号整体 +2，写死行号会二次错位；迁移说明见 §6.2.1）；`config.json` 中 API Key 行（16/339/389）仅标注行号用于提示脱敏，未引用任何明文内容。

### 6.3 t4 修复实施记录（2026-12-13）

> 本节由 fix-implementer 在「修复」阶段追加。仅改 D:\whale-girl-3.2.1-full\docs\ 下文档与本工作区报告/台账；源码、config.json、密钥、token 实体均**未改动**（逐处前后对比见 `_audit-refine/fix-log.md`）。

- **V-01 / V-05 / T-05**：`docs\检查报告-20261121.md` 开篇将 3.26.0 标注为历史快照（当前以 package.json:3=3.37.0 为准），将「没重启/没发消息」改为「首轮」时点并说明后续章节按时间推进，页脚生成时间 07:22 更正为 23:16。`docs\检查报告-20261122.md` 头部补版本快照标注。
- **V-03 / N-05**：`docs\维护手册.md` 版本规则示例从 3.0.x/4.0.0 旧值更新为当前 3.37.x 版本线，测试数 322 / release-check 23 项标注为历史快照并并列当前报告值 1065 / 60。
- **V-04**：`docs\接入微信.md:3` 最后更新由「2026-10」更正为「2026-10-25」。
- **C-01 / C-02**：`docs\GATEWAY.md` 配置示例改用 `inboundTokenRef`、curl 示例 token 改占位符 `<你的真实token>`，明确 change-me-* 非有效凭据、24 小时宽限期仅适用于轮换的真实旧 token。
- **C-03 / C-04 / C-06 / C-07 / C-09**：`docs\设置说明.md` 补「配置即时生效 vs 源码改动需重启」边界、修正 `untime`→`runtime` 笔误与 `vision.maxTokens` 前的 U+000B 控制字符、补 persona.json 快照覆盖优先级与素材数口径说明、加「快照后更新版」标注。
- **U-07**：`_audit-crosscheck\source-features.md:5` 行数旧值更新为当前实测（server.js 6695 / video.js 1351 / bot.js 4486 / tests 110），并补 +10/+8 行号迁移说明。
- **仅登记不改**：C-08（权威目录）、U-01（newlife 当前目录）、U-02（0x00 破损）、U-03（config 明文 Key，安全侧）、U-04（残留 P2）、U-05（时间分界点需原作者）、U-06（全盘复查范围）、D-T07（合同状态）、V-02（`newlife\_backup-3.4.0\CHANGELOG.md` 在 docs/ 写入范围之外，仅在此处标注其性质）。

### 6.4 t5 优化实施记录（2026-12-13）

> 本节由 optimizer 在「优化」阶段追加。仅做文档/台账层口径一致性优化，源码、config.json、密钥、token 实体未改（哈希复核见 `_audit-refine/optimization-log.md`）。

- **统一行数口径**：§1.2 与 §6.2.1 明确【历史快照 12-11】6685/4478/1351/108 vs【当前事实 12-13】6695/4486/1351/110，对外一律引用当前事实；N-04、§6.2 证据表对应行加双值标注。
- **快照 vs 当前事实标注**：§1.3、§6.2 表头、§6.2.1 对照表三处加显式标签，避免 12-11 取值被当作当前事实。
- **§5.2 对外口径纠偏**：新增 §5.2.1 详表，逐条固化称呼两步、视频 TTL 50 分钟、模型可控≠账号欠费三条对外口径（含 file:line 证据）。
- **CHANGELOG 条目整理**：见 `_audit-refine/optimization-log.md` §3 汇总，本报告不重复展开。

（报告结束。本报告为交叉对比结论，供用户与独立复核员 report-verifier 核验。）
