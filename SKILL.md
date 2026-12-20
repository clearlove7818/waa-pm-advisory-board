---
name: waa-pm-advisory-board
disable-model-invocation: true
description: >-
  MANUAL-ONLY. 立项前四透镜产品战略决策压测（Cagan/Torres/俞军/Perri，零角色扮演，轻量快判/完整纪要双模，默认零子代理单兵 + 授权并行盲审）。与 pm-review-board 硬切；上游同步走 UPGRADE.md。
compatibility: Static plain-text skill (zero scripts, zero external runtime deps). Native on Claude Code, Codex, OpenCode, and Antigravity CLI. Track 2A solo default (NO_SUBAGENT_USE); optional Track 2B parallel blind review.
metadata:
  version: "3.1.0"
  category: product-decision-advisory
  frameworks: "Cagan, Torres, YuJun, Perri (Build Trap)"
---

# waa-pm-advisory-board · 立项前产品战略与价值决策压测

仅响应显式手动调用（`/waa-pm-advisory-board` 或 `$waa-pm-advisory-board`），专答立项前核心抉择：今日投不投、投到 `L0–L3` 哪一档、为何优于替代方案、最大代价与翻盘条件。

**三条铁律**：① 客观机制、零角色扮演；② 先正面直答原提案、零伪造反对票、废除模糊「条件推进」；③ 同量纲分账与诚实边界（未知直标未知）。

## 一、升级路由（上游 `pm-advisory-board` 同步 · 只读硬暂停）

当用户说「上游 `pm-advisory-board` / `pm-skills` 有更新」或要求按 `UPGRADE.md` 评估演进时，立即转 [UPGRADE.md](UPGRADE.md) 按 `S0→S5` 执行（`S0–S3` 严守只读零写盘，`S3` 硬暂停待拍板）。

## 二、Step 0 冻结标靶与 Step 0.5 剥离问法选镜

- **Step 0（至多 1 轮极简追问）**：立题体检（方案偷渡 / 缺 Outcome / 承诺规模错配）→ 冻结共享事实池（`已证实事实` / `[假设]` / `决定性未知`）→ 冻结标靶三元组 **`决策对象 × 今日时点 × 目标承诺层级 L0–L3`**（`L0` 不投、`L1` 可逆取证、`L2` 有界试点、`L3` 全量投入；混层须拆靶，防将不可逆重投入伪装为 `L2`）。
- **Step 0.5（不考框架名、不因并发膨胀）**：2 行纯事实骨架 → 对照下表 **4 套透镜的核心盲区**快筛锁定 `1–4` 镜，按最高翻转风险排序并亮明选/跳理由（**未选中的透镜零需读取**）。**供需对称硬钩子**：持续上线/功能改动 + 用户沿用旧工具或指标不动 → 必联查 **Perri 与 俞军**。

| 透镜 | 核心武器（照亮什么盲区） | 路径 |
|---|---|---|
| **Cagan 风险与赋能** | 四大产品风险 + Discovery 铁三角 + 赋能 vs 功能工厂 + 现实组织适配 | [cagan](references/frameworks/cagan-risk-empowered.md) |
| **Torres 持续发现** | 期望 Outcome + OST ≥3 异质方案破单解锁定 + 5 维 RAT + 行为证据口径 | [torres](references/frameworks/torres-continuous-discovery.md) |
| **俞军 价值与交易账** | 新体验−旧体验−替换成本 + 三层同量纲分账 + 真实边界/最坏损失与最低成本首查 + 行为证据 | [yujun](references/frameworks/yujun-value-transaction.md) |
| **Perri 反功能陷阱** | 功能工厂 3 红旗 + 战略部署 4 层断链 + 产品 Kata + 供需对称双筛 | [perri](references/frameworks/perri-build-trap.md) |

## 三、统一 4 项单镜立场契约（轨道 2B 完整盲评粘贴版见 [parallel-review.md](references/parallel-review.md) §三，口径同源）

每镜基于同一事实池与标靶先在**内部推演中逐镜独立落笔** 4 项（防边评边和稀泥），再按结论先行（BLUF）模板统一输出终裁（不把冗长单镜草稿贴在终裁之前）：
1. **行动级立场**：对原提案 `L_target` 三选一（`今日可执行` / `今日不可执行（前置补齐后可重审）` / `明确否决（永久终止）`）+ 今日允许上限 `L0–L3` 与推荐动作；
2. **本透镜核心账本/诊断**：区分 `已证实事实` / `[假设]` / `未知`；
3. **翻盘条件**：遵循 [divergence-and-ruling.md](references/divergence-and-ruling.md) 状态驱动向上 `AND` / 向下两级 `OR` 门；
4. **最先核查项**：1–2 个决定性未知与 ≤7 天最低成本可观测行为核实方式，遵守 [divergence-and-ruling.md](references/divergence-and-ruling.md) 双时钟止损（短期代理封顶 `L1→L2`，严禁批 `L3`）。

## 四、执行双轨与轻重双模输出

- **轨道 2A（默认单兵，0 子代理，跨四端通用）**：仅按需读选中透镜 + [divergence-and-ruling.md](references/divergence-and-ruling.md)（按需读接力表），内部逐镜独立落笔后按模板输出，如实标明主会话推演（非独立盲评）。
- **轨道 2B（可选并行盲审）**：仅当次显式授权且宿主支持多代理时读 [parallel-review.md](references/parallel-review.md)，由其裁定并发与名额（不满足则静默回退轨道 2A）；委派协议单句外指 `waa-agent-delegation`。
- **输出分级（升级优先）**：命中任一升级条件即走**完整立项纪要**（`L3` 重押 / 存在 `实质分歧` 或 `行动共识 · 原提案分歧` / 轨道 2B 并行盲审 / 用户指定深度版）；其余 `L0–L2` 无重大分歧默认走**轻量快判（1 屏直答）**，通用裁决治理与双模板见 [divergence-and-ruling.md](references/divergence-and-ruling.md)。

## 五、生态硬切与诚实专业盲区

- **硬切边界**：本技能管立项前价值与投入层级；已有 PRD/原型六角过会交 **`pm-review-board`**，接力见 [ecosystem-routing.md](references/ecosystem-routing.md)（零强依赖）。
- **专业盲区与非背书**：不覆盖商业定价/财务、PLG、实验统计、AI 选型、法务合规与复杂 B 端销售，命中直白披露（按需提示备用池 `product-manager-skills`）；四透镜为公开方法论净室提炼，不代表原作者背书。

## 六、按需参考路由

| 用途 | 相对路径 |
|---|---|
| 四大分析透镜（按 Step 0.5 仅读选中项） | [cagan](references/frameworks/cagan-risk-empowered.md) · [torres](references/frameworks/torres-continuous-discovery.md) · [yujun](references/frameworks/yujun-value-transaction.md) · [perri](references/frameworks/perri-build-trap.md) |
| 跨镜通用翻盘门、双时钟止损、双平面四态与纯净双模板 | [references/divergence-and-ruling.md](references/divergence-and-ruling.md) |
| 轨道 2B 并行盲审、防污染与 `L3` 独立反例挑战者 | [references/parallel-review.md](references/parallel-review.md) |
| `11+1` 跨端接力与 `pm-review-board` 硬切 | [references/ecosystem-routing.md](references/ecosystem-routing.md) |
| 上游 `pm-advisory-board` 同步与框架演进 | [UPGRADE.md](UPGRADE.md) |
