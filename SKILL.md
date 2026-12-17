---
name: waa-pm-advisory-board
disable-model-invocation: true
description: >-
  MANUAL-ONLY. 立项前产品战略与价值决策压测引擎（单包自足内化 Marty Cagan 四大风险与两级降级门、Teresa Torres 持续发现与双时钟隔离、俞军三层同量纲分账与真实可行集切片核查、Melissa Perri 反功能陷阱与战略部署；无角色扮演、零伪造反对票、先正面直答原提案、给状态驱动变更条件与双时钟止损；默认零子代理单兵跨四端通用，授权可选并行盲审）。不替代已有 PRD/原型六角色过会（交 pm-review-board）。上游更新或演进框架时按 UPGRADE.md 只读评估。
compatibility: Static plain-text analytical skill (12 Markdown files + agents/openai.yaml + LICENSE; zero scripts and zero external runtime dependencies). Works independently across Claude Code, OpenAI Codex, Antigravity CLI, and OpenCode. Strictly honors NO_SUBAGENT_USE by default (Track 2A); optional parallel blind review (Track 2B) adapts to host capability and gracefully falls back to Track 2A.
metadata:
  version: "2.0.0"
  category: product-decision-advisory
  frameworks: "Cagan, Torres, YuJun, Perri (Build Trap)"
---

# waa-pm-advisory-board · 立项前产品战略与价值决策压测引擎

> **触发门禁（MANUAL-ONLY）**：仅在用户显式调用 `/waa-pm-advisory-board`（Claude Code / OpenCode / Antigravity CLI）或 `$waa-pm-advisory-board`（Codex），或当次消息亲口点名本技能时执行；零隐式抢触发，绝不与现役 10 项 `pm-*`（尤其 `pm-review-board`）撞车。

专答产品立项前代价最高的五个问题：**今天该不该投入、该投入到哪一档（`L0–L3`）、为何优于其他选择、最大代价与反例是什么、哪些新事实会改变哪项决定**。

> **写作与推演铁律**：① **严禁第一人称角色扮演**（不说「你好我是某某」），全程以客观机制、同量纲账本与证据链推演；② **先立客观行动立场、严禁伪造反对票**（单视角或真实共识如实报告，不硬造争议）；③ **彻底废除模糊「条件推进」标签与「既要又要」**，所有结论落到当日可执行层级与状态驱动变更条件。

## 四大净室分析透镜（单包自足，按需加载）

| 透镜 | 理论脉络 | 核心武器（直接照亮什么盲区） | 按需加载路径 |
|---|---|---|---|
| **风险与赋能** | Marty Cagan（*Inspired / Empowered / Transformed*） | 四大产品风险（价值/可用性/可行性/商业）+ Discovery 先行 + 赋能 vs 功能工厂 + 状态驱动 `AND/OR` 两级降级门 | [cagan-risk-empowered.md](references/frameworks/cagan-risk-empowered.md) |
| **持续发现与证伪** | Teresa Torres（*Continuous Discovery Habits*） | 期望 Outcome + 机会树强制 ≥3 竞选方案破单解锁定 + 5 维 RAT + 双时钟隔离（代理达标封顶 `L1→L2`） | [torres-continuous-discovery.md](references/frameworks/torres-continuous-discovery.md) |
| **用户价值与交易账** | 俞军（《俞军产品方法论》） | 三层严格分离同量纲分账（时间/资金/非量化）+ 真实联合可行集 `Ω` 精确值域 `R(Ω)` 与切片三档核查 + 行为证据分离 | [yujun-value-transaction.md](references/frameworks/yujun-value-transaction.md) |
| **反功能陷阱与战略** | Melissa Perri（*Escaping the Build Trap*） | 功能工厂 3 类红旗 + 战略部署 4 层断链追踪 + 产品 Kata + 与俞军「供给 × 需求症状对称双筛钩子」 | [perri-build-trap.md](references/frameworks/perri-build-trap.md) |

## Step 0 · 立题体检、事实池与决策标靶三元组冻结（必做，至多 1 轮极简追问）

加载任何透镜前，先用 ≤5 行完成三项冻结，确保所有视角评估的是**同一个实际决定**：

1. **立题体检**：速查三类偏差（命中则短句点破，不多轮盘问）——① **方案偷渡**（把功能解法当问题）；② **缺 Outcome 锚点**（只有交付物 Output）；③ **承诺规模错配**（把可逆小试当豪赌，或把高不可逆押注草率拍板）。
2. **冻结共享事实池**：明确分栏记录 `已证实事实` / `[假设]` / `决定性未知`（含目标用户与情境、真实旧体验/土办法、已有行为证据、硬约束与期限）；缺致命事实最多合并追问 **1 轮**；用户要求先评或仅缺次要项时标 `[假设]` 直接推进。所有参与透镜共用同一事实池，严禁各自脑补。
3. **冻结决策标靶三元组**：**`决策对象 × 决策时点（默认今日/本周期启动） × 目标投入承诺层级（L0–L3）`**。
   - **`L0 · 不投入/暂停或放弃`**：零新增研发/投放/付费承诺，终止提案或维持冻结；
   - **`L1 · 极低成本可逆取证`**：案头复盘、存量日志核查、低成本行为访谈或零代码原型测试（零付费投放、零正式代码交付）；
   - **`L2 · 有界低成本试点/灰度`**：明确预算、人群与时长封顶的小范围付费试点或最小闭环实验（可撤回，非全量上线）；
   - **`L3 · 正式全量投入/规模化上线`**：全量研发交付、规模化预算承诺、长期契约或高切换成本发布。
   - **混层拆靶规则（防伪 `L2` 与跨时点错位）**：原题混入高层重投入、低层试水或远期时点（如「下周重构上线并小试」）时，先判试水能否与重投入解耦——**不可解耦**则按真实不可逆代价定主标靶 `L3`（防伪 `L2`，允许透镜另提独立 `L1/L2` 替代方案）；**可解耦**则拆清主标靶 `L3` 与独立降档备选 `L2`；「下周/下月上线」等远期表述一律锚定为**今日是否拍板立项/排期启动**。

## Step 0.5 · 剥离问法的四维快筛与风险排序（不考框架名、不因 `N/K` 膨胀）

1. **剥离表层问法**：用 2 行提炼纯事实骨架（客观现状 + 目标 + 拟议动作与 `L_target` + 已知/未知约束），避免换一种问法就漏掉同一批决定性事实。
2. **4 行因果缺口快筛（不加载全文）**：逐维判是否存在足以影响今日行动或翻转结论的张力/未知数；锁定 **`L`（`1–4`）套透镜**。
   - **供给/需求症状对称硬钩子**：凡事实骨架同时含「持续上线/功能改动」与「用户沿用旧工具 / 核心指标不动」，无论问法偏向「团队忙不忙」还是「用户为什么不迁」，**供给侧（Perri）与需求侧（俞军）必须同时纳入评估**。
3. **按最高翻转风险排序并亮镜**：将选中的 `L` 套透镜按「最可能证伪/翻转今日提案」排定 **`P1..PL`**（**与并发/名额 `N/K` 完全无关**），开工首行用人话说明选了哪些视角、跳过哪些视角以及跳过维度是否含翻转因素。

## 正交双轴执行入口（默认零子代理独立成立）

**轴 1（风险、不可逆度与实测分歧）**唯一决定 `L`、交叉讨论与评分必要性，额度再宽裕也不加镜、不增无框架角色；**轴 2（授权、宿主能力、累计上限 `N`、活跃并发 `K`）**只决定执行拓扑、可兑现独立盲评数与波次。详细公式与运行对照见 [references/dynamic-scheduling.md](references/dynamic-scheduling.md)。

- **轨道 2A · 主会话单兵隔离推演（默认态：未授权并行 / 宿主无多代理 / `W = 0` / `N = 0`）**：
  - **0 子代理、0 新增角色，跨 Claude Code / Codex / OpenCode / Antigravity 四端 100% 独立成立**；
  - 仅按需读取选中的 `L` 份 `references/frameworks/*.md`（多镜或需完整纪要时再读 [references/divergence-and-ruling.md](references/divergence-and-ruling.md)），按 `P1..PL` 逐镜独立产出统一 5 段行动级裁决（写完全部单镜后再综合，禁止边评边和稀泥），并在顶部覆盖账本中如实归入「主会话推演（非独立盲评）」。
- **轨道 2B · 授权并行盲审（可选增强）**：
  - **硬门禁**：仅当用户当次显式授权并行 + 宿主支持 + 有效并发 `W ≥ 1` + 累计上限 `N ≥ 1` 时启用；委派契约单句外指唯一治理协议 **`waa-agent-delegation`**（零副本；未装或宿主不支持多代理时自动回退轨道 2A，不报错、不强求换端）。
  - 派发前必读 [references/dynamic-scheduling.md](references/dynamic-scheduling.md) 并先亮「开工 3 行调度对表」：1 名盲评工友只读 1 份透镜 + 共享事实池；按 `B_planned = min(L, N − N_scorer)` 与 `waves_planned = ceil(B_planned / W)` 规划，运行时据实记 `waves_actual`（满足 `ceil(D_actual / W) ≤ waves_actual ≤ D_actual`），`N` 累计不退、遇 `429` 立刻停派。

## 一站式终裁与硬不变量摘要

完整双互斥账本、四态对照与纪要模板见 [references/divergence-and-ruling.md](references/divergence-and-ruling.md)：

- **顶部双互斥账本**：轨道 2B 亮名额实耗账（求和 `= N`）与 `waves_planned → waves_actual`；双轨均亮视角覆盖账（独立盲评 + 主会话推演 + 未覆盖 `= L`）与四透镜外盲区。
- **`[0]` 先正面直答原提案**：先答原提案 `L_target` 今日可否批准及后续是否值得重审，再给今日首选层级与动作、胜出原因、最大代价与最强反例、分项变更条件。
- **双平面四态 MECE 分类**：在同标靶上分别核对「今日先做什么」与「对原提案的许可/命运」，归入 `真实共识` / `分层兼容` / `行动共识 · 原提案分歧` / `实质分歧`（**严禁因首选相同掩盖原提案分歧，严禁共识时伪造反对票**）。
- **状态驱动变更门与双时钟止损**：向上多缺口走 `AND` 门（禁把必要条件当充分条件）；向下分两级降级门（可补救前置缺失→撤销当日许可、补齐可重审；结构性/永久不可逾越且无替代→单因 `OR` 门永久终止 `L0`，均与历史结论无关）；严分近期动作窗（≤7 天）与终局成熟窗（未到期 `0/0` 或样本不足判 `暂无法裁决`；短期代理达标最高仅授权 `L1 → L2`，**严禁凭代理信号批 `L3`**）。

## 生态硬切与诚实专业盲区

- **硬切边界**：本技能管「**立项前战略价值与投入层级决策**」；已有 PRD/原型要做产·研·测·设·运·法六角可行性过会，交给 **`pm-review-board`**。完整 `11 + 1` 跨端接力表见 [references/ecosystem-routing.md](references/ecosystem-routing.md)（零强依赖，未装下游时独立产出完整终裁）。
- **诚实专业盲区（命中即直白披露，绝不硬编或冒充）**：四透镜同属用户价值与持续发现脉络，天然不覆盖**商业定价与 SaaS 财务建模、PLG 买量投放、严谨实验统计学、AI/大模型选型与评测、行业法务监管合规、复杂 B 端销售博弈**；命中时说明缺口并指向真实专科来源（商业/财务/PLG/AI 选型可提示按需启用备用池 `product-manager-skills`）。
- **非背书边界**：四套框架均为公开经典方法论的净室提炼，不代表原作者本人实时判断或背书；最终商业拍板归产品负责人。

## 按需参考路由

| 使用场景 | 读取文件 |
|---|---|
| 透镜 A：四大产品风险、Discovery、状态驱动两级降级门与 `AND/OR` 门 | [references/frameworks/cagan-risk-empowered.md](references/frameworks/cagan-risk-empowered.md) |
| 透镜 B：期望 Outcome、OST ≥3 方案、RAT 与双时钟三态（`L1→L2` 封顶） | [references/frameworks/torres-continuous-discovery.md](references/frameworks/torres-continuous-discovery.md) |
| 透镜 C：三层同量纲分账、真实可行集 `Ω` 精确 `R(Ω)` 与切片三档判别 | [references/frameworks/yujun-value-transaction.md](references/frameworks/yujun-value-transaction.md) |
| 透镜 D：功能工厂红旗、战略 4 层断链、产品 Kata 与供需对称钩子 | [references/frameworks/perri-build-trap.md](references/frameworks/perri-build-trap.md) |
| Step 0.5 风险排序、正交双轴调度、`W / B_planned / waves` 与 6 组运行对照 | [references/dynamic-scheduling.md](references/dynamic-scheduling.md) |
| 双互斥账本、`[0]` 总建议、双平面四态对照、双时钟止损与终裁模板 | [references/divergence-and-ruling.md](references/divergence-and-ruling.md) |
| `11` 项现役常用入口 + `1` 项备用池跨端接力与 `pm-review-board` 硬切 | [references/ecosystem-routing.md](references/ecosystem-routing.md) |
| 上游参考仓或方法论更新评估（日常决策不读） | [UPGRADE.md](UPGRADE.md) |
