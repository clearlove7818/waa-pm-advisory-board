# 现役 PM 技能生态硬切边界与跨端接力表（`11 + 1`）

本顾问团采用**手动三锁（`MANUAL-ONLY`）**，专守**「立项前战略价值与投入层级（`L0–L3`）裁决」**唯一生态位，不与下游交付技能撞车。

> **独立运行声明**：本包为**纯静态文本单包、零脚本**，100% 独立可用。未装下方技能或 `waa-agent-delegation` 时仍完整输出裁决与盲区；下方口令仅作按需接力，不自动串联、不抄录他包正文。

## 一、核心边界硬切（1 秒分流）

| 易混淆技能 | 它的唯一职责 | `waa-pm-advisory-board` 的唯一职责 | 1 秒分流判据 |
|---|---|---|---|
| **`pm-review-board`**（最核心硬切） | **已有交付物六角质检**：从产/研/测/设/运/法 6 角色审**已有 PRD / 原型**完备性、可研测性与合规 | **立项前价值与投入层级裁决**：用四透镜判**今天该不该投、投哪档（`L0–L3`）、赌什么、最坏亏多少、先查什么** | 拿已有 PRD/原型问「能否过评审、漏没漏异常态」→ `pm-review-board`；拿想法/提案问「该不该做、批不批、为何不迁、先验什么」→ 本顾问团 |
| **`grilling`** | 早期想法发散时，逐题逼问设计边界与未决项 | 对有轮廓提案做四透镜压测、分账与行动裁决 | 连对象与问题都没轮廓 → `grilling`；已有议题判值不值与投哪档 → 本顾问团 |
| **`pm-method-mom-test`** | 逐句写不诱导访谈提纲、洗访谈空话 | 诊断风险与交易账，缺行为证据时路由给它 | 写访谈提纲或洗访谈记录 → `pm-method-mom-test` |
| **`pm-method-story-mapping`** | 已拍板后排用户旅程骨架、切最小 MVP | 裁决「要不要做 / 投哪档」与 Outcome 是否成立 | 已过立项关、只问首版怎么切 → `pm-method-story-mapping` |

## 二、跨四端接力矩阵（11 项现役 + 1 项备用池）

在报告末尾（轻量快判 `④` / 完整纪要 `[5]`）挑 **1–2 条最紧迫缺口**输出口令（AGY / Claude / OpenCode 用 **`/`**；Codex 用 **`$`**）：

| 暴露缺口 | 目标技能实名 | 定位 | 跨端接力起手句（`/` 或 `$`） |
|---|---|---|---|
| 想法过散，核心边界未定 | `grilling` | 现役（1/11） | `/grilling` 或 `$grilling`：围绕「`<议题>`」逐题逼问未定边界并给推荐项 |
| 缺行为证据，需防诱导访谈 | `pm-method-mom-test` | 现役（2/11） | `/pm-method-mom-test` 或 `$pm-method-mom-test`：围绕「`<最危险假设>`」设计不提方案访谈提纲，只问过去真实行为与代价 |
| 需定量调研或查问卷诱导题 | `pm-survey-designer` | 现役（3/11） | `/pm-survey-designer` 或 `$pm-survey-designer`：针对「`<待验假设>`」设计精简问卷、排诱导题并标决策阈值 |
| 需四维拆竞品找差异化 | `pm-competitor-deconstructor` | 现役（4/11） | `/pm-competitor-deconstructor` 或 `$pm-competitor-deconstructor`：对比 `<竞品>`，按策略/功能/体验/增长拆可借鉴、不可抄与差异化 |
| 立项过关，要排骨架切 MVP | `pm-method-story-mapping` | 现役（5/11） | `/pm-method-story-mapping` 或 `$pm-method-story-mapping`：把「`<已定方向>`」拆 backbone 骨架并横切最小可走通 MVP |
| 立项过关，要写可评审 PRD | `pm-prd-writer` | 现役（6/11） | `/pm-prd-writer` 或 `$pm-prd-writer`：基于已确认 Outcome 与边界写可评审 PRD，补异常态与非功能约束 |
| 多需求争资源，需排期砍范围 | `pm-prioritization-engine` | 现役（7/11） | `/pm-prioritization-engine` 或 `$pm-prioritization-engine`：用 RICE 与 Kano 排序这批过关需求并给先做/后做/砍掉建议：`<清单>` |
| PRD / 原型已成，要六角过会 | `pm-review-board` | 现役（8/11） | `/pm-review-board` 或 `$pm-review-board`：从产/研/测/设/运/法六视角审 `<PRD 路径或正文>`，只列真阻断、缺口与改法 |
| 需给核心 Outcome 设计埋点 | `pm-tracking-spec-writer` | 现役（9/11） | `/pm-tracking-spec-writer` 或 `$pm-tracking-spec-writer`：基于「`<Outcome 与核心链路>`」出埋点事件、口径与 QA 验收清单 |
| 需做指标下跌/漏斗/留存归因 | `pm-analytics` | 现役（10/11） | `/pm-analytics` 或 `$pm-analytics`：分析 `<数据或现象>`，拆解漏斗与留存归因并给决策建议 |
| 需对上线版本或实验做复盘 | `pm-postmortem-writer` | 现役（11/11） | `/pm-postmortem-writer` 或 `$pm-postmortem-writer`：基于「`<原定 Outcome、实测数据与记录>`」出根因复盘与改进 owner |
| 定价/SaaS 财务/PLG/AI 评测盲区 | `product-manager-skills` | 备用池（+1） | 已备有 `product-manager-skills` 时提示按需临时启用聚焦该子问题压测，用完关闭防抢触发；未备有则建议对接真实专科资料或负责人 |
