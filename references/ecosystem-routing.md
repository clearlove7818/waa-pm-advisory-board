# 现役 PM 技能生态硬切边界与跨端接力表（`11 + 1`）

本顾问团采用**手动三锁（`MANUAL-ONLY`）**零隐式碰撞，只守**「立项前战略价值与投入层级决策」**唯一生态位，绝不重复造下游执行交付技能的轮子。

> **无强制外部依赖声明**：本技能包（14 份静态纯文本文件，0 脚本）**100% 独立运行**。未安装下方任何下游技能或未安装 `waa-agent-delegation` 时，本顾问团仍完整产出终裁纪要与诚实盲区边界；下方接力口令仅作按需可选的下一步指引，绝不越权跨技能自动串联，也绝不把其他技能正文抄入本包。

## 一、核心边界硬切（1 秒区分，严防撞车）

| 易混淆技能 | 它的唯一职责 | `waa-pm-advisory-board` 的唯一职责 | 1 秒分流判据 |
|---|---|---|---|
| **`pm-review-board`**（最核心硬切边界） | **已有交付物六角过会质检**：从产品、研发、测试、设计、运营、法务 6 角色检查**已有 PRD / 原型**是否完备、可开发、可测试、合规 | **立项前战略价值与投入层级裁决**：用 Cagan / Torres / 俞军 / Perri 四透镜判断**今天该不该投入、投到哪一档（`L0–L3`）、值不值得、赌什么、最坏亏多少、先查什么** | 拿着已有 PRD/原型问「能不能过评审 / 漏没漏异常态和字段」→ `pm-review-board`；拿着想法或立项提案问「该不该做 / 今天批不批 / 用户为何不迁 / 先验什么」→ 本顾问团 |
| **`grilling`** | 早期想法极度发散时，逐题逼问出隐含设计边界与未决项 | 对已有基本轮廓的提案做四透镜压测、算清分账与给出行动级终裁 | 连给谁解决什么事都没轮廓 → 先 `grilling`；已有议题要判值不值、投哪档、先查什么 → 本顾问团 |
| **`pm-method-mom-test`** | 逐句设计不被客套话误导的访谈提纲、洗掉访谈记录里的空话（fluff） | 诊断整体风险与交易价值；发现缺真实行为证据时路由给它去采真信号 | 要写访谈提纲或洗访谈记录 → `pm-method-mom-test` |
| **`pm-method-story-mapping`** | 已拍板要做后，横向排用户旅程骨架并横切 Walking Skeleton MVP | 裁决「要不要做这一版 / 投入哪一档」与「Outcome 是否成立」 | 已过立项关、只问「首版切什么、怎么对齐全貌」→ `pm-method-story-mapping` |

## 二、跨四端接力矩阵（11 项现役常用入口 + 1 项备用池）

在终裁纪要 `[6]` 节末尾，按决策结果挑选 **1–2 条最紧迫的下一步**输出可复制口令（Claude Code / OpenCode / Antigravity CLI 用 **`/`**，Codex 用 **`$`**）：

| 评审后暴露的下一步缺口 | 目标技能实名 | 定位 | 跨端接力起手句（AGY / Claude / OpenCode 用 `/`；Codex 用 `$`） |
|---|---|---|---|
| 想法前提过散，连核心边界都没定 | `grilling` | 现役常用入口（1/11） | `/grilling` 或 `$grilling`：围绕「`<议题>`」逐题逼问未定边界，每题给出推荐项 |
| 缺真实行为证据，需设计不诱导访谈或洗访谈记录 | `pm-method-mom-test` | 现役常用入口（2/11） | `/pm-method-mom-test` 或 `$pm-method-mom-test`：围绕「`<最危险假设>`」设计不提方案的访谈提纲，只问过去真实行为与代价 |
| 需定量样本调研或排查问卷诱导题 | `pm-survey-designer` | 现役常用入口（3/11） | `/pm-survey-designer` 或 `$pm-survey-designer`：针对「`<待验证假设>`」设计精简问卷并排查诱导题，标清对应决策阈值 |
| 需四维拆解竞品找差异化切口 | `pm-competitor-deconstructor` | 现役常用入口（4/11） | `/pm-competitor-deconstructor` 或 `$pm-competitor-deconstructor`：对比 `<竞品>` 与我方方案，按策略/功能/体验/增长拆出可借鉴、不可抄与差异化切口 |
| 立项通过，要把需求排成旅程骨架并切最薄 MVP | `pm-method-story-mapping` | 现役常用入口（5/11） | `/pm-method-story-mapping` 或 `$pm-method-story-mapping`：把「`<已定方向>`」拆成 backbone 骨架并横切最小可走通 MVP，砍掉非首版范围 |
| 立项通过，要把定案写成结构化可评审 PRD | `pm-prd-writer` | 现役常用入口（6/11） | `/pm-prd-writer` 或 `$pm-prd-writer`：基于已确认的 Outcome、范围与边界整理成可评审 PRD，补齐异常态与非功能边界 |
| 多个过关需求争资源，需要 RICE/ICE/Kano 排期 | `pm-prioritization-engine` | 现役常用入口（7/11） | `/pm-prioritization-engine` 或 `$pm-prioritization-engine`：用 RICE 与 Kano 对这批过关需求排序，给出先做/后做/砍掉建议：`<清单>` |
| PRD / 原型已写完，要过产研测设运法六角评审 | `pm-review-board` | 现役常用入口（8/11） | `/pm-review-board` 或 `$pm-review-board`：从产品/研发/测试/设计/运营/法务六视角评审 `<PRD 路径或正文>`，只列真阻断、缺口和改法 |
| 需给核心 Outcome 设计埋点事件、口径与 QA 清单 | `pm-tracking-spec-writer` | 现役常用入口（9/11） | `/pm-tracking-spec-writer` 或 `$pm-tracking-spec-writer`：基于「`<期望 Outcome 与核心链路>`」输出埋点事件规范、指标口径与 QA 验收清单 |
| 需对指标下跌、漏斗或留存做数据归因 | `pm-analytics` | 现役常用入口（10/11） | `/pm-analytics` 或 `$pm-analytics`：分析 `<数据或现象>`，做漏斗与留存拆解归因并给出可执行决策建议 |
| 需对已上线版本、实验或偏差做根因复盘 | `pm-postmortem-writer` | 现役常用入口（11/11） | `/pm-postmortem-writer` 或 `$pm-postmortem-writer`：基于「`<原定 Outcome、实测数据与过程记录>`」输出复盘报告、根因与改进 owner |
| 命中**商业定价 / SaaS 财务建模 / PLG 买量 / AI 模型选型与评测**专业盲区 | `product-manager-skills` | **备用池（+1，按需启用、用完即关）** | 若用户已备有 `product-manager-skills`，提示按需临时启用聚焦该商业/财务/PLG/AI 子问题压测，用完关闭防抢触发；未备有则直白建议对接对应真实专科资料或负责人 |
