# waa-pm-advisory-board
<!-- doc-vibe-map
角色与主权：树干；本文唯一维护全局基线与当前状态、立项前与阶段门决策压测边界、四透镜协同机制、目录结构与四端安装调用；上游同步与门禁归属分枝 UPGRADE.md，参考基线与演进账归属演进台账 UPSTREAM-BASELINE.md，净室声明见 THIRD_PARTY_NOTICES.md
结构与冷热：双区止步线；全局基线位于下半区首节 #baseline，滚动演进归口 UPSTREAM-BASELINE.md
维护自检：写前重读磁盘最新稿；上半区零代码字面量、路径、配置键、提交号、版本号与跳转链；改标题直刷同树链接、仅基线槽留 <a id>；外链沉底、纯结果自包含
-->

面向产品立项前与阶段门决策的手动触发压测顾问团，直接回答今日投不投、投到哪一档、为何优于替代方案、最大代价与翻盘条件。全包净室原创，以客观因果机制、同量纲分账与可观测行为证据推演，禁用第一人称名人腔与扮演，并与已有需求文档或原型的多角色评审严格切分。

## 决策边界与双入口
本顾问团支持双入口协同：一是「初次立项压测」，在敲定投入前先做立题体检并冻结决策对象、今日时点与投入承诺档位（不投、七天内极低成本可逆取证、有界可逆试点、全量或不可逆重投入四档），同时将物理或商业上可独立解耦的低层止血或探索项剥离单裁，避免原打包方案否决时株连合理子项；二是「实验后携证过门」，携带前轮实测数据或历史纪要过门时跳过重复追问，核验样本与自然成熟窗后直接裁定晋级、续观或提前止损。

无论哪个入口，开篇均正面直答原提案三选一（今日可执行、前置补齐后可重审、永久否决）与今日允许投入档位。若团队已有详细需求文档或交互原型、只需核查研发测试与合规可行性，应直入已有需求评审会，不交由本顾问团。

## 四透镜协同与输出方式
每次评审先剥离表层问法并提炼纯事实骨架，按最高翻转风险仅启用最相关的透镜，避免凑数稀释判断；命中「持续上线新功能但用户沿用旧办法或核心指标不动」时，必联查供需两端以识别功能堆积与切换净亏。

| 透镜 | 聚焦的核心决策盲区 | 关键判断武器 |
| --- | --- | --- |
| Cagan 风险与赋能 | 价值、可用性、可行性与商业可行四大风险失控，或团队沦为只接需求的功能工厂 | 风险上限约束投入档位、跨职能探索铁三角与现实组织适配诊断 |
| Torres 持续发现 | 未锁定用户行为结果就押注单一方案，或把口头偏好误当真实需求 | 机会方案树（先拆用户目标再对比至少三套异质方案）、五维最危险假设（一旦证伪即推翻整笔投入的前提）与行为证据口径 |
| 俞军 用户价值与交易账 | 新体验减旧体验再扣四维替换成本后实际净亏，或高频算力维护成本击穿定价 | 锚定自然留存或合同周期的时间、资金、非量化三层同量纲分账、人工智能核对返工税、最坏损失边界与最低成本首查 |
| Perri 反功能陷阱 | 用发版数量冒充业务成效、战略目标与一线执行断链，或供需失衡导致交付无效 | 功能工厂三大红旗、战略部署四层断链排查、迭代试错循环与供需对称双筛 |

执行上默认单人零外部协作者即可跨端完整运行，深度模式先逐镜锁定独立底牌与最强反例以防自我锚定；仅获当次显式授权且环境支持时启用多子代理隔离盲审，全量重投另派独立反例挑战者。结果按轻重双模呈现：常规无分歧议题输出一屏快判，全量重投、实质分歧、隔离盲审或指定深度版升格完整立项纪要；真实共识如实汇报不伪造反对票，废除模糊「条件推进」。面对商业定价与财务建模、产品驱动增长（靠产品体验带动自然获客与转化的增长模式）、实验统计功效、大模型评测选型、法务合规与复杂大客户销售博弈等外部专业盲区，一律直白交底并给出填好本轮目标、核心假设与约束的实参化接力指令。

---
> 以下为研发、运维与跨会话 AI 查阅的技术契约与维护红线；产品阅读可到此结束。

<a id="baseline"></a>
## 全局基线与当前交接状态
- **版本与现场基线**：远端 Git 基线 `main@058a8b0`（标签 `v3.1.0`，仓库 [clearlove7818/waa-pm-advisory-board][repo]）；本地重构态 **`v3.2.0`（在途／本地态 · 2026-12-23）** 已完成 19 项审查缺陷清零、声明式多子代理盲审解耦（零宿主与委派表单耦合）、双入口携证过门、俞军周期硬锚定与 AI 核对税/算力倒挂核算，以及 `doc-vibe-map` 三文档活基线对齐。**Delta-Only 差集**：本机四端安装目录当前维持上一已推送基线 `v3.1.0`（其中 Antigravity CLI `~/.gemini/config/skills/waa-pm-advisory-board` 为独立物理目录，发布后须与 CC-Switch 一并同步）。
- **静态结构与零强依赖**：当前共 14 个纯静态文本文件（`0` 脚本、`0` 执行位）：`SKILL.md`、`README.md`、`UPGRADE.md`、`UPSTREAM-BASELINE.md`、`THIRD_PARTY_NOTICES.md`、`LICENSE`、`agents/openai.yaml`、`references/{divergence-and-ruling,parallel-review,ecosystem-routing}.md` 与 `references/frameworks/{cagan-risk-empowered,torres-continuous-discovery,yujun-value-transaction,perri-build-trap}.md`。启用手动三锁（`disable-model-invocation: true` + `MANUAL-ONLY.` + `agents/openai.yaml` `allow_implicit_invocation: false`），零强制外部依赖（`waa-agent-delegation` 仅按声明式契约可选启用；生态接力 `11` 项现役 = `10` 项 `pm-*` + `grilling`，加 `1` 项备用 `product-manager-skills`）。
- **验真与交接边界**：静态 10 项门禁、`doc-tool.mjs check`（`full_pass`）、6 道逻辑与算账沙盘校验及核心文件两轮干净工友盲审均已通过；四端安装同步后的真实模型交互实跑留待发布同步后真机观察。

## 四端安装与手动调用
- **安装路径**：复制本目录至 Claude Code `~/.claude/skills/waa-pm-advisory-board`（项目 `.claude/skills/`）、Codex `~/.codex/skills/waa-pm-advisory-board`（`.agents/skills/`）、OpenCode `~/.config/opencode/skills/waa-pm-advisory-board`（`.opencode/skills/`）、Antigravity CLI `~/.gemini/config/skills/waa-pm-advisory-board`；CC-Switch 可同步 [clearlove7818/waa-pm-advisory-board][repo]（不勾选原版 `pm-advisory-board` 防触发冲突）。
- **调用前缀**：Claude Code / OpenCode / Antigravity CLI 用 `/waa-pm-advisory-board <议题>`，OpenAI Codex 用 `$waa-pm-advisory-board <议题>`；默认对话输出零写盘，显式指定路径时可保存 `.md` 决策快照供后续过门重审。
- **典型示例**：快判 `/waa-pm-advisory-board 今天该不该批 5 万元试点把中小商户报表改自动生成？仅 6 句口头好评`；携证过门 `$waa-pm-advisory-board 携带首周 L1 实测转化率 18%（n=60）与前次快照过门，能否晋级 L2`；授权盲审 `/waa-pm-advisory-board 授权并行盲审，评估下季度全量重构计费引擎（L3）`；上游同步 `/waa-pm-advisory-board 上游 pm-advisory-board 有更新，按 UPGRADE.md 只读评估`。

## 现役防重踩维护红线
- **版本单点真源**：现行版本号仅维护于 `SKILL.md`、`README.md#baseline` 与 `UPSTREAM-BASELINE.md`，禁止写入其余文档或各篇 `#` 标题。
- **2A / 2B 契约同源**：`SKILL.md` 4 项单镜契约与 `references/parallel-review.md` 盲评粘贴框须 100% 同源，改动必双点联动。
- **零宿主与委派耦合**：`SKILL.md` 与 `references/**` 禁用宿主底层工具名及委派表单副本，轨道 2B 仅声明业务隔离契约并在不可用时自动回退轨道 2A。
- **四态双时钟与 `L0` 免实验**：未满样本判暂无法裁决，短期代理最高封顶 `L1→L2` 严禁批 `L3`；触发二级 `L0` 永久否决直接免设 `L1` 实验与双时钟阈值。
- **双平面「分层兼容」严界**：仅当平面 1 一致、平面 2 一致判「前置补齐后可重审」且严格满足 `L0 < 今日 < 原案` 时成立；平面 2 分歧须强制升格完整立项纪要。
- **俞军周期 `T` 与 AI 成本核算**：`T` 须硬锚定自然留存窗或合同期防拉长凑盈利；概率性功能计入 AI 核对返工税，企业侧必核高频推理算力变动成本倒挂。

## 关联模块
- 路由与协议：[总控入口 SKILL.md](./SKILL.md) · [跨镜治理与双模模板](./references/divergence-and-ruling.md) · [轨道 2B 隔离盲审](./references/parallel-review.md) · [生态硬切与接力](./references/ecosystem-routing.md)
- 治理与合规：[上游同步协议](./UPGRADE.md) · [参考基线与演进台账](./UPSTREAM-BASELINE.md) · [净室声明与归属](./THIRD_PARTY_NOTICES.md) · [MIT 许可](./LICENSE)

[repo]: https://github.com/clearlove7818/waa-pm-advisory-board
