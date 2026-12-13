# 三级审核 L3：合理性与未验证信息（最终门禁）

> 审核人：audit-level3-reasonableness（AgentTeams whale-girl-final-1213 / t7，attempt 2 / attempt_id `97726b9c-a7a0-4b00-992b-95afb70080a2`）
> 审核时间：2026-12-13（Asia/Shanghai）
> 审核性质：**只读终审**；本文件为新增审核产物，未改任何被审文件、源码、config、密钥、token 或鉴权实现。
> 复审对象（绑定当前字节，实测 SHA12）：报告 `检查报告-whale-girl-对比-20261211.md` = `00D7EB3063B1`（63127 B / 298 行）；`_audit-refine/final-fix-log.md` = `DD8C9BDF58AE`（27186 B / 265 行）；`_audit-refine/risk-register.md` = `8355F94E0FAE`（18365 B / 161 行）；`_audit-refine/level2-logic-review-round2.md` = `A3BD62355E95`。与 t13/t14 绑定字节一致（gate 提示 t10/t11 已被 t13 supersede）。
> 前置：t13（L1 事实来源）verdict=pass；t14（L2 逻辑性）verdict=pass，均绑定当前字节。满足「L3 在 L1/L2 PASS 后进行」。

---

## 结论：**PASS**（三级审核整体通过；GitHub 发布仅在 R-01/R-02/R-03 白名单条件下授权）

六项 L3 判据逐项通过；1 条非阻断「发布注意事项」（跨台账 `sk-` 措辞不一致）已披露并给出对外口径约束，不影响结论安全/正确性，不触发返工。t8 发布须强制套用 risk-register §6 的 P0 白名单纪律（见第六节）。

---

## 一、结论合理性（6/6 PASS）

| 判据 | 证据 | 判定 |
|---|---|---|
| 核心因果「对话/文档过时 ≠ 源码未兑现」 | 报告 :121 维度三导语、:197 §5.2#2；F-01~F-07 逐条给早期说法→当前源码 | PASS |
| 静态核验未被表述为端到端实测 | :9 / :75 / :171 / :174 / :209 五处显式限定「未重跑真服务/真生图/完整测试套件」；1335/1335 标「台账记载未独立复跑」 | PASS |
| 版本/测试/行数口径带时点与方法 | :31/:35/:263-267 历史 6685/4478/1351/108 vs 当前 6695/4486/1351/110；LF≠Get-Content 四例；结论引用一律走【当前事实】 | PASS |
| docs 一致性三态自洽 | :8/:40/:41/:162/:170 历史 7/8、当前 2/8（6 份分叉 SHA12）、三态版本标注；未把 7/8 当现状 | PASS |
| 差异分级与严重度合理 | :92 定义 高/中/低；各表严重度列未越级，L2 判「未破坏」 | PASS |
| P2-04 结论不超出证据（L2 返工） | :175 核验列表仅 P1-01/P1-02/P2-03；P2-04 另立【无法确认】句并留快照出处，不静默删除、不否定其可能已修（L2 round2 §一） | PASS |

## 二、风险披露充分性（PASS，非但充分且偏保守）

- **P0 发布阻断披露完整**：risk-register R-01（zip 内 config.json `sk-[A-Za-z0-9]{8,}` 命中 1 + 多份 credential/cookie 文件）、R-02（pan123-capture.json 6 处 authorization / 64 位 loginuuid / 19 个长 hex）、R-03（「未改 ≠ 可发布」）均给出触发条件、结构证据、无法确认边界与缓解建议（白名单 + 轮换）。§6 checklist 明确 P0 动作。
- **高风险锚点/时点披露完整**：R-06 鉴权锚点 3017-3020 误引→真锚点 3314-3360（报告 :115/:273 已更正）；R-11/R-12/R-15 对外口径与漂移横幅均固化。
- **边界残留披露完整**：R-09 F-06「P0/P1 已修、残留 P2 未修」（报告 :130/:188）；R-04 FileClassifier 排除项「排除的是差异判定范围，非发布范围」标签清楚。
- 判定：风险披露强度高于最低要求，无「以 PASS 掩盖风险」情形。PASS。

## 三、未验证信息（U 项）核查（PASS）

逐项确认「显式列为 U 项 + 未被当作事实」：

| 项 | 报告出处 | L3 核查 |
|---|---|---|
| U-01 newlife 逐字节一致 | :185 | 目录存在已实测（子项关闭），逐字节比对仍标【无法确认】——未被当作事实。PASS |
| U-02 0x00 破损 inbox | :186 | 原话不可恢复，标无法确认。PASS |
| U-03 config 明文 Key 敏感性/轮换 | :187 | 明确「本报告不核查（已脱敏）」，交安全侧。PASS |
| U-04 F-06 残留 P2 | :188 | 标「超出本次对比范围」未修。PASS |
| U-05 重启时间分界 | :189 | 需原作者，未臆断。PASS |
| U-06 docs 外变更 | :190 | 仅核 8 docs，其余维持无法确认。PASS |
| U-07 行数口径 | :192 | 已统一并标旧值作废。PASS |
| U-08 设置说明:3 mtime 自相矛盾 | :191 | 仅登记不改源，标观察项。PASS |
| D-T07 / 端到端真实性 / 账号欠费当前态 / P2-04 | :115 / :174 / :209 / :175 | 均显式【无法确认】或台账记载，未升级为实测事实。PASS |

未发现任何「无法确认项被当作事实引用」的反例。PASS。

## 四、对外口径可安全引用（PASS）

§5.2.1 三条口径逐条固化且带 file:line 证据：①称呼两步（config `persona.master.names` 加名单 + 网页 `userName` 填同名，:207）；②视频 TTL 50 分钟（:208，`bot.js:64`）；③模型可控 ≠ 账号欠费（:209，能力层/账号层拆分，欠费状态标 12-11 快照、当前无法确认）。R-11~R-14 补充「网关拦截与账号无关」≠「生图与账号无关」的分层约束。对外引用安全、无一句话错误修法残留。PASS。

## 五、敏感信息脱敏核查（PASS，含实测）

- 报告 :6 声明「`config.json:16/339/389` 含明文 API Key，本报告一律脱敏，不引用原文」——通读报告未见任何明文密钥。
- 实测（只读、计数与结构判定，未打印明文）：`_audit-refine/**` 全库 grep `sk-[A-Za-z0-9]{16,}` = **0 命中**；报告中 `sk-` 命中均为 `risk-register` 一词的假阳性（`ri-sk-register`），非密钥。
- 账号侧 `config.json` 独立核验：`sk-` 字面子串 = 3、`sk-[A-Za-z0-9]{8,}` 模式 = **1**；行 16/339/389 `Contains('sk-')=True / TrimStart().StartsWith('sk-')=False`、行长 52/132/133。所有台账仅记「存在性/行长/命中计数」，无明文值。
- 判定：产物脱敏达标，无明文泄露。PASS。

## 六、公开发布泄露/误导核查（PASS + 强制条件）

- **泄露**：审计产物（报告 + `_audit-refine/*.md`）本身不含明文密钥/凭据（见第五节）。真正泄露源是 zip / config.json / pan123-capture.json / token 实体——这些**不在报告与审计产物内**，但可能被 t8 误纳入整工作区打包。risk-register §6 P0 checklist 已给出可执行白名单（不推上述文件 + 轮换 sk- Key）。**L3 PASS 不豁免此纪律**：t8 必须按白名单发布，否则泄露风险仍在。
- **误导**：无「静态核验冒充实测」「7/8 冒充现状」「一句话改称呼修命令」等对外误导口径残留。

### 6.1 发布注意事项（非阻断·需 t8 知悉）

跨台账存在一处 `sk-` 措辞不一致，**不影响安全结论，不触发返工**，但对外引用须锁定正确口径：

- `risk-register` R-01/R-03：「zip/D 盘 config.json `sk-` 命中 1，真实 `sk-` 前缀特征 / 含 `sk-` 前缀」——本轮实测证实其**正确**（`sk-[A-Za-z0-9]{8,}` 模式 = 1）。
- `final-fix-log` §1.5/§4 与 `final-verification:133` 更正注：「final-verification『含 sk- 前缀特征』为过度断言；是否含 sk- 前缀未核验」——该表述基于 `TrimStart().StartsWith('sk-')=False`（值形如 `"apiKey": "sk-…"`，行首是引号故 StartsWith=False），把「行首起始」误当「值内含前缀」；相对本轮实测（Contains=True ×3、模式 ×1）属**过时/过窄断言**。
- **一致性**：两份台账都同意「存在真实 API Key、须脱敏、须轮换」，仅对「是否称 sk- 前缀」的语义粒度不同；保守方向未反转，不构成误导。
- **对外口径约束（给 t8）**：安全口径一律以 **R-01 的「含真实 sk- 密钥→视同已泄露→轮换 + 禁止发布 config/zip」** 为准；不得把 final-fix-log 的「过度断言/未核验」脚注当作「无密钥/无需轮换」引用。最终报告（对外主件）措辞 :6 正确，无需改。

## 七、三级审核总判定

| 级别 | 审核 | verdict | 绑定字节 |
|---|---|---|---|
| L1 事实来源与数据信源 | t13（L2 返工后重审） | PASS | 当前字节 |
| L2 逻辑性 | t14（round2） | PASS | 当前字节 |
| L3 合理性与未验证信息 | t7（本文件） | PASS | `00d7eb30` / `dd8c9bdf` |

**三级审核整体 = PASS。** 依契约，L3 PASS 授权 GitHub 发布，但发布行为须满足第六节强制条件（risk-register §6 P0 白名单：不推 zip / config*.json / pan123-capture.json / *.token / data/secrets；轮换已暴露的 sk- Key；对外按 §5.2.1 与 R-01 口径）。本审核全程只读，未改任何被审文件。

---

## 附：本轮实测命令（只读证据）

```
# 绑定字节
$base='D:\Users\马老板\Downloads\liaoyian'; foreach($p in @('检查报告-whale-girl-对比-20261211.md','_audit-refine\final-fix-log.md','_audit-refine\risk-register.md','_audit-refine\level2-logic-review-round2.md')){ $f=Join-Path $base $p; (Get-FileHash -LiteralPath $f -Algorithm SHA256).Hash.Substring(0,12); (Get-Item -LiteralPath $f).Length; [System.IO.File]::ReadAllLines($f,[Text.Encoding]::UTF8).Length }
# 产物脱敏（0 命中）
grep -rn "sk-[A-Za-z0-9]{16,}" _audit-refine/     → No matches found
# config 结构计数（不打印明文）
$p='D:\whale-girl-3.2.1-full\config.json'; $txt=[System.IO.File]::ReadAllText($p,[Text.Encoding]::UTF8); ([regex]::Matches($txt,'sk-')).Count=3; ([regex]::Matches($txt,'sk-[A-Za-z0-9]{8,}')).Count=1; lines 16/339/389: Contains=True, StartsWith=False, len 52/132/133
```

（level3-reasonableness-review 结束。审核人：audit-level3-reasonableness / t7。）
