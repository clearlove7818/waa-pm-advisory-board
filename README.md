# waa-pm-advisory-board (`v3.1.0`)

面向产品立项前与战略价值判断的 **手动三锁（`MANUAL-ONLY`）** 单包自足决策压测 Agent Skill。净室原创内化 **Marty Cagan、Teresa Torres、俞军、Melissa Perri（Build Trap）** 四套正交透镜——**纯静态纯文本、0 可执行脚本、零强制外部依赖**，跨 **Claude Code / OpenAI Codex / OpenCode / Antigravity CLI** 四端原生运行。

## 定位与生态硬切

- **唯一生态位**：专攻立项前战略价值与投入层级决策——正面回答今日投不投、投到 `L0–L3` 哪一档、为何优于替代方案、最大代价与翻盘条件。
- **与 `pm-review-board` 硬切**：已有 PRD/原型要做产·研·测·设·运·法六角可行性过会，交 `pm-review-board`；本技能聚焦立项前「值不值得做、赌什么、先验什么」。
- **净室与零角色扮演**：上游参考仓 `SpaceZephyr/pm-skills` 缺少独立 `LICENSE`，本仓全量净室原创；禁用名人腔，全程以客观机制、同量纲账本与证据链推演。

## 核心决策机制（`v3.1.0`）

1. **Step 0 标靶三元组与 Step 0.5 剥离问法选镜**：开评前先做立题体检、冻结共享事实池与 **`决策对象 × 今日时点 × 目标承诺层级 L0–L3`**（含混层拆靶防伪 `L2`）；再剥离表层问法按最高翻转风险锁定 `1–4` 套透镜，**未选中透镜零需读取**。命中「持续上线/功能改动 + 用户沿用旧工具或指标不动」，必触发 **Perri × 俞军供需对称硬钩子**。
2. **四大净室透镜（纯粹领域内功，零跨镜耦合）**：
   - **Cagan 风险与赋能**：四大产品风险映射 `L0–L3` 上限 + Discovery 铁三角 + 赋能 vs 功能工厂 + 现实组织适配；
   - **Torres 持续发现**：期望 Outcome + OST 强制 ≥3 竞选方案破单解锁定 + 5 维 RAT + 可观测行为证据口径；
   - **俞军用户价值与交易账**：回归 `用户价值 = 新体验 − 旧体验 − 替换成本`，严守时间/资金/非量化三层同量纲分账、有限场景精确边界与最低成本核查、行为证据分离；
   - **Perri 反功能陷阱与战略**：功能工厂 3 红旗 + 战略部署 4 层断链 + 产品 Kata + 供需对称双筛。
3. **跨镜统一治理与纯净轻重双模**：跨镜通用的**状态驱动翻盘门**与**双时钟止损（短期代理封顶 `L1→L2` 禁批 `L3`）**统一收归 `references/divergence-and-ruling.md` 唯一真源，双模模板零内部路径泄露、结论先行（BLUF）。命中任一升级条件即走**完整立项纪要**（`L3` 重押、存在分歧、轨道 2B 并行盲审或指定深度版，原生支持混层拆靶）；其余 `L0–L2` 无重大分歧默认走**轻量快判（1 屏控密直答）**。顶部先正面直答原提案、双平面四态分类、**零伪造反对票、废除模糊「条件推进」**。
4. **执行双轨与防交叉污染**：**默认轨道 2A（0 子代理）跨四端独立成立**；仅当次显式授权且宿主支持时启**轨道 2B（并行盲审）**，委派协议单句外指 `waa-agent-delegation`，内置防污染隔离与 `L3` 独立反例挑战者。

## 仓库结构（纯静态纯文本，0 可执行脚本）

```text
waa-pm-advisory-board/
├── SKILL.md                               # 手动三锁总控：升级路由、Step 0/0.5、4 项契约与双轨路由
├── README.md                              # 定位、核心机制、目录结构、四端安装与调用示例
├── LICENSE                                # MIT 许可
├── THIRD_PARTY_NOTICES.md                 # 净室声明、上游无独立 LICENSE 事实与非背书边界
├── UPGRADE.md                             # 上游同步与框架演进协议（S0→S5 只读硬暂停）
├── UPSTREAM-BASELINE.md                   # 本地雷达索引、远端基线、重看表与滚动简账
├── agents/
│   └── openai.yaml                        # Codex 显式手动锁（allow_implicit_invocation: false）
└── references/
    ├── frameworks/
    │   ├── cagan-risk-empowered.md        # 透镜 A：四大产品风险 + Discovery 铁三角 + 赋能团队诊断
    │   ├── torres-continuous-discovery.md # 透镜 B：期望 Outcome + OST ≥3 方案 + 5 维 RAT + 行为证据
    │   ├── yujun-value-transaction.md     # 透镜 C：用户价值公式 + 三层同量纲分账 + 边界与首查纪律
    │   └── perri-build-trap.md            # 透镜 D：功能工厂红旗 + 战略 4 层断链 + 产品 Kata
    ├── divergence-and-ruling.md           # 跨镜翻盘门 + 双时钟止损 + 双平面四态 + 纯净轻重双模模板
    ├── parallel-review.md                 # 轨道 2B 授权并行盲审、防交叉污染与 L3 独立反例挑战者
    └── ecosystem-routing.md               # 11 项现役常用入口 + 1 项备用池接力与 pm-review-board 硬切
```

## 四端独立安装与手动调用

### 安装方式
- **标准目录安装（四端通用）**：将 `waa-pm-advisory-board/` 复制到对应客户端 skills 目录即可独立运行：
  - **Claude Code**：`~/.claude/skills/waa-pm-advisory-board`（或项目级 `.claude/skills/`）
  - **OpenAI Codex**：`~/.codex/skills/waa-pm-advisory-board`（或项目级 `.agents/skills/`）
  - **OpenCode**：`~/.config/opencode/skills/waa-pm-advisory-board`（或项目级 `.opencode/skills/`）
  - **Antigravity CLI**：`~/.gemini/config/skills/waa-pm-advisory-board`（或技能挂载目录）
- **CC-Switch 集中同步**：添加仓库 `clearlove7818/waa-pm-advisory-board` 并同步至目标客户端；建议不勾选原版 `pm-advisory-board` 防触发冲突。

### 手动调用前缀与示例
本技能启用手动三锁（`disable-model-invocation: true` + `agents/openai.yaml` + `MANUAL-ONLY.`），显式调用才会加载：
- **Claude Code / OpenCode / Antigravity CLI**：`/waa-pm-advisory-board <业务问题或指令>`
- **OpenAI Codex**：`$waa-pm-advisory-board <业务问题或指令>`

典型示例：
- **轻量快判（轨道 2A）**：`/waa-pm-advisory-board 今天该不该批 5 万元试点，把中小商户报表从 Excel 改成自动生成？目前只有 6 句口头好评，无迁移记录`
- **供需对称双筛**：`/waa-pm-advisory-board 团队过去两季发了十几个新功能，但老客户依然用旧表格，下月还要不要继续加功能？`
- **深度并行盲审（授权轨道 2B）**：`/waa-pm-advisory-board 授权并行盲审，完整评估下季度是否全量重构计费引擎（L3）`
- **一句话上游同步（只读评估）**：`/waa-pm-advisory-board 上游 pm-advisory-board 有更新，按 UPGRADE.md 只读评估适配方案`

## 零强制外部依赖声明

- **无需 `waa-agent-delegation`**：未装委派协议或宿主不支持并行时，自动走轨道 2A（单兵推演）完整终裁，并如实标注非独立盲评。
- **无需下游 `pm-*` / `grilling` / `product-manager-skills`**：`11+1` 生态接力仅为可选下一步指引；未装下游或命中定价/财务/PLG/AI 选型/法务盲区时，照常独立终裁并诚实披露边界。

## 许可与声明

本仓原创内容采用 [MIT License](LICENSE)；净室声明、上游无独立 `LICENSE` 事实与四位作者非背书边界见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
