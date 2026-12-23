---
name: waa-pm-advisory-board
disable-model-invocation: true
description: >-
  MANUAL-ONLY. 立项前与阶段门四透镜产品战略决策压测（Cagan/Torres/俞军/Perri，初次立项与携证过门双入口，轻重双模，默认零子代理单兵 + 授权多子代理隔离盲审）。与 pm-review-board 硬切；上游同步走 UPGRADE.md。
compatibility: Static plain-text skill (zero scripts, zero external runtime deps). Native on Claude Code, Codex, OpenCode, and Antigravity CLI. Track 2A solo default (NO_SUBAGENT_USE); optional Track 2B isolated multi-subagent blind review.
metadata:
  version: "3.2.0"
  category: product-decision-advisory
  frameworks: "Cagan, Torres, YuJun, Perri (Build Trap)"
---

# waa-pm-advisory-board · 立项前与阶段门产品战略决策压测

仅响应当前轮次显式手动触发（`/waa-pm-advisory-board`、`$waa-pm-advisory-board` 或直接点名本技能），专答立项前与阶段门核心抉择：今日投不投、投到 `L0–L3` 哪一档、为何优于替代方案、最大代价与翻盘条件。

**三条核心准则**：① 以客观因果机制直击问题，直写事实与推导；② 结论先行直答原提案三选一与今日层级，如实呈现真实共识或分歧；③ 坚持同量纲分账与诚实边界，缺证直标「未知」。

## 一、升级路由（上游 `pm-advisory-board` 同步 · 只读硬暂停）

当用户说「上游 `pm-advisory-board` / `pm-skills` 有更新」或要求按 `UPGRADE.md` 评估演进时，立即转 [UPGRADE.md](UPGRADE.md) 按 `S0→S5` 执行（`S0–S3` 严守只读不写盘，`S3` 硬暂停待拍板）。

## 二、Step 0 双入口取证立靶与 Step 0.5 剥离问法选镜

- **仓内只读取证前置**：处于项目工作区或议题引用本地文档/数据/代码时，先做有界只读取证，把可核验项固化为 `已证实事实（附文件出处）`；随后仅对决定性缺失事实至多追问 1 轮，非阻塞缺口显式标 `[假设]` 直接推进。
- **双入口分流**：① **初次立项压测**——做立题体检（方案偷渡 / 缺 Outcome / 承诺规模错配）并冻结共享事实池与标靶三元组；② **携证过门重审（Gate Check）**——用户携带 `L1/L2` 实测数据或前次 `.md` 决策快照过门时，跳过已定背景重复追问，先核验样本与成熟窗，直接代入翻盘门与四态双时钟矩阵裁定 `晋级 L1→L2 / L2→L3`、`样本未熟续观` 或 `触发止损回 L0`。
- **标靶三元组与混层拆靶判据**：冻结 **`决策对象 × 今日时点（远期计划锚回今日前置决策）× 目标承诺层级 L0–L3`**（`L0` 不投、`L1` ≤7 天极低成本可逆取证、`L2` 预算/人群/时长有界可逆试点、`L3` 全量或不可逆重投入）。区分物理/商业上可独立解耦的低层止血或探索项（标为 `可独立剥离子标`，原打包案判 `L0` 时不株连子标）与不可解耦的绑定方案（按最高不可逆层级统一裁决）。
- **Step 0.5 剥离问法选镜**：先抽 2 行纯事实骨架，对照下表 4 透镜核心盲区快筛锁定 `1–4` 镜，按最高翻转风险排序并亮明选/跳理由（**未选中透镜不读**）。**供需对称硬钩子**：持续上线/功能改动 + 用户沿用旧工具或指标不动 → 必联查 **Perri 与 俞军**。

| 透镜 | 核心武器（照亮什么盲区） | 路径 |
|---|---|---|
| **Cagan 风险与赋能** | 四大产品风险 + Discovery 铁三角 + 赋能 vs 功能工厂 + 现实组织适配 | [cagan](references/frameworks/cagan-risk-empowered.md) |
| **Torres 持续发现** | 期望 Outcome + 机会树 OST ≥3 异质方案破单解锁定 + 5 维最危险假设 RAT + 行为证据口径 | [torres](references/frameworks/torres-continuous-discovery.md) |
| **俞军 价值与交易账** | 新体验−旧体验−替换成本 + 三层同量纲分账 + 真实边界/最坏损失与最低成本首查 + 行为证据 | [yujun](references/frameworks/yujun-value-transaction.md) |
| **Perri 反功能陷阱** | 功能工厂 3 红旗 + 战略部署 4 层断链 + 产品 Kata + 供需对称双筛 | [perri](references/frameworks/perri-build-trap.md) |

## 三、统一 4 项单镜立场契约（轨道 2B 完整盲评粘贴版见 [parallel-review.md](references/parallel-review.md) §三，口径同源）

每镜基于同一事实池与标靶先在内部逐镜独立落笔 4 项，再按结论先行模板输出终裁：
1. **行动级立场**：对原提案三选一（`今日可执行` / `今日不可执行（前置补齐后可重审）` / `明确否决（永久终止）`）+ 今日允许上限 `L0–L3` 与推荐动作（有可独立剥离子标时分别直答原案与子标）；
2. **本透镜核心账本/诊断**：区分 `已证实事实` / `[假设]` / `未知`（缺行为证据时迁移意愿恒标 `未知`）；
3. **翻盘条件**：遵循 [divergence-and-ruling.md](references/divergence-and-ruling.md) 状态驱动向上 `AND` 门与向下两级 `OR` 门；
4. **最先核查项**：1–2 个决定性未知、≤7 天 `L1` 行为核实及四态双时钟阈值；**豁免规则**：触发二级永久否决（`L0`）时直写「已触发永久否决叫停无效核查，免设 `L1` 实验与双时钟阈值」；携证过门命中态 4 解锁 `L3` 时免设新 `L1` 实验，改填上线后退场监控线与回滚阈值。

## 四、执行双轨与轻重双模输出

- **轨道 2A（默认单兵，0 子代理，跨四端通用）**：仅读选中透镜与 [divergence-and-ruling.md](references/divergence-and-ruling.md)（按需读接力表）；模式二综合 `[0]` 前先在内部逐镜锁定独立底牌与最强反例，报告显式披露 `主会话单兵推演（非独立盲评）`，涉及 `L3` 重押时附 1 句提示可授权开启多子代理隔离盲审。
- **轨道 2B（授权多子代理隔离盲审）**：仅当次显式授权且宿主具备子代理能力时读 [parallel-review.md](references/parallel-review.md)，经已安装的 `waa-agent-delegation` 委派；当 `waa-agent-delegation` 未装、宿主不支持子代理、`K = 1` 且无法让渡主控槽位或遇 `429` 限流时，未覆盖透镜自动回退轨道 2A 单兵补齐并如实披露来源。
- **轻重双模与可选快照**：命中 `L3` 重押 / 携证过门晋级 `L3` / `实质分歧` / `行动共识 · 原提案分歧` / 轨道 2B / 用户指定深度版即走**模式二（完整立项纪要）**，其余走**模式一（轻量快判）**，模板见 [divergence-and-ruling.md](references/divergence-and-ruling.md)。默认仅对话输出（零写盘），**仅当用户显式指定文件路径时**写入 `.md` 决策快照供后续过门重审。

## 五、生态硬切与诚实专业盲区（SSOT）

- **硬切边界**：本技能管立项前与阶段门价值及投入层级裁决；已有 PRD/原型六角过会交 **`pm-review-board`**，接力见 [ecosystem-routing.md](references/ecosystem-routing.md)（独立运行，零强依赖）。
- **专业盲区与非背书**：① 商业定价与 SaaS 财务建模、产品驱动增长（PLG）、A/B 实验统计功效、大模型评测选型（命中直白披露，备有 `product-manager-skills` 时提示按需临时启用）；② 法务合规审查与复杂 B 端大客户销售博弈（命中直白披露并建议对接法务或销售负责人）。四透镜为公开方法论净室提炼，不代表原作者背书。

## 六、按需参考路由

| 用途 | 相对路径 |
|---|---|
| 四大分析透镜（按 Step 0.5 仅读选中项） | [cagan](references/frameworks/cagan-risk-empowered.md) · [torres](references/frameworks/torres-continuous-discovery.md) · [yujun](references/frameworks/yujun-value-transaction.md) · [perri](references/frameworks/perri-build-trap.md) |
| 跨镜翻盘门、四态双时钟、双平面与纯净双模板 | [references/divergence-and-ruling.md](references/divergence-and-ruling.md) |
| 轨道 2B 隔离多子代理盲审、回退与 `L3` 独立反例 | [references/parallel-review.md](references/parallel-review.md) |
| `11+1` 跨端接力与 `pm-review-board` 硬切 | [references/ecosystem-routing.md](references/ecosystem-routing.md) |
| 上游 `pm-advisory-board` 同步与框架演进 | [UPGRADE.md](UPGRADE.md) |
