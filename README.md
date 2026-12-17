# waa-pm-advisory-board (`v2.0.0`)

面向产品立项前与战略价值判断的 **手动三锁（`MANUAL-ONLY`）** 单包自足决策压测 Agent Skill。净室原创内化 **Marty Cagan、Teresa Torres、俞军、Melissa Perri（Build Trap）** 四套正交决策透镜，由 **14 份静态纯文本文件（12 份 Markdown + `agents/openai.yaml` + `LICENSE`，0 可执行脚本）** 组成，零强制外部依赖，跨 **Claude Code / OpenAI Codex / OpenCode / Antigravity CLI** 四端开箱即用。

## 定位与生态硬切

- **唯一生态位**：专攻「**立项前战略价值与投入层级决策**」——正面回答「今天该不该投入、投到哪一档（`L0–L3`）、为何优于替代选择、最大代价与反例是什么、哪些新事实会改变哪项决定」。
- **与 `pm-review-board` 硬切**：已有 PRD/原型要做产·研·测·设·运·法六角完备性与可行性过会，交给 `pm-review-board`；本技能聚焦立项前「值不值得做、赌什么、先验什么」。
- **净室与零角色扮演**：鉴于上游架构灵感参考仓 `SpaceZephyr/pm-skills` 缺少独立 `LICENSE` 文件，本仓正文全部净室原创；严禁第一人称名人腔角色扮演，全程以客观机制、同量纲账本与证据链推演。

## 核心决策机制（`v2.0.0`）

1. **Step 0 标靶三元组冻结与混层拆靶**：开评前先做立题体检（方案偷渡 / 缺 Outcome / 承诺规模错配），冻结共享事实池与 **`决策对象 × 决策时点（默认今日） × 投入承诺层级（L0–L3）`**；自动拆解混层提问（防把依赖不可逆重构的试水伪装成 `L2`），彻底废除模糊「条件推进」标签。
2. **Step 0.5 剥离问法双筛与风险排序**：剥离表层问法提炼 2 行纯事实骨架，做 4 维因果快筛并按「最高翻转风险」排序锁定 `L`（`1–4`）套透镜；命中「持续上线/功能改动 + 用户沿用旧工具或指标不动」时，强制触发 **Perri（供给侧）× 俞军（需求侧）症状对称双筛**。
3. **四大净室透镜硬机制**：
   - **Cagan 风险与赋能**：四大产品风险映射 `L0–L3` 上限 + **状态驱动、路径无关两级降级门**（可补救前置缺失→撤销当日许可、补齐可重审；结构性/永久不可逾越且无替代→单因 `OR` 门永久终止 `L0`）+ 多缺失前置向上 `AND` 门；
   - **Torres 持续发现**：期望 Outcome + OST 强制 ≥3 竞选方案破单解锁定 + 5 维 RAT + **双时钟分离**（近期动作窗 vs 终局成熟窗三态，覆盖 `0/0` 与不足样本；短期代理信号达标封顶授权 `L1 → L2`，严禁批 `L3`）；
   - **俞军用户价值与交易账**：**三层严格分离**（时间/资金/非量化同量纲分账；无行为证据时迁移意愿恒标 `未知`，清除无依据高频分界与心理臆测；敏感性边界对照）+ **同一份真实联合可行集 `Ω` 同时给出精确值域 `R(Ω)` 与最坏损失（有限业务组合逐组枚举，严禁套用无下限区间）及 `Ω` 切片唯一裁决三档核查与串行残余重算**；
   - **Perri 反功能陷阱与战略**：功能工厂 3 类红旗 + 战略部署 4 层断链 + 产品 Kata + 供需对称双筛钩子。
4. **正交双轴调度与双互斥账本**：轴 1（风险与分歧）定深度，与并发/名额无关，绝不凑空壳角色；轴 2 定执行拓扑。**默认轨道 2A（0 子代理）跨四端 100% 独立成立**；仅当次显式授权且宿主支持时启轨道 2B（委派协议单句外指 `waa-agent-delegation`），严格分账 `N` 实耗、视角覆盖与 `waves_planned → waves_actual`。
5. **一站式 `[0]` 今日总建议与双平面四态裁决**：顶部先正面直答原提案 `L_target`，按「今日首选动作 × 原提案许可与命运」双平面严格归入 `真实共识` / `分层兼容` / `行动共识 · 原提案分歧` / `实质分歧`——**严禁伪造反对票，亦严禁因首选相同掩盖原提案分歧**。

## 仓库精确清单（14 份静态纯文本文件，0 可执行脚本）

12 份 Markdown 文档（`.md`）+ 1 份手动调用配置（`agents/openai.yaml`）+ 1 份许可文件（`LICENSE`），共 **14 份静态纯文本文件，0 份可执行脚本、0 个文件含执行权限**：

```text
waa-pm-advisory-board/
├── SKILL.md                               # [MD 01] 手动三锁总控：Step 0/0.5、正交双轴、硬不变量与按需路由
├── README.md                              # [MD 02] 定位、核心决策机制、14 文件清单与四端独立用法
├── LICENSE                                # [TXT 01] MIT 许可（静态纯文本，非 .md）
├── THIRD_PARTY_NOTICES.md                 # [MD 03] 净室编写声明、上游无独立 LICENSE 事实与作者非背书边界
├── UPGRADE.md                             # [MD 04] 上游与框架演进协议（S0→S5 只读评估）
├── UPSTREAM-BASELINE.md                   # [MD 05] 上游参考基线、框架快照、已否决重看表与架构暗礁
├── agents/
│   └── openai.yaml                        # [YAML 01] Codex 显式手动锁（allow_implicit_invocation: false，非 .md）
└── references/
    ├── frameworks/
    │   ├── cagan-risk-empowered.md        # [MD 06] 透镜 A：四大风险 + 状态驱动 AND/OR 两级降级门
    │   ├── torres-continuous-discovery.md # [MD 07] 透镜 B：OST ≥3 方案 + RAT + 双时钟三态（代理封顶 L1→L2）
    │   ├── yujun-value-transaction.md     # [MD 08] 透镜 C：三层同量纲分账 + 真实可行集 Ω 精确 R(Ω) 与切片三档核查
    │   └── perri-build-trap.md            # [MD 09] 透镜 D：功能工厂 3 红旗 + 战略 4 层 + 供需对称双筛钩子
    ├── dynamic-scheduling.md              # [MD 10] Step 0.5 风险排序 + 正交双轴 + B_planned / waves 与 6 组运行对照
    ├── divergence-and-ruling.md           # [MD 11] 双互斥账本 + [0] 总建议 + 双平面四态 + 双时钟止损与终裁模板
    └── ecosystem-routing.md               # [MD 12] 11 项现役常用入口 + 1 项备用池跨端接力与 pm-review-board 硬切
```

## 四端独立安装与手动调用

本技能遵循标准 Agent Skills 目录格式，零脚本、零外部运行时。

### 安装方式

- **标准目录安装（四端通用）**：将整个 `waa-pm-advisory-board/` 目录复制到对应客户端的 skills 目录即可独立运行：
  - **Claude Code**：`~/.claude/skills/waa-pm-advisory-board`（或项目级 `.claude/skills/`）
  - **OpenAI Codex**：`~/.codex/skills/waa-pm-advisory-board`（或项目级 `.agents/skills/`）
  - **OpenCode**：`~/.config/opencode/skills/waa-pm-advisory-board`（或项目级 `.opencode/skills/`）
  - **Antigravity CLI**：`~/.gemini/config/skills/waa-pm-advisory-board`（或技能挂载配置目录）
- **CC-Switch 集中同步**：添加仓库 `clearlove7818/waa-pm-advisory-board` 并勾选同步至目标客户端；建议不勾选原版 `pm-advisory-board`，防触发冲突。

### 手动调用前缀与示例

本技能启用手动三锁（`disable-model-invocation: true` + `agents/openai.yaml` + `MANUAL-ONLY.`），不显式调用不会自动加载：

- **Claude Code / OpenCode / Antigravity CLI**：`/waa-pm-advisory-board <业务问题或立项提案>`
- **OpenAI Codex**：`$waa-pm-advisory-board <业务问题或立项提案>`

典型用法：

- **立项压测（默认轨道 2A，零子代理）**：`/waa-pm-advisory-board 今天该不该批 5 万元封顶试点，把中小商户报表从 Excel 手工导出改成自动生成？目前只收到 6 句口头好评，尚无真实迁移记录`
- **供需症状双筛**：`/waa-pm-advisory-board 团队过去两个季度发了十几个新功能，但老客户依然在用旧表格，下月还要不要继续加功能？`
- **授权并行盲审（仅在支持多代理宿主、当次显式授权时启用轨道 2B）**：`/waa-pm-advisory-board 授权并行盲审（累计上限 N=5，并发上限 K=3），评估下季度是否全量重构计费引擎（L3）`

## 无强制外部依赖声明

- **无需 `waa-agent-delegation` 即可完整运行**：未安装委派协议或宿主不支持并行子代理时，自动走**轨道 2A（主会话单兵隔离推演）**完整产出终裁，并如实标注无跨上下文独立盲评隔离。
- **无需下游 `pm-*` / `grilling` / `product-manager-skills` 即可完整运行**：结论末尾的 `11 + 1` 生态接力区仅为可选下一步指引；未安装下游技能或命中定价/财务/PLG/AI 选型/合规盲区时，本技能照常独立给出完整终裁与诚实盲区边界。

## 许可与声明

本仓原创内容采用 [MIT License](LICENSE)；净室声明、上游架构灵感致谢（含上游无独立 `LICENSE` 事实）及四位方法论作者非背书边界见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
