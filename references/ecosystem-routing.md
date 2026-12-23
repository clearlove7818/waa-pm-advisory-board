# 现役 PM 技能生态硬切边界与跨端接力表（`11 + 1`）

本顾问团采用**手动触发（`MANUAL-ONLY`）**，专守**「立项前与阶段门价值及投入层级（`L0–L3`）裁决」**唯一生态位，不与下游交付技能撞车；外部专业盲区唯一真源见 [SKILL.md](../SKILL.md) §五，本表不重复列举。

> **独立运行声明**：本包为纯静态文本单包、零脚本，100% 独立可用。未装下方技能或 `waa-agent-delegation` 时仍完整输出裁决与盲区；下方口令仅作按需接力，不自动串联、不抄录他包正文。

## 一、核心边界硬切（1 秒分流）

| 易混淆技能 | 它的唯一职责 | `waa-pm-advisory-board` 的唯一职责 | 1 秒分流判据 |
|---|---|---|---|
| **`pm-review-board`**（最核心硬切） | **已有交付物六角质检**：从产/研/测/设/运/法 6 角色审**已有 PRD / 原型**完备性、可研测性与合规 | **立项前与阶段门价值及层级裁决**：用四透镜判**今天该不该投、投哪档（`L0–L3`）、赌什么、最坏亏多少、先查什么** | 拿已有 PRD/原型问「能否过评审、漏没漏异常态」→ `pm-review-board`；拿想法/提案/实测数据问「值不值、投哪档、过不过门」→ 本顾问团 |
| **`grilling`** | 早期想法发散时，逐题逼问设计边界与未决项 | 对有轮廓提案做四透镜压测、分账与行动裁决 | 连对象与问题都没轮廓 → `grilling`；已有议题判值不值与投哪档 → 本顾问团 |
| **`pm-method-mom-test`** | 逐句写不诱导访谈提纲、洗访谈空话 | 诊断风险与交易账，缺行为证据时路由给它 | 写访谈提纲或洗访谈记录 → `pm-method-mom-test` |
| **`pm-method-story-mapping`** | 已拍板后排用户旅程骨架、切最小 MVP | 裁决「要不要做 / 投哪档」与 Outcome 是否成立 | 已过立项关、只问首版怎么切 → `pm-method-story-mapping` |

## 二、跨四端接力矩阵（11 项现役：10 项 `pm-*` + `grilling`；+ 1 项备用池：`product-manager-skills`）

在报告末尾按轻重双模附带最紧迫缺口（**轻量快判 0–1 条 / 完整纪要 1–2 条**；AGY / Claude / OpenCode 用 **`/`**，Codex 用 **`$`**）。**每条输出口令须把本轮冻结的 `Outcome + 最危险假设/卡点 + 已锁定约束` 填成可直接复制的具体实参**，不留空模板占位符：

| 暴露缺口 | 目标技能实名 | 定位 | 跨端接力起手句模板（输出时替换为本轮冻结实参） |
|---|---|---|---|
| 想法过散，核心边界未定 | `grilling` | 现役（1/11） | `/grilling` 或 `$grilling`：围绕 `<Outcome>` 逐题逼问 `<核心卡点>` 边界，守住 `<已锁定约束>` 并给推荐项 |
| 缺行为证据，需防诱导访谈 | `pm-method-mom-test` | 现役（2/11） | `/pm-method-mom-test` 或 `$pm-method-mom-test`：围绕 `<Outcome>` 的 `<最危险假设>` 写不提方案访谈提纲，在 `<已锁定约束>` 下只问过去真实行为与代价 |
| 需定量调研或查问卷诱导题 | `pm-survey-designer` | 现役（3/11） | `/pm-survey-designer` 或 `$pm-survey-designer`：针对 `<Outcome>` 的 `<最危险假设>` 设计精简问卷，在 `<已锁定约束>` 下排诱导题并标决策阈值 |
| 需四维拆竞品找差异化 | `pm-competitor-deconstructor` | 现役（4/11） | `/pm-competitor-deconstructor` 或 `$pm-competitor-deconstructor`：围绕 `<Outcome>` 对比 `<竞品与卡点>`，在 `<已锁定约束>` 下按策略/功能/体验/增长拆差异化 |
| 立项过关，要排骨架切 MVP | `pm-method-story-mapping` | 现役（5/11） | `/pm-method-story-mapping` 或 `$pm-method-story-mapping`：基于 `<Outcome>` 拆 backbone 骨架，在 `<已锁定约束>` 下横切验证 `<关键卡点>` 的最小 MVP |
| 立项过关，要写可评审 PRD | `pm-prd-writer` | 现役（6/11） | `/pm-prd-writer` 或 `$pm-prd-writer`：基于已确认 `<Outcome>` 与 `<已锁定约束>` 写可评审 PRD，重点补齐 `<核心卡点>` 异常态与非功能约束 |
| 多需求争资源，需排期砍范围 | `pm-prioritization-engine` | 现役（7/11） | `/pm-prioritization-engine` 或 `$pm-prioritization-engine`：围绕 `<Outcome>` 与 `<已锁定约束>`，用 RICE 与 Kano 排序 `<候选需求清单与卡点>` 并给砍留建议 |
| PRD / 原型已成，要六角过会 | `pm-review-board` | 现役（8/11） | `/pm-review-board` 或 `$pm-review-board`：围绕 `<Outcome>` 与 `<已锁定约束>`，从产/研/测/设/运/法六视角审 `<PRD 路径或正文>`，重点核查 `<核心卡点>` |
| 需给核心 Outcome 设计埋点 | `pm-tracking-spec-writer` | 现役（9/11） | `/pm-tracking-spec-writer` 或 `$pm-tracking-spec-writer`：围绕 `<Outcome>` 与 `<最危险假设>` 设计埋点事件、口径与 QA 验收清单，满足 `<已锁定约束>` |
| 需做指标下跌/漏斗/留存归因 | `pm-analytics` | 现役（10/11） | `/pm-analytics` 或 `$pm-analytics`：围绕 `<Outcome>` 分析 `<实测数据或卡点>`，在 `<已锁定约束>` 下拆解漏斗与留存归因并给决策建议 |
| 需对上线版本或实验做复盘 | `pm-postmortem-writer` | 现役（11/11） | `/pm-postmortem-writer` 或 `$pm-postmortem-writer`：对照 `<原定 Outcome>` 与 `<实测结果/卡点>` 做根因复盘，在 `<已锁定约束>` 下列改进行动与 owner |
| 命中 [SKILL.md](../SKILL.md) §五第 ① 类盲区 | `product-manager-skills` | 备用池（+1） | 备有 `product-manager-skills` 时提示按需临时启用，带入 `<Outcome + 盲区卡点 + 已锁定约束>` 聚焦压测，用完关闭防抢触发；未备有则对接专科资料或负责人 |
