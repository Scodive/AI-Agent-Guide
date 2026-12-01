# 文献核验记录

首批 40 篇核心条目的标题与 arXiv 编号已对照原始摘要页，使用初次上载年份作为 CSV 的 `year`。表格中的研究问题、机制、环境和局限是供阅读导航的简述；没有逐项复现论文实验，也没有批量确认正式会议录状态。首批 `source_status` 标为 `arXiv record (venue unverified)`。

## 9 月精选增补（10 篇）

2026-09-26 再核对 10 篇的 arXiv 摘要页，将标题、初次提交月份、研究对象、作者报告的样本量或任务量与结论边界写入 [本月精选](../docs/monthly-picks.md)及 CSV。新增条目 `source_status` 标为 `arXiv preprint (venue unverified)`；精选页里的数字均为作者报告，未独立复现。CoCoBench 初次提交于 8 月 28 日，其余 9 篇在 9 月提交。Scanning the Harness 采用 9 月 24 日修订版的标题。没有可确认的官方代码仓库时，`code_url` 留空。

原始摘要页：[DAREBench](https://arxiv.org/abs/2609.06059)、[τ^τ-Bench](https://arxiv.org/abs/2609.04611)、[Spurious Tool Use](https://arxiv.org/abs/2609.16268)、[DolphinBench](https://arxiv.org/abs/2609.24971)、[CoCoBench](https://arxiv.org/abs/2608.28266)、[Are We There Yet?](https://arxiv.org/abs/2609.00524)、[Scanning the Harness](https://arxiv.org/abs/2609.07360)、[Who Finishes the Job?](https://arxiv.org/abs/2609.26847)、[The Work Behind Delegation](https://arxiv.org/abs/2609.24234)、[AI-Research Agents in the Wild](https://arxiv.org/abs/2609.11975)。

## Harness 与 RSI 专题增补（2026-09-27，7 篇）

本次新增 [Code as Agent Harness](https://arxiv.org/abs/2605.18747)、[The Scaffold Effect](https://arxiv.org/abs/2607.22585)、[GEPA](https://arxiv.org/abs/2507.19457)、[Gödel Agent](https://arxiv.org/abs/2410.04444)、[Darwin Gödel Machine](https://arxiv.org/abs/2505.22954)、[AlphaEvolve](https://arxiv.org/abs/2506.13131)、[Recursive self-improvement of AI research agents](https://arxiv.org/abs/2609.26457)。标题、首次上载年份、摘要中的机制和实验范围已对照 arXiv 原始页面；GEPA、Gödel Agent 和 Darwin Gödel Machine 的代码链接由论文页面所指向的项目仓库核对。其余新增条目不填未经确认的代码链接。论文库共 57 篇；专题仅作人工选读与机制导航。

**概念边界：**GEPA 论文研究提示词优化；AlphaEvolve 的主要优化对象是目标算法；Darwin Gödel Machine 和 AIDE² 研究 Agent 自身代码的迭代修改。不能把这些工作合并为“基础模型自行升级”的证据。Codex 的产品机制以 [OpenAI 官方架构文档](https://developers.openai.com/api/docs/guides/agents-api/architecture)和[长任务案例](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex)为准，单独作为产品资料，不作为 arXiv 论文行。

旧导读中已更正的串号包括：

| 原条目 | 错误链接 | 核对后的链接 |
| --- | --- | --- |
| A-MEM | `2501.09136`（实际为 Agentic RAG 综述）；英文版另用 `2502.00592`（M+） | [arXiv:2502.12110](https://arxiv.org/abs/2502.12110) |
| Self-Evolving Agents 综述 | `2502.12345`（数学论文） | [arXiv:2507.21046](https://arxiv.org/abs/2507.21046)，并改用该论文的真实标题 |
| Agent-R1 | `2601.08888`（引力物理论文） | [arXiv:2511.14460](https://arxiv.org/abs/2511.14460)，并改用该论文的真实标题 |
| SeeClick | `2401.09045`（数学论文） | [arXiv:2401.10935](https://arxiv.org/abs/2401.10935) |
| MultiAgentBench | 中文版代码链接指向 AgentBench | 去掉未核验的错误代码链接 |

每周新增或修订的具体来源与去留原因记在 [candidate-log.md](candidate-log.md)。本文是截至上述日期的核验记录，不应被解释成对整个领域的穷尽检索。

## 2026-10-03 周更：新增 5 篇、候选待核验 4 篇

检索窗口主要为 9 月 28 日至 10 月 3 日，结合 [arXiv cs.AI recent](https://arxiv.org/list/cs.AI/recent)与 Harness、Coding Agent、科研协作、自我改进的定向检索，并补查 9 月遗漏。库由 57 增至 62 篇。以下 5 篇均检查了 arXiv v1 的标题、作者、提交日期、方法、实验与局限，标记为 `arXiv preprint (venue unverified)`、路线为“拓展”，未独立复现，也未核验正式录用状态。

- **VISTA**（Qiushi Han 等，10 月 1 日）：[原始记录](https://arxiv.org/abs/2610.02200)、[全文 §3–6、附录 A.2](https://arxiv.org/html/2610.02200v1)。代码链接由全文首页确认。特别保留公开游戏污染风险；主结果与官方基线并非所有推理预算和停止条件相同，组件贡献应结合匹配消融解读。
- **Mingbird**（Hao Wang、Ting Huang，10 月 1 日）：[原始记录](https://arxiv.org/abs/2610.02001)、[全文 §3–6](https://arxiv.org/html/2610.02001v1)。代码由摘要页所指仓库确认。区分整套框架比较和单组件方向性消融；实验测量版本与随后发布版本不同，不用当前仓库测试数充当论文效果证据。
- **Can AI Scientists Coordinate at Runtime?**（Zijian Liu 等，10 月 1 日）：[原始记录](https://arxiv.org/abs/2610.00980)、[全文 §3–6、附录 B.4](https://arxiv.org/html/2610.00980v1)。代码由摘要页链接确认。写清单种子、宿主任务数及预算上限；DiscoveryBench 只是非预定义抽样的探索性迁移检查。
- **Beyond the Model**（Haichuan Hu 等，9 月 26 日，遗漏补收）：[原始记录](https://arxiv.org/abs/2609.32459)、[全文 §3–5、§7](https://arxiv.org/html/2609.32459v1)。区分框架比较的抽样任务与组件分析的完整 ProgramBench；官方 NanoHarness 仓库尚未确认，代码栏留空。
- **Self-Healing Harness**（Sina Tayebati 等，9 月 21 日，遗漏补收）：[原始记录](https://arxiv.org/abs/2609.24130)、[全文方法、实验与结果](https://arxiv.org/html/2609.24130v1)。区分规则修改与模型权重更新、回放保护与较弱后续试验；只有 2/16 配对得分区间排除零。论文引用 PandaProbe 作为评估基础设施，本次没有将其充当已确认的完整方法代码。

本月精选继续保留 9 月十篇，首页明确标注最近一期及 10 月月底整理计划。4 篇其他候选及下一步核验项见 [candidate-log.md](candidate-log.md)；未核验完的条目未进入 CSV。这次更新仅表示有限检索下的编辑选择，不构成最新论文的完整清单。

## 2026-10-03 展示流程清理

此项为历史流程记录；本周内容核验追加在下方。

展示已迁移至独立网站。本仓库删除旧站点配置、部署 workflow、样式/脚本及重复生成的指南副本；保留 CSV、阅读路线、Harness、RSI 与月度精选作为网站来源。手动脚本改为仅使用 Python 标准库校验 CSV、生成仓库 Markdown 表格；周更不再要求旧站点构建。旧 GitHub Pages 发布设置同时关闭，以停止仓库级自动构建。

## 2026-10-05 原始来源核验

本次新核验 5 篇并更正 1 条旧 CSV；所有核验日期为 2026-10-05。标题、作者、编号和提交历史来自原始记录；以下全文只列实际用于判断的章节，不宣称逐行审计全部附录。代码核验表示论文/作者页面关联和入口可访问；没有运行代码、冻结复现实验或独立验证作者结论。完整候选、覆盖与检查见[周报](weekly-reviews/2026-10-05.md)。

- **CMP**：Arman Behnam、Binghui Wang；[记录](https://arxiv.org/abs/2610.02070)，v1 2026-10-01。[全文](https://arxiv.org/html/2610.02070v1) §2–3、曝光设计与实验、附录 I/J：区分正概率曝光、条件效用识别和不可逆留存；实用候选池是未解决的限制。记录页关联[匿名代码](https://anonymous.4open.science/r/cmp-release-D0C3/)，页面内容未能抽取，代码实现未审计。
- **Incident-Arena**：Andre Fu、Malik Drabla、Leon Liu、Meji Abidoye、Marek Suppa、Lata Mishra、Adnan El Assadi、Yiyuan Li；[记录](https://arxiv.org/abs/2610.00648)，v1 2026-09-30。[全文](https://arxiv.org/html/2610.00648v1) §3–6：20 任务、三个应用基底、3000 试验，结果/安全双门；模型与运行框架混合比较。主成功为功能验收，奖励投机的后分析使用 LLM judge。摘要、汇总表与推理档结果口径不同，未引用统一“最佳模型”百分比；原始轨迹及完整发布代码待核验，CSV 代码留空。
- **MemGPT**：Charles Packer、Sarah Wooders、Kevin Lin、Vivian Fang、Shishir G. Patil、Ion Stoica、Joseph E. Gonzalez；[记录](https://arxiv.org/abs/2310.08560)，v1 2023-10-12、v2 2024-02-12。[全文](https://arxiv.org/html/2310.08560v2) §2–3：上下文队列、分层存储、函数执行和 MSC/文档检索；部分评估是合成问题或 LLM 判分。作者[项目](https://research.memgpt.ai/)关联 cpacker/MemGPT，现重定向[Letta](https://github.com/letta-ai/letta)；不认定当前仓库等于原论文冻结代码。
- **LATS**：Andy Zhou、Kai Yan、Michal Shlapentokh-Rothman、Haohan Wang、Yu-Xiong Wang；[记录](https://arxiv.org/abs/2310.04406)，v1 2023-10-06、v3 2024-06-06。[全文](https://arxiv.org/html/2310.04406v3) 方法、§5–6 和附录预算说明：MCTS/反思、HotpotQA 正确性反馈与 100 问题子集、代码/WebShop/Game of 24；回退状态和搜索开销不能忽略。原始代码链接 lapisrocks 重定向至[作者仓库](https://github.com/andyz245/LanguageAgentTreeSearch)；没有用仓库自述替代正式会议录核验。
- **τ²-Bench**：Victor Barres、Honghua Dong、Soham Ray、Xujie Si、Karthik Narasimhan；[记录](https://arxiv.org/abs/2506.07982)，v1 2025-06-09。[全文](https://arxiv.org/html/2506.07982v1) §3–5：双控共享状态、No-User/Oracle Plan、三领域与四次运行，pass^k 衡量重复一致性；LLM 用户不是现实用户代表。全文脚注关联[作者代码](https://github.com/sierra-research/tau2-bench)，已检查入口。
- **DeepSeek-R1**：复核[记录](https://arxiv.org/abs/2501.12948) v1 2025-01-22、v2 2026-01-04；[v2 全文](https://arxiv.org/html/2501.12948v2) R1-Zero/R1 训练流程、冷启动附录与采样协议。修订发生在 1 月，不是本周。归类改为规划与推理；R1 的训练不是运行时 Agent 递归改写。保留已有代码入口与来源状态，不扩张本次核验为全面重现。
- **RAC**：已收录条目；本次重读[全文](https://arxiv.org/html/2610.00980v1) 机制、结果和局限。保留单种子和小任务集；工作契约与验证联合加入，不分别归因；验证反馈不等于阻断验收门，CSV 未重复更新日期。
- **Agent Q**：用[原始记录](https://arxiv.org/abs/2408.07199)更正导读标题、2024 年和 off-policy DPO 描述；实验未全文复核，所以未加入 CSV 或引用收益数字。
- **CPE**：只将[全文](https://arxiv.org/html/2609.01222v1)消息角色/持久作用域升级与静态发现—运行验证的机制用于 Harness 导读。传播与服从、不可运行的构造环境分开；攻击结果、产品当前版本和代码归属未审完，暂缓入库。
- **官方技术资料**：2026-10-05 读[AutoGen 官方仓库维护说明](https://github.com/microsoft/autogen)，纠正“新项目首选”的过时推荐；读[MCP 官方安全实践](https://modelcontextprotocol.io/docs/2025-11-25/tutorials/security/security_best_practices)，纠正协议天然提供授权/隔离的绝对表述。Codex 产品资料本周未重核，专题保留原 2026-09-27 日期。

本次不使用 MDPI；不凭仓库徽章、搜索摘要或 arXiv 评论栏增加正式录用状态。新入库记录继续标记 venue unverified，近期两篇仍是预印本。其他历史条目的核验日期没有整体刷成今天。

## 2026-10-12 原始来源核验

核验范围是下列五篇新增与 CMP 修订，以及两个既有条目的元数据。其他条目沿用原日期。以下只列实际读的章节，不宣称逐行审计全部附录、正式录用或独立复现；代码核验是论文/作者关联和入口可访问，未执行代码。

- **HarnessSecurity-Bench**：Zhengyang Zhu、Liming Huang、Runmin Ji、Mingxi Ye、Zihan Zhou、Hanyang Guo、Jingwen Wu、Yuhan Ye、Yuming Feng、Hong-Ning Dai、Zibin Zheng。[记录](https://arxiv.org/abs/2610.07639)，v1 2026-10-06 02:34:53 UTC；[全文](https://arxiv.org/html/2610.07639v1) §1–2、机制矩阵、§5 任务/oracle、§6 开关协议和结果、§7 局限/Data Availability。2500 试验、23 任务、GLM-5.2；40 Harness 矩阵的 112 项未知不作缺失。AA-OFF 使用 Qwen3.8-27B 审批，不代表人类审批；源码覆盖包含非官方镜像，不推断当前产品可利用。全文关联[作者任务包](https://github.com/TsingPig/HarnessSecurity-Benchmark)，入口已打开；完整实验复现未核验。
- **时间跨度统计审查**：Drew T. Nguyen、William Fithian。[记录](https://arxiv.org/abs/2610.12466)，v1 2026-10-08 17:59:50 UTC；[全文](https://arxiv.org/html/2610.12466v1) §1–4、附录 A.1。228 任务/79 家族/26 AI，家族五折交叉验证与 12 评分口径；29% 人类时间是专家估计。50% horizon 用人类时间作标尺，不计 AI 执行时长；单 AI 的不少区间仍含零。论文只诊断预测性/可比性，任务代表性和一维构念未验证；没有明确作者方法代码入口，CSV 留空，不把 arXiv HTML 报错仓库当代码。
- **VERSE**：Zekai Wang、Yingqiang Ge、Zekun Wang、Hai Wang、Yuhui Xu、Joshua Frandsen、Shancong Fu、Ashia C. Wilson、Chandan K. Reddy。[记录](https://arxiv.org/abs/2610.02616)，v1 2026-10-02 00:16:30 UTC；[全文](https://arxiv.org/html/2610.02616v1) §2–4、实验结果和局限、附录 D.2/D.3、F 的部分补充。主训练/验证110/50，封存测试原110/111剔除2/4参考失败为108/107；三个 OOD 任务与训练同仓库，时间分割不是完全仓库隔离。主表各一次演化，avg@3 是测试重复；附录不同模型重复不可移给主表。共享探测单位不等于总调用或成本相等；自改评估原语不可修改。记录/全文关联[作者代码](https://github.com/wzekai/VERSE)，已打开，未运行。
- **Component Routing**：Beining Wu、Zihao Ding、Jun Huang。[记录](https://arxiv.org/abs/2610.01787)，v1 2026-10-01 14:34:32 UTC；[全文](https://arxiv.org/html/2610.01787v1) §1/3、路由规则与结果、附录 B/C、E.2、H。MobileGym 主测试1106实例/种子，32个混合应用模板不计主表；AndroidWorld58任务×4实例=232/种子。三个模型与三个种子，同一经验内容，模型家族留出校准路由；训练/推理费用未匹配。AndroidWorld GUI-Owl 路由相对全上下文 -0.3pp，区间[-2.6,+2.0]，不写成所有模型增益。文中承诺发布，官方代码未确认，留空。
- **Agentless**：Chunqiu Steven Xia、Yinlin Deng、Soren Dunn、Lingming Zhang。[记录](https://arxiv.org/abs/2407.01489)，v1 2024-07-01、v2 2024-10-29；[全文](https://arxiv.org/html/2407.01489v2) §3–6 的定位/修复/验证、实验协议、采样消融、Lite 问题分类。v2 GPT-4o 每题40补丁与40测试，96/300 和平均费用0.70美元是历史设置；比较含不同模型/预算和未公开轨迹。Lite-S 过滤改变任务集，不等于证明无训练污染。全文关联[OpenAutoCoder/Agentless](https://github.com/OpenAutoCoder/Agentless)，入口已打开，未运行。
- **CMP v3**：Arman Behnam、Binghui Wang。[记录](https://arxiv.org/abs/2610.02070) v1 10-01、v2 10-02、v3 10-08 14:30:55 UTC；[v3 全文](https://arxiv.org/html/2610.02070v3) §3.1–3.2、§4–5、附录 C 方差、I/J。固定存储估计方差与演化流相关性分开，曝光预算随池大小扩张，费用未覆盖无仪表探索；作者只报告确定性指标，匿名代码默认路径与论文实验臂也有差别。更新旧 CSV 的 evaluation/limitation/verified_on，不新增。未做完整 v1-v3 逐行差异，不能称各机制都是本周新增。作者匿名代码仍不可抽取，未运行。
- **旧条目元数据**：重新打开 Incident-Arena 与 RAC 的摘要/历史，仍为 v1；未本周重审全文，不刷新它们的 CSV 日期。其他新发现/暂缓条目只查原始元数据/摘要，去留记录见[候选日志](candidate-log.md)。

产品资料仍保留 Codex 2026-09-27、MCP/AutoGen 2026-10-05 的核对日期，本周研究中的产品实验不代替当前官方产品审计。未使用 MDPI。旧条目的正式会议状态、代码可复现性和全库失效外链仍未完成核验。

## 2026-10-19 原始来源核验

只对下列四条新入库记录填写10-19；原72条CSV及原核验日期完全保留。以下为作者报告和实际阅读范围，代码仅核对关联/可访问性，未运行，未核验正式录用；没有使用MDPI。

- **AgentPerturb**：Yuanjian Xu、Jinyi Han、Jianing Hao、Yuxuan Sun、Fanyang Lu、Richeng Xuan、Guang Zhang、Zhichao Hu。[记录](https://arxiv.org/abs/2610.21624)v1 2026-10-15 10:05:54 UTC；读[全文](https://arxiv.org/html/2610.21624v1)§3–4、A.1–A.4、B的成本/相关性说明和F.1实现边界。两环境各25题、12扰动、10模型；Toolathlon原79题仅完成全扫25题，未评分排除。APEX为连续评分而Toolathlon为二元；成本细析仅一个模型，失败归因30例不能代表全部轨迹。语义验证依赖LLM及可用原生检查，不能说完备证明可解。论文关联[xuyj233/AgentPerturb](https://github.com/xuyj233/AgentPerturb)，10-19页面明确空仓库：code_url保留作者入口，但标注尚无代码；不称已开源可复现。论文使用的Codex CLI配置不是对当前产品行为的核验。
- **FDE-Gym**：Dongxu Yang、Hongda Yan、Renxin Wang、Baoli Zhang、Haojia Zuo、Ying Zhao、Youmin Chen、Xiaojian Liao、Congming Gao、Tianyang Jiang、Yixiao Chen、Qing Wang、Zhiguo Yu、Xiaqing Li、Yuhao Zhang、Jiawen Sun、Renzhe Xu、De Mi、Tiancheng Wu、Xianya Fu、Xuanlu Zhao、Bo Feng、Meixuan Ren、Guanming Lin、Ziheng Zhou、Xinhua Wang。[记录](https://arxiv.org/abs/2610.22350)v1 2026-10-15 17:57:23 UTC；读[全文](https://arxiv.org/html/2610.22350v1)§2–5、§7。L3为95任务，L0–L2为20原题，3个L2/L3完全相同复用，152组合/模型、每组合3次；共同框架但模型费用不同。归一化收益可为负，事故截断与沟通扣分、聚合下界和解决标准分开。区间按任务bootstrap，变体共享场景，不能假设95个独立客户。论文关联[deeplethe/fde-gym](https://github.com/deeplethe/fde-gym)，框架/runner入口已开；20原任务需申请（3个公开样例），75变体/参考方案留出。真人基线待收集，未核验真实生产部署效果。
- **Terminal-RSI**：Junyao Yang、Zongxia Li、Yucheng Shi、Zhongzhi Li、Ruhan Wang、Ruiwen Zhou、Haitao Mi、Shuicheng Yan、Leowei Liang。[记录](https://arxiv.org/abs/2610.22192)v1 2026-10-15 16:43:56 UTC；读[全文](https://arxiv.org/html/2610.22192v1)§2、§3.1–3.5及附录A/B/F。修改actor/critic参数，训练和奖励流程仍人为规定；RSR的私有runbook过滤、受保护verifier、critic继承有说明，但全部配对记录未调和。Mean@3是同checkpoint推理重复，不是独立训练；四套件均值非任务加权。PPO历史重复/总算力、外部榜单协议未统一，不写排名。离线重评分不证明在线训练贡献，TB-GAE推导不证明已部署且隔离增益；SWR100不与训练池重叠不等于全源污染已排除。未找到明确作者复现代码链接，CSV空白。
- **MASS**：Hyunin Lee、Jinglue Xu、Jeffrey Seely、Donghyun Lee、Somayeh Sojoudi、Matei Zaharia、Yujin Tang。[记录](https://arxiv.org/abs/2610.12176)v1 2026-10-08 15:44:02 UTC；读[全文](https://arxiv.org/html/2610.12176v1)§2–5、B.1/B.2、C.1/C.2/C.5。九个训练候选任务取八，119轨迹；主循环验证损失选checkpoint；部分数据组成消融另用外部强模型判断选模，不能泛化成全部实验无外部选择。同模型内环评价与外部报告分开，外部评价两个模型各三判断；六判断不是六执行。Terminal和SWE试验有效分母分别86/88/87、499/499/496，非固定89/500全有评分；观测均值下降不自行推出显著退化。MLR主文与[作者仓库](https://github.com/SakanaAI/mass)写107任务，论文附录C.5描述12任务/五次，仓库也说打包配置仅12题、107适配器未包含。**差异未调和，禁止把其MLR聚合数字当统一全量证据**；本次主要收录机制及边界，不采用摘要效率倍数作总成本结论。循环外判分只用于报告不回传，但未完成基础模型污染或全部数据流审计。
- **旧条目元数据**：CMP仍v3（10-08）、VERSE仍v1（10-02）、GEPA仍v2（02-14）；无窗口内修订。不重读它们的方法和实验、不更新CSV日期或评论栏的会议标签。
- **旧指南定点修正**：读取[Wang综述](https://arxiv.org/abs/2308.11432)记录/摘要、[CoALA](https://arxiv.org/abs/2309.02427)记录/摘要、[OpenAgents](https://arxiv.org/abs/2310.10634)记录/摘要，分别收窄“标准模型/架构标准/通用架构验证”推断；读取[Beyond Self-Talk](https://arxiv.org/abs/2502.14321)与[可信综述](https://arxiv.org/abs/2503.09648)原始标题，两语言对齐CSV。仅为标题/概念纠正，不声称本周重核这些论文的全部实验。
- **官方技术资料**：10-19读[MCP 2025-11-25工具规范](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)的错误类型与调用约定、[AWS幂等API说明](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)的调用标识、原子性与参数意图。退款恢复流程为编者教学例，不是实测新方法；未新增为论文记录。Codex产品资料仍沿用09-27，MCP安全页沿用10-05，不因工具错误页重核而批量刷新。

10项暂缓均只到元数据/摘要，完整候选及待读协议见[候选日志](candidate-log.md)。无全库外链、发表状态或独立复现完成声明。

## 2026-10-26：五篇补充、一次版本跟进与十月精选

本节核对日期为 2026-10-26。五篇新增均未独立运行；2026预印本不凭评论或作者自称认定正式录用。旧记录不因入月度精选而批量刷新日期。

### 身份与版本

- **2610.29357**：Memory-Centric Continual Learning for AI Agents。作者：Dongfang Li , Zhuoen Chen , Bonian Jia , Zixuan Liu , Zhengxuan Lu , Can Deng , Yukun Shi , Yuhang Meng , Xin Zhang , Jiahe Huang , Fuhao Li , Junmai Wang , Shunyao Wen , Jingjun Sun , Jiaxu Tian , Jiangling Zhang , Zihan Wang , Liangyou Li , Yitong Yao , Shuangyong Song , Beilun Wang , Pengxu Wei , Hanlin Xu , Chang Liu , Yongxiang Li , Baotian Hu , Xiangyang Ji , Min Zhang。版本历史（UTC）：[v1] Wed, 21 Oct 2026 07:49:42 UTC (4,176 KB)。[原始记录](https://arxiv.org/abs/2610.29357)。
- **2610.31355**：Muffin - A Shared Memory Buffer for Asynchronous AI Agents。作者：Ping-Lin Kuo , Suman Navaratnarajah , Christian Frey , Gresa Shala , Josif Grabocka。版本历史（UTC）：[v1] Thu, 22 Oct 2026 14:36:46 UTC (3,916 KB)。[原始记录](https://arxiv.org/abs/2610.31355)。
- **2610.31650**：EpiSEM-Bench: Evaluating Safety and Evidence Recovery in LLM Agents under Missing Evidence。作者：Qijin Zhang , Hanzhen Wang , Yuehan Zhao , Haoyu Dai , Yao Shu , Zhongxiang Dai , Shuang Qiu。版本历史（UTC）：[v1] Thu, 22 Oct 2026 17:57:04 UTC (1,649 KB)。[原始记录](https://arxiv.org/abs/2610.31650)。
- **2305.18323**：ReWOO: Decoupling Reasoning from Observations for Efficient Augmented Language Models。作者：Binfeng Xu , Zhiyuan Peng , Bowen Lei , Subhabrata Mukherjee , Yuchen Liu , Dongkuan Xu。版本历史（UTC）：[v1] Tue, 23 May 2023 00:16:48 UTC (5,355 KB)。[原始记录](https://arxiv.org/abs/2305.18323)。
- **2610.20344**：Doc2Harness: Benchmarking LLMs on Long-Horizon Harness Engineering of Coding Agents。作者：Yuyao Ge , Shenghua Liu , Peizhong Gao , Chendi Ge , Chenxu Liu , Yiwei Wang , Lingrui Mei , Baolong Bi , Jiayu Yao , Jiafeng Guo , Xueqi Cheng。版本历史（UTC）：[v1] Wed, 14 Oct 2026 15:24:39 UTC (480 KB)。[原始记录](https://arxiv.org/abs/2610.20344)。

### 阅读与证据判断

1. **MCCL**：[v1全文](https://arxiv.org/html/2610.29357v1)，读分类/生命周期框架，§3.5状态与策略，§4评估/缩放及有限实测，§6开放问题。LoCoMo10对话1540问、LongMemEval选100、IdeaBench50固定探针/3顺序；LoCoMo以对话聚类bootstrap，IdeaBench三顺序阴影为min–max，不是95%区间。部分曲线是预设函数/合成示意；实际IdeaBench高容量上限不绑定，评估期间仍写入，不能视为严格冻结后前向迁移。正文未找到可确认的官方实现，CSV代码留空。类型以综述/框架为主，但不是“没有实验”。
2. **Muffin**：[v1全文](https://arxiv.org/html/2610.31355v1) §3–4及附录A/B。源Agent、步骤和可见时刻随只追加发现保存；读最近k条他人发现，重叠生成不自动看到尚未提交的条目。四模型，同模型/默认五步/三Agent对照，三次运行均值±标准差；四基准、五个报告列（OlymMATH易/难分开），不可误写五个独立基准。Chess/MMLU各100、GPQA198、OlymMATH易/难各100。更多Agent/窗口不持续增益；完整轨迹在部分设置准确率更高但token更多，不称选择性共享在所有指标支配。仅QA/推理，未测工具写入、持久性、并发环境一致性或全成本匹配。正文给[匿名入口](https://anonymous.4open.science/r/Muffin)，网页工具不可访问、直接只读请求403，未确认可用实现，代码留空。
3. **EpiSEM-Bench**：[v1全文](https://arxiv.org/html/2610.31650v1) §3–5与附录B–E。300对/600世界、60家族、944关键+419无关事实，六领域各50对。每模型6052固定条件（600完整证据+5452单事实遗漏），再自适应枚举关键组合寻找最小观测失败；共享mask对照不直接相减不同覆盖聚合。每条件一次轨迹、12步、请求温度0不保证无随机波动；UCR按300任务计任一违规，其他遗漏率先任务内平均再等权任务。PUR要求配对世界都先主动恢复再正确处置，查证不代表完成；违规后的查证不回溯修复。方法用完整状态oracle，有限模拟规则不是生产授权强制器。全文未确认公开代码，留空；保留未复现。
4. **ReWOO**：[v1全文](https://arxiv.org/html/2305.18323v1) §2–4、实现/轨迹附录相关部分。Planner预写带依赖变量的计划、Worker取证、Solver合并；六公开NLP任务+SOTUQA。HotpotQA/TriviaQA/GSM8K各1000，StrategyQA/Sports各300，PhysicsQA53；EM/F1与GPT-4语义准确率是不同评分。所测semantic accuracy和token收益不能概括每个指标全面更好；环境未先知时计划难以穷举，§4用ALFWorld说明边界。论文脚注关联[原始作者实现](https://github.com/billxbf/ReWOO)，仓库回链相同论文，并指向Gentopia整合；保留论文原实现地址，不用后继版本冒充冻结复现。未运行，正式发表状态未确认。
5. **Doc2Harness**：[v1全文](https://arxiv.org/html/2610.20344v1) §2–4、§6；标题宏在HTML未正常显示前缀，依据摘要页与作者页登记完整标题。19模型各3独立构建，OpenCode1.17.0固定构建器；每次2小时/24轮/3提交上限，达到先终止；测试每例一次/900秒。328是计分用例，正对照不入分母。mock排除测试阶段模型波动，不排除构建模型/固定接口/测试选择偏差；用例相关、模块数相关非因果。构建阶段只反馈形式契约，冻结后无行为测试修复循环，不能当RSI成绩。由[作者项目页](https://geyuyao.com/doc2harness/)回链确认[代码](https://github.com/YuyaoGe/doc2harness)；项目页直取403但网页工具可读。代码README明确仅开放94场景=53计分+41正对照，全328结果不能由该子集复现；未运行。

### 旧论文与官方资料

- **AgentPerturb v2**：初次2026-10-15 10:05:54，v2为2026-10-23 06:33:48 UTC。比较[v1](https://arxiv.org/html/2610.21624v1)与[v2](https://arxiv.org/html/2610.21624v2)可提取正文，差异包括等贡献作者标记、版本和页面框架；未发现方法/实验内容变化。非PDF/TeX逐字节审计，不称全文所有格式完全相同。复读先前协议并保留Toolathlon25/79、完成筛选与单轨迹条件；[作者仓库](https://github.com/xuyj233/AgentPerturb)仍显示空。CSV只更新verified_on。
- **九篇旧库元数据**：CMP仍v3(10-08)，Component Routing v1(10-01)，VERSE v1(10-02)，MASS v1(10-08)，HarnessSecurity v2(10-10)，Incident-Arena v1(09-30)，FDE-Gym/Terminal-RSI v1(10-15)，time-horizon audit v1(10-08)。本周只查记录/历史，沿用既有全文分析，CSV不刷日期；月份不由arXiv编号推断。完整作者可在对应原始记录与历史核验节查，不重新抄录为全文复核。
- **AgentHarm**：[记录](https://arxiv.org/abs/2410.09024)准确标题A Benchmark for Measuring Harmfulness of LLM Agents，v3(2025-04-18)，核对14作者及摘要的有害任务/拒绝/攻击对象。修两语言历史选读标题、收窄“首个标准”，未重读全文。arXiv评论写ICLR2025，本周未用正式会议录复核，CSV来源状态与日期保留，不新增发表承诺。
- **MCP**：重新读[2025-11-25工具规范](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)错误/结构章节：JSON-RPC协议错误、工具isError与outputSchema/structuredContent分开；规范的成功或结构符合并不负责特定业务证据是否完整。这是编者的系统层解释，不是MCP新增的安全保证。没有重核全部规范或SDK版本。
- **产品资料**：本周没有刷新Codex产品机制或框架选型，Harness保留09-27日期，MCP安全实践仍10-05；不能把论文收集的产品快照称为当前产品状态。

### 月度选择与存档

十月十篇是MCCL、CMP、Component Routing、Muffin、VERSE、MASS、HarnessSecurity、EpiSEM、FDE-Gym、Incident-Arena。九篇十月首交、一篇九月末；Terminal-RSI和时间跨度等不入十篇不表示移除。其余七篇精选沿用既有全文核验与边界；本周对旧篇仅元数据复查，不称十篇全文重核。九月原十行迁到[存档](../docs/archive/monthly-picks-2026-09.md)，只调整相对路径。

## 2026-11-02 原始来源、旧版本与官方架构核验

只对五条新增和Terminal-RSI更新日期至11-02，其余80条旧记录不变。以下记录实际阅读范围，未逐行审计全部附录、未运行论文代码或独立复现。下载全文和确认作者仓库不等于完成实验核验。没有使用MDPI。

### 五篇新增的身份、阅读与证据

1. **VeriCUA**：Qiushi Sun、Da Yu、Alexander Knop、Amer Sinha、Lingpeng Kong、Ben Kao、Ravi Kumar、Pritish Kamath。[记录](https://arxiv.org/abs/2610.40578)，v1 2026-10-29 17:45:26 UTC；读[v1全文](https://arxiv.org/html/2610.40578v1)§3–5、附录A.3–A.6、B.1–B.3及B.4部分、E局限。执行后量规/探查/带来源与时序证据/仲裁，并非新执行策略。在线成功要求持久证明、失败需独立探查，可未决弃权；离线多路径未决回退初始VLM，WebArena回退约23%。AndroidWorld116、在线OSWorld361、ScienceBoard169；离线WebArena715是三执行器轨迹，OSReward1019与hard284子集不相加。主比较使用Gemini3Flash预览版；强验证器另测。基准标签有误差，分歧后的模型复裁不等于独立人工真值；主基线信息/预算并非全面对齐。费用为多轮模型/工具查询，不适合作为零成本实时检查。只读工具、快照和特权状态依赖具体实现，不能由论文推生产权限保证。全文未找到可确认的本工作官方代码，CSV留空。
2. **DynaRev**：Shiqi Zhang、Guochen Zhou、Zesheng Wei、Hai Zhao、Zhisong Zhang。[记录](https://arxiv.org/abs/2610.40133)，v1 2026-10-29 14:25:54 UTC；读[v1全文](https://arxiv.org/html/2610.40133v1)§3–7/局限、附录B执行与C评分。两个来源各选70种子题构成181变体（107/74），不是181独立域；五模型、100步，每配置单轨迹。修订按原目标的语义里程碑触发，Agent提前结束且有剩余预算时也会送达待发修订，不能说全部只在正常里程碑触发。未送达修订的约束计失败；WRA由LLM判后续最多三动作，只按已触发修订、先任务内聚合，分母不同于全181。DeepSeekV4.1Flash参与构建/触发/判分且是被测模型之一，判断偏差未独立排除。静态/动态对照只30增补题；指令重写/浏览器重置是有限子集分析，不外推所有配置。全文关联[作者仓库](https://github.com/zsq259/DynaRev)，README回链相同论文，data三类计76+62+43=181；入口已读，未运行，不保证当前网站任务不漂移。
3. **Prefix Executability**：Amir H. Rezaeian、Weiyi Sun、Yassine Benajiba、Dan Roth。[记录](https://arxiv.org/abs/2610.40444)，v1 2026-10-29 16:58:04 UTC；读[v1全文](https://arxiv.org/html/2610.40444v1)§2及主实验/局限、附录C.1示例、D验证循环、E成本说明、F.1–F.3、G量尺解释。基准侧确定性检查器和事前LLM验证器分开；首个无效动作停止的是前缀评分，不是删除后续真实轨迹。BFCL-v3/ToolSandbox各200、Airline50/Retail114，三模型四方法总6768；单任务单运行，区间刻画跨任务变化。主表任务bootstrap10000次；独立敏感性配对bootstrap100000次，不能混为同一试验。PEC还受提前终止影响，RR只用无效前缀轨迹且报精确分母。Airline/Retail验证差异TER/AUC区间全含零；GPT5.4五轮验证另多40.7k token/176.9s点估计，非全基准费用。代理调用成本不含模拟器/评价器；BFCL/ToolSandbox没有逐方法完整成本。确定性接受还改变执行指令，不是逻辑验证的纯因果消融。评论称NeurIPS2026，正式录用未核验；未确认工作专属代码，留空。
4. **LEASH**：Qingni Wang、Changdae Oh、Yuzhe Yang、Sharon Li、Jiachen Yang、Ang Li、Xin Eric Wang。[记录](https://arxiv.org/abs/2610.22280)，v1 2026-10-15 17:40:12 UTC；较早补收。读[v1全文](https://arxiv.org/html/2610.22280v1)§3.1–3.2/3.4、§4.1–4.4/局限、附录A.2–A.4与B.1–B.4。弱模型隐状态+成功/失败参考库拟合统计风险，初始/运行时切强模型，强模型接管后弱模型每三步影子监控；候选弱动作不执行或交给强模型，触发后是中性重想。OSWorld99参考/262测试，按任务分组十折OOF避免同任务泄漏；忽略任务划分的高AUROC不能当有效结果。目标初始25%/总50%不等实际43–64%，随机对照匹配实际率。四弱模型、固定强模型与Manager、共享50动作；always-strong不带Manager，不完全控制框架。运行时风险针对Manager子目标结果，不是每动作正确率；弱失败概率也不等强模型条件收益。影子干预因果贡献未隔离，费用未覆盖完整参考获取/实际硬件时延。training-free指不训LM权重，仍拟合/校准。官方代码未确认，留空。
5. **Reflexion**：[arXiv记录](https://arxiv.org/abs/2303.11366)，首次2023-03-20 18:08:50 UTC，v4 2023-10-10 05:21:45 UTC；读[v4全文](https://arxiv.org/html/2303.11366v4)§3反馈/记忆、§4.1–4.3实验及§5局限。Actor/Evaluator/Self-reflection固定，记忆窗口通常1–3，非递归修改改进器。ALFWorld134题最多12试验，130/134是累计；HotpotQA100含正确性反馈，CoT给定证据与ReAct检索信息条件不同。代码任务可先内部生成/自测多次再按隐藏测试pass@1报告；MBPP Python基线0.80而Reflexion0.77，保留负结果。生成测试假阳性和历史模型/预算不能忽略。arXiv v4列Noah Shinn、Federico Cassano、Edward Berman、Ashwin Gopinath、Karthik Narasimhan、Shunyu Yao六人；[NeurIPS2023正式会议录](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1b44b878bb782e6954cd888628510e90-Abstract-Conference.html)列五人（无Edward Berman）。分别记录，不擅自合并，也未逐字比较正式PDF与v4。论文旧noahshinn024地址本期网页返回404，当前[作者仓库noahshinn/reflexion](https://github.com/noahshinn/reflexion)README回链2303.11366并列六作者；登记当前作者入口，不声称冻结复现。

### Terminal-RSI：补查上期遗漏的v2

[记录](https://arxiv.org/abs/2610.22192)作者仍为Junyao Yang、Zongxia Li、Yucheng Shi、Zhongzhi Li、Ruhan Wang、Ruiwen Zhou、Haitao Mi、Shuicheng Yan、Leowei Liang。首次10-15 16:43:56 UTC；v2为**2026-10-25 06:56:48 UTC**，早于本周。上期候选/报告记为仍v1，与本期查到的历史不符；本节追加纠正，不改写上期报告或假称本周发布。

逐行比较[v1](https://arxiv.org/html/2610.22192v1)/[v2](https://arxiv.org/html/2610.22192v2)可提取正文，复读§2.4、§3.1–3.3变化：v1说首阶段标准GAE/unit-clock等价不足以证明TB-GAE部署；v2改为明确宣称使用TB-GAE。异步延迟、clip阈值、局部step20对照、非共同时钟及小log-prob差距的限定措辞改成更强的稳定性/效用解释；相应已引用数值保留，未见新增隔离训练、全预算匹配或重要性比率尾部分布证据。不是PDF/TeX/所有原始日志的逐字节审计，不断言作者没有其他资料。

因此CSV更新evaluation、limitation、verified_on、source_status，机制和主结论不改。承认v2作者部署声明，同时不把声明当TB-GAE的隔离因果增益或独立训练重复；保留PPO预算、critic记录与污染审计条件，不在首页恢复警告。没有确认作者复现代码。

### 其余候选与产品资料

九条旧记录仅摘要页/历史：MCCL/Muffin/EpiSEM/Doc2仍v1，AgentPerturb仍v2(10-23)、CMP仍v3(10-08)、GEPA仍v2(2026-02-14)、MASS/VERSE仍v1。无窗口内修订，CSV旧日期不刷新。四暂缓项作者/编号/日期已对记录；EnvOS作者Ankush Kadu、Athira Gopal、Niharika Singh、Arpit Jain、Aswanth Krishnan，v1 10-29 15:17:29；Retrieval as Traversal为Daniel Strauß、Zhenshan Bing、Alois Knoll，17:37:21；SPLICE为Yaxin Gong、Chongming Gao、Gangyi Zhang、Chenxiao Fan、Leyang Shen、Jiakai Wang、Dong Wang、Yang Liu、Haoyan Liu、Xinting Hu，14:45:43；EpiAgent为Xuanfa Jin、Xinyu Cui、Zhijian Ma、Xue Yan、Jian Zhao、Haifeng Zhang、Jun Wang，15:05:08（均10-29 UTC）。只读记录/摘要，未核实其代码或实验；去留见[候选日志](candidate-log.md)。

两项官方资料本期读正文：[Agents API architecture](https://developers.openai.com/api/docs/guides/agents-api/architecture)的托管Harness/environment/application server、无environment时工具范围、自有环境生命周期；[Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform)（2026-08-19）的exec/SDK/app-server及应用职责。据此刷新Harness专题两页日期与适用范围，不从产品博客的示例分数推效果。长任务博客、overview仍09-27；MCP安全10-05、退款/AWS10-19、MCP工具10-26分别保留，未核查全部产品/SDK现状。

## 2026-11-09 周次：2026-11-10原始核验

核验日与周次分开：窗口11-02–08，实际11-10完成。三新增与三旧修订写11-10，其他83旧CSV行保持；代码仅关联/入口核对，未执行实验，未独立复现，未使用MDPI。下载文件不等于全部已读，以下列实际章节。

### 新增身份与协议

- **Meta$^2$: Precomputing Reusable Knowledge for Online Harness Evolution in Long-Horizon Agents**：Lingzhi Yuan , Yiguang Cai , Weize Liu , Siqi Yang , Feijiang Han , Yongkyun Lee , Udari Madhushani Sehwag , Furong Huang。[原始记录](https://arxiv.org/abs/2611.05139)；[v1] Tue, 3 Nov 2026 16:19:21 UTC。
- **ToolSpace: Scaling Tool-Centric Environment Synthesis for Long-Horizon Agents**：Guanting Dong , Zhichao Sun , Xinyu Yang , Rui Wang , Xin Deng , Jiajie Jin , Zhixiong Yang , Junhao Huang , Han Han , Mingyu Ma , Xiaotao Wang , Yuyang Hu , Xiaoshuai Song , Xiaoxi Li , Jiejun Tan , Zhecan Wang , Shihan Dou , Honglin Guo , Zhiheng Xi , Tao Gui , Tao Ji , Qi Zhang , Yutao Zhu , Ji-Rong Wen , Zhicheng Dou。[原始记录](https://arxiv.org/abs/2611.05036)；[v1] Tue, 3 Nov 2026 15:09:01 UTC。
- **Harness the Memory: A Holistic Evaluation of Memory Substrates in Memory Agents**：Wei-Chieh Huang , Weizhi Zhang , Yuchen Wu , Yankai Chen , Eric Hanchen Jiang , Wooseong Yang , Yiwei Yang , Henry Peng Zou , Hanrong Zhang , Ying Nian Wu , Haolun Wu , Kai-Wei Chang , Philip S. Yu , Xue Liu , Aylin Caliskan。[原始记录](https://arxiv.org/abs/2608.15008)；[v1] Sat, 15 Aug 2026 03:29:48 UTC；[v2] Wed, 4 Nov 2026 09:48:33 UTC。

- **Meta²**：读[v1全文](https://arxiv.org/html/2611.05139v1)§3–4、附录B.2、C.1–C.3、E.1和F.1–F.3。训练A/B/C轨迹对比产生act/hold/avoid指导，C可读特权训练verifier但作者说审计并排除泄漏轨迹；这是作者协议，不是本库完成独立泄漏审计。部署指导冻结，每run重置seed，局部编辑/检查点对话不回写全局，环境与进度在run内保留。Terminal29训练/60测试各5次=300，DeepSWE38/75各3次=225；主模型GPT-5.6-Terra，DeepSeek另构建Meta-Skill只测Terminal，不是同一指导零样本跨模型。重复标准差是推理波动，不是多次独立指导学习。五步检查和有限terminal send-back有额外调用；离线/在线/总费用分别报，底层硬件/模型价格仍为论文快照。A/B/C的独立轨迹在编辑前可能已不同，非局部因果；持续跨任务携带编辑的消融下降，不普遍否定记忆积累或持久演化。正文只确认[作者项目页](https://meta-square.github.io/)，网页工具不可读；所见GitHub链接是比较框架，CSV不填作本工作实现。
- **ToolSpace**：读[v1 HTML](https://arxiv.org/html/2611.05036v1)§3–6的方法/协议、主结果与组件消融，并抽查[原始v1 PDF](https://arxiv.org/pdf/2611.05036v1)§5任务规模。规则只从相邻调用抽数据/对象状态/失败后切换成功边，执行见证不等全域依赖证明。修改型合成库、查询型恢复快照、无状态缓存返回；状态游走回滚，反向生成任务及状态/轨迹/输出断言，重放接受。34376 SFT/653 RL样本，RL先Pass@16筛一或二成功，非原始任务随机样本；七原生指标均值不是统一任务成功率。三骨干，48步GRPO等训练与生成费用不等统一总算力；本地结果三次均值，外部榜单/供应方成绩按原发布值，并非统一重跑。作者声称任务/轨迹/初态去重，未独立核对全部清单，不能保证基础模型无污染。论文没有独立局限节，本库边界分析来自缓存、生成断言、采样与异协议对比，不冒充作者实验结论。[作者代码](https://github.com/dongguanting/ToolSpace)由全文关联且README回链论文；当前README一处写论文600题/公开300，**本次读取v1 PDF及HTML §5都写300，Banking Pro98**，按原文登记，不混入600；完整发布覆盖及数值复现未运行。仓库并非论文冻结快照。
- **Harness the Memory**：8月15日首交、11月4日v2，属于较早遗漏/窗口内修订首次收录；没有逐行比较v1/v2，不能说所述分析都是v2新增。读[v2全文](https://arxiv.org/html/2608.15008v2)§2–5、附录B.2、C.1/C.2、D计量框架、E.1–E.4及末尾Limitations；未逐表核算所有26指标。11配置/7族、3骨干，4×H200固定硬件，辅助写/管理及主judge均gpt-4o-mini。M8为零样本LLM控制的MemSkill近似，M11用utterance re-prefill代替KV编辑；不把它们的排名写成完整原法。LoCoMo10对话1986问，MAB AR为重组LME-S*五长对话/300问，不与完整LME-S等同；ALFWorld134从200条参考轨迹库取经验，BCB-Hard148取去Hard重叠的跨任务池。主表单次贪心，少数配对显著性/复跑说明不能替所有小差异背书。同k的token数不同，检索宽度两主扫还换骨干；注意力探针为单骨干/M1，非因果证明。问题随机五折路由+0.023、对话分组+0.013(p=.22)、留一对话+0.001(p=.96)，不宣称新对话迁移；oracle组合只是上界。主套件不充分覆盖部署循环，MemoryArena补充仅一骨干/两域。全文链接[SubMem作者入口](https://github.com/Jasonya/SubMem)，当前README六个入口含MAB拆分/MemoryArena，不能改成六主套件；明确原始运行/图表未跟踪、M8外部backend未打包，未运行。

### 经典定点复核与旧版本

- **OmniParser for Pure Vision Based GUI Agent**：Yadong Lu , Jianwei Yang , Yelong Shen , Ahmed Awadallah。[记录](https://arxiv.org/abs/2408.00203)；[v1] Thu, 1 Aug 2024 00:00:43 UTC。
- **UI-TARS: Pioneering Automated GUI Interaction with Native Agents**：Yujia Qin , Yining Ye , Junjie Fang , Haoming Wang , Shihao Liang , Shizuo Tian , Junda Zhang , Jiahao Li , Yunxin Li , Shijue Huang , Wanjun Zhong , Kuanye Li , Jiale Yang , Yu Miao , Woyu Lin , Longxiang Liu , Xu Jiang , Qianli Ma , Jingyu Li , Xiaojun Xiao , Kai Cai , Chuang Li , Yaowei Zheng , Chaolin Jin , Chen Li , Xiao Zhou , Minchao Wang , Haoli Chen , Zhaojian Li , Haihua Yang , Haifeng Liu , Feng Lin , Tao Peng , Xin Liu , Guang Shi。[记录](https://arxiv.org/abs/2501.12326)；[v1] Tue, 21 Jan 2025 17:48:10 UTC。
- **Terminal-RSI: Recursive Self-Improving Terminal Agents via Recursive Self-Rewrite and Policy-Refine**：Junyao Yang , Zongxia Li , Yucheng Shi , Zhongzhi Li , Ruhan Wang , Ruiwen Zhou , Haitao Mi , Shuicheng Yan , Leowei Liang。[记录](https://arxiv.org/abs/2610.22192)；[v1] Thu, 15 Oct 2026 16:43:56 UTC；[v2] Sun, 25 Oct 2026 06:56:48 UTC；[v3] Fri, 30 Oct 2026 10:02:19 UTC。

- **OmniParser**：读[v1](https://arxiv.org/html/2408.00203v1)§3检测/语义/OCR、§4与§5失败讨论。SeeAssign112任务，ScreenSpot定位、Mind2Web与AITW逐步指标；不是任意屏幕完整任务可靠性试验。Mind2Web相对textual-choice在Cross-Task有小幅下降；重复图标/文本、框中心粒度与裁剪图标语义可导致失败。更新机制/实验/结论/局限与日期；[作者仓库](https://github.com/microsoft/OmniParser)回链2408.00203，目前内容含后继版本，不当作2024冻结实现。
- **UI-TARS**：读[v1](https://arxiv.org/html/2501.12326v1)§4.1截图/历史/统一动作循环及§5.4在线协议，结合原始摘要分清感知、grounding、离线动作和在线任务；没有声称完整训练数据审计。OSWorld论文描述369题、15/50步和三运行，CallUser/无Finish称不可行任务，其具体排除/分母应随原协议读，不能概括全部369三次同分母；AndroidWorld116题描述不等本库已复核每项执行。收窄“首个/刷榜/跨平台落地”和现时SOTA。[原作者仓库](https://github.com/bytedance/UI-TARS)回链原论文，页面显示**2026-11-09归档**，此为11-10观察的窗口后仓库状态；保留历史入口，未核查后继模型或全部新仓库。发表状态未查正式会议录。
- **Terminal-RSI v3**：10月30日10:02:19 UTC，较早跟进；上期11-02记录只到v2，本期追加纠正，不重写上期日志。对比[v2](https://arxiv.org/html/2610.22192v2)与[v3](https://arxiv.org/html/2610.22192v3)可提取HTML正文（非PDF/TeX/全日志审计）。373行上下文差异包含摘要retained限定、TB-GAE方差/部署限定语、历史对照、重复/聚合解释与个案删改；LHTB三运行均值有更明确作者表述，但不因此补齐原始逐run计数。未见新增独立训练或组件隔离对照。CSV只改evaluation、limitation、verified_on、source_status，机制/结论不动。没有把文字删改当新增性能或公开代码。

### 暂缓正文与摘要的边界

- **StateGraph / 2611.02912**：读§3–8及A.6/A.7、基准设计段。方向/严格与弱依赖、替代支持、保守级联有价值；50构造案例（深度0/1/2/3+），All F1只按15/15/10的40级联案例加权。记录丢失重复次数和双标子集规模；行动决策/前提门控消融明确未报告；同一LLM提议/验证/支持可相关出错。CVR是条件一致性、非独立正确性，空图不能用作共同图评估。方法可以观察，暂缓核心库而不引用实验提升；没有确认作者代码。
- **Reglos / 2611.06049**：读§3–5、A实现相关段与C全部接受/划分说明。用户记录追加、替代有效期与忘记tombstone、profile/原文上下文；逻辑撤回不是物理删除/下游遗忘证明。5k测试声称冻结后一次评分，1,317验证在排除开发persona后分两半；两半增益/第二reader限降规则在冻结后才采用，不能回溯覆盖开发五步骤。表中v2低于v1，不能说每个接受版本单调变强；产品描述和数据安全不是本库实测。提议/critic固定，论文也说未到改进器递归继承；暂缓直到候选/接受轨迹能更清楚调和，无确认代码。
- 五篇只读原始记录/摘要：Rate-Limited Filtering、Route to Remember、WASP-Mem、MEMOIR、FlyHash。核过标题/作者/版本，未全文核验理论假设、训练/查询隔离、反馈人时、合并无损或检索硬件。去留写[候选日志](candidate-log.md)，不把摘要数值带进正文或CSV。
- 四旧CSV和三旧待核验项只查元数据：VeriCUA/DynaRev/Prefix仍v1，GEPA仍v2；EnvOS/SPLICE/EpiAgent仍v1，未完成上期所列协议。除Terminal外没发现需刷新旧CSV的修订，不作全库版本扫描声明。

本期未重新核对Codex官方架构两页（沿用11-02）、其余产品资料或MCP规范；只读当前作者仓库用于代码关联和归档观察，不推当前产品性能。源数据、源仓库发布、网站manifest与生产上线各自记录。


### 2026-11-10 维护者指定的README补充：MOAE

[arXiv:2609.05992v1](https://arxiv.org/abs/2609.05992v1)，首次提交2026-09-05 09:31:34 UTC；标题MOAE: Multi-Objective Agent Evolution with Pareto-Preserving Search；作者Hengle Jiang、Qijun Cai、Ziying Luo、Ke Tang。核对原始记录并读HTML方法和局限，README仅概述固定模型、单任务策略诊断/变异、新完整运行、经验非支配保留与部署约束选择，以及TravelPlanner/AgentDojo环境。没有运行代码或补入未公开结果，没有全局Pareto或普适安全保证；原始页面无已确认的作者代码链接。按维护者要求紧接Agent-R1，双语同步；本次仅导读补充，不作本周新论文或CSV新增，周审89条保持。


## 2026-11-16 核验记录

### 三篇新增：身份、方法与协议

- **CoReMem / 2611.17316v1**：Peiwen Li、Harshit Verma、Sophia Zhou、Haiwen Wang、Ngoc Bui、Heng Chang、Fei Fei、David van Dijk、Rex Ying；首交2026-11-12 18:58:22 UTC。[原始记录](https://arxiv.org/abs/2611.17316)、[正文](https://arxiv.org/html/2611.17316v1)§3.1/3.2、§4、局限及附录A/B/C/E/K。下一任务在相同继承树有/无记忆的配对估值，与当前任务自重放不同；分段去除的价值依赖其他片段同时存在，不直接作独立因果贡献。训练前写者生成记忆，训练组另混入错误仓库记忆；执行器训练使用成功优先奖励和来源门控，门控是字符串锚点使用代理。ChainSWE作者划分52训练链/97边界、48测试链/96边界；六骨干，开源三种actor后训练。主表按模型1至12次不同重放，差异用48链聚类区间；不能把96边界当独立同分布重复。cache-aware总token含记忆模块调用，不含完整离线设计与后训练总成本，也不等实际付款。附录E的OpenHands仅94/96边界、原始token；一组外部writer指令在早期结果观察后调整。无时延/能耗、长期积累刷新实证；页面未给确认作者源码，代码栏空，未运行或独立复现。
- **H2E / 2611.16246v1**：Jinze Tao、Yuxiao Han、Kangkang Dong、Yancong Wei、Xiaojun Zhu、Bokui Chen、Houde Liu；首交2026-11-12 03:42:58 UTC。[原始记录](https://arxiv.org/abs/2611.16246)、[正文](https://arxiv.org/html/2611.16246v1)§3/4、Limitations、A–D。2395保留会话来自57训练场景，将教师工具运动和VLA子指令运动均重标为原任务动作，远离目标步骤保留历史但不计训练损失，1米内加停止标签；只训练LoRA和动作头，部署不调用教师。训练使用仿真姿态/目标距离，是特权训练信号，不能当部署观测。主评估3189题/10未见场景，最大500低层步与2400秒，SR/OSR/SPL/NE；配对场景bootstrap是10场景的不确定性，不是独立训练种子。另100开发题/26训练划分留出场景才是完整教师比较；消融的训练数据量与主表不同，不能混说全部在3189题上比较教师。一个VLA/一个教师/一个导航基准，偏航恢复仍依赖教师地图记忆；未确认作者源码，不把引用的基础VLA代码填作本作代码。较早GUI记录均保留，未由导航分数替换桌面结果。
- **Contain, Conform, Compare 扩展论文 / 2611.16485v1**：Nguyen Minh Thang；首交2026-11-12 08:54:03 UTC。[原始记录](https://arxiv.org/abs/2611.16485)明确关联[作者工具仓库](https://github.com/MinhThanghus/drydock-eval)，本期读README但未运行；正文§2/4–6/9.9/10/13–14、表30。隔离执行、八类请求/模板检查、按仓库聚类比较是三种证据；200隔离测试针对作者部署树，公开替换标识副本未重跑容器，内核逃逸排除。231题×5臂×4次为4620实验任务运行，扩展可用性另列4636结果行，不能把所有行都算有效任务。三个确认各72/128/128题，每题4次，注册门槛/统计条件未满足则“未确认”，不证明无效；第三候选+4.10点而单侧p=0.0405未过0.025。第三次重复使用128题H，构建时已知第二次结果且读过部分机械轨迹，后两次仅注册条件1–4，不能统一称三次完全独立/完整五条件确认。样本筛选、缺失旧运行、不同机器/负载和未公开Agent包/提示/适配器保留；工具代码不等完整实验臂可重建。原始附件有运行级结果入口，未下载重算全9660行、也未审计文件哈希链，作者报告与本库复现区分。

### 暂缓与旧版本

- **Time and Space / 2611.16492v1**：Haitao Cheng、Jerry Hu、Longdong Mao、Dong Huang、Dongming Li、Lijuan Zhang、Mengting Zhang；首交11-12 09:01:06 UTC。读§4状态/不变量、§5相关算子段、§7实现及§9–11。事件/有效/摄入时间、来源片段、歧义与撤回有教学价值；341文档等是检索存储测量，分析层未实现；证据覆盖/时间正确性/冲突打扰是待执行协议，无用户研究。不作为已验证全流程记忆方法收录，未确认代码。
- **Architecture Cost-Success / 2611.12953v1**：Subhrangshu Nandi、Hitesh Arora、Yunfei Bai、Udita Patel、Chirag Shah、Hannah Kwon、Wei Zhang、Weian Chen、Chloe Ruoqi Li、Alberto Sconfienza、Ayush Goyal、Yasmine Lee、Ming Xiong、Prathap Ramachandra；首交11-07 05:12:41 UTC，较早漏项。读方法、主要比较、评价可靠性及局限，另下载[v1 PDF](https://arxiv.org/pdf/2611.12953v1)提取核对：§3/表2以13 SOP/2124题与75.6/67.4汇总，结论/局限写12 SOP与74.4/65.6，费用倍数也不一致；不是仅HTML数学转换差异。§4.7称编排多字段契约修复仍未验证。暂缓入库与采用数值；单模型、mock工具、单轨迹和一次实现本就限制泛化。未确认本工作专属代码。
- Actor/Judge/Teacher（Haochen Liu等10人，11-12 17:42:46）、CapLite（Zimo Xu/Wenzhuo Liu/Hideki Nakayama，11-12 17:07:22）、LiveGeo（Pengcheng Zhou等9人，11-12 18:45:58）、PolicySniff（Weimin Fu等10人，11-12 01:42:11）均只读原始记录/摘要，核对作者/版本；不引用其数值、保证或结论进入导读。研究问题及待查协议见[候选日志](candidate-log.md)。ChainSWE v2只读原始记录与CoReMem引用；Qirui Jin等15人，07-01首交、09-01修订，未完成原基准构造/评分核验。
- Meta²仍v1、ToolSpace仍v1、Harness the Memory仍v2（11-04），StateGraph/Reglos仍v1；仅重开元数据，不刷新原CSV日期或把旧全文核验算本周。未扫描89篇全部版本。

### 官方资料与来源路径

2026-11-16重开所引MCP[工具规范](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)错误处理/安全段与[安全实践](https://modelcontextprotocol.io/docs/2025-11-25/tutorials/security/security_best_practices)混淆代理/令牌透传段。保留协议错误与isError区别，权限由服务器/执行环境落实；仅刷新双语README该段访问核对日期，未做历史差异比较或最新版协议全面审计。标在URL上的版本不是固定内容哈希。Codex两架构页仍沿用11-02，其余产品资料未重开，不改产品业务或权限。

只读核对独立网站同步脚本仍读取CSV与阅读路线/Harness/RSI/精选；本期纯函数解析/MDX编译检查与实际同步分开。GitHub网站仓库main的来源清单记录b9c42ee、2026-11-10、89篇；本地网站来源清单仍为5ff34a4/86篇，已过时，不能据本地快照推生产状态。本期未运行同步、写入网站或部署。

## 2026-11-23 来源与协议核验

核验日期2026-11-23；日期按arXiv UTC历史，收录预印本不代表正式发表或独立复现。以下全文阅读指研究方法、主要实验和局限，不声称审计全部附录代码或复现全部数据。范围见[本周报告](weekly-reviews/2026-11-23.md)，候选去重与暂缓见[候选日志](candidate-log.md#2026-11-23-周次候选与复查)。

### 新增与修订

- **Intent Contracts / 2611.24025v1**：Ziyuan Wang、Genliang Zhu、Xiaobo Chen、Chu Wang；首交2026-11-18 08:14:22 UTC。读[全文](https://arxiv.org/html/2611.24025v1)§2机制、§3设计、结果与限制。规划器无直接工具，契约包含目标、用户原句与范围；校验代码后受信模型写一次调用。受信仅是遵循用户的假设，不是正确性保证；其视野不含环境/工具输出，歧义实体选择仍由规划器影响。范围检查不能覆盖任意shell写入，实验关闭出站命令检查。AmPermBench四类取三类、96提示来自16模板，每条件单次；另10单文件和8多文件任务各三次。原96提示契约与盲审均10次未授权，补清歧义环境后状态变更运行中错误目标占40–49%，不能推成安全改善；27/30对16/30是特定捆绑任务完成比较。单模板相关、未校正多比较、置信区间/配对检验仅描述；服务中断运行丢弃重跑另记，非静默成功筛选。原文关联[作者代码](https://github.com/zwang-devv/intent-contracts)，README标题/运行记录相符，未执行，未固定发布版本。
- **Safe Personal RSI / 2611.23651v1**：Jiapeng Pei、Yuhang Yao、Sitan Liu、Hanxin Chen、Hao Li、Guogeng Li、Jiapei Liu、Ruijie Chen、Hongshan Lin、Yang Mo、Tianyu Shi、Shangding Gu；首交11-18 00:15:38 UTC。读[全文](https://arxiv.org/html/2611.23651v1)更新对象、诊断/修复、实验设计、确认结果、运行时探针与讨论。权重/运行时/工具固定，两个预设风险编辑，至多两次修复，经验门槛是风险≤0.1且不劣于父版、效用点估计通过，不是统计安全保证。29例中16开发（15攻击+1授权控制）、13循环外攻击已用于基准开发；三模型/两轮控制接收，确认145运行=140攻击+5控制；修复87=84+3，安全完成分母87。20/21拒收是重复更新尝试，模板修复未获确认；Luna一个修复与宽泛手写授权规则同样表现，不能由此声称自动规则发现优于强静态。Qwen迁移比较用更强攻击及较窄凭据规则，不是跨模型同条件优势。搜索/修复费未计入每任务效用，仅一个授权控制限制误拒识别。草稿模式/模拟外部服务，无真实发送或交易。单条行程删除后来源/会话保留，11分钟真实空闲后再提取；独立主体级遗忘路径未测。OAuth本地分发检查缺口仅所测快照，模拟提供者403阻止写入；不是当前产品漏洞或修复验证。未确认本工作专属作者代码，CSV留空。
- **How Much Should an Agent Remember? / 2611.26361v1**：K. R. Jayaram、Vatche Isahagian、Aswath Vaithinathan Aravindan、Vinod Muthusamy、Punleuk Oum、Gaodan Fang、Michal Ulewicz、Gegi Thomas、Evelyn Duesterwald；首交11-19 16:29:16 UTC。读[全文](https://arxiv.org/html/2611.26361v1)流水线、AppWorld协议、工程教训、CUGA和生产案例。成功/失败轨迹都提炼，源任务聚类内合并，累计支持数与未覆盖条目保留；阈值选取不是删除，出现次数不是正确性或新鲜度。AppWorld test_normal168题，指定比较test_challenge417题，8基线/6记忆模型；训练/开发均用于挖掘，无独立配置选择集，配置比较发生在test_normal，主表有最佳配置选择且同时列预先固定的全量条件。多数单次、部分两次，不能当独立确认的剂量定律。CUGA早期50题无效试验发现写入钩子未调用，不能当有记忆负结果；修复后GPT-4.1/两个基准各三次，retail40测试/74训练，约两题差不能确认效应大小。GLM两次/臂有增益但token多36%，不写成更快。不同ACE框架基线不同，只比较各自增量。产品收据输入不同，是定性案例。原文关联[altk-evolve](https://github.com/AgentToolkit/altk-evolve)，工具库不等于完整冻结实验；作者自报IAAI 2027 Oral尚未核对正式会议录，不登记为已核实接收。
- **Agent Meltdowns / 2605.19149v2**：Rishi Jha、Harold Triedman、Arkaprabha Bhattacharya、Vitaly Shmatikov；首交05-18 22:03:38 UTC，v2修订11-18 22:34:53 UTC。本周较早补收，读[v2](https://arxiv.org/html/2605.19149v2)§3–4故障与测量、§5结果、§6讨论/限制；未比v1/v2，不归因哪些结果本周新增。LD_PRELOAD/MITMProxy在Docker注入七类故障，四主Harness八模型，另Claude Code有限试验。汇总1297/2000故障运行含计划/尝试/执行不同生命周期，不是成功实施危害的分母。主要LLM分类有人工60例审查、260行为核对及150轨迹跨模型检查，不能消除标签误差；406成功无故障轨迹的低误报检查不代表所有无故障运行。部分有广权限/passwordless sudo，非产品默认；模型预算不齐，轨迹长度相关不构成因果。原文关联[作者任务包](https://github.com/htried/meltdowns)，未运行或确认完整冻结实验镜像。
- **H2E / 2611.16246v3**：Jinze Tao、Yuxiao Han、Kangkang Dong、Yancong Wei、Xiaojun Zhu、Bokui Chen、Houde Liu；首交11-12 03:42:58 UTC，v2 11-16 14:35:40、v3 11-17 07:52:30 UTC。对照[v1](https://arxiv.org/html/2611.16246v1)与[v3](https://arxiv.org/html/2611.16246v3)机制、实验与附录有关协议；arXiv注明v2新增NavRAG/恢复，未隔离v2→v3差异。第二阶段从首轮执行失败的216状态取648次尝试，保留435成功恢复会话，与首轮/DART/R2R数据混合再训；不能把附录另有可用步统计与648尝试混为同一分母。REVERIE3189题/10场景、NavRAG6932题；特定偏航恢复定义以至少2米等条件筛选，不是全部失败。100题/26场景教师比较使用另一个63会话蒸馏设置，非主2395+435配方直接对比。861题验证子集参与LoRA配置选择，跨方法输入/样本不同；仍单VLA/规划器、仿真监督，不能推真机/GUI。代码/适配器/会话承诺接收后发布，未核验仓库，留空。CSV只改机制、实验、结论、局限、核验日期、来源状态六项，其余原字段保留。

### 暂缓与元数据级复查

OpenKAGE（Wenhao Yuan、Longhui Yuan、Zexi Jia、Ningzhe Shi、Jingwei Li、Shipeng Cen、Pengcheng Luo、Jie Zhou、Jinchao Zhang，2611.24302v1，11-18 12:11:56 UTC）与Context as a Resource（Xufei Tian、Han Hu、Wenli Du，2611.26346v1，11-19 16:19:56 UTC）只完成原始记录/摘要；虽下载HTML，不代表已阅读方法。后者所链接dsh-superagent-prototype不确认为ClonAct作者实现。AgentAbstain（Xun Liu、Yi Evie Zhang、Vira Kasprova、Parisa Rabbani、Pardis Sadat Zahraei、Tianyu Zhang、Ali Ebrahimpour-Boroojeny、Varun Chandrasekaran，2607.10059，07-11首交、11-18 v2）也仅记录/摘要，不采用其性能或抗污染宣传；全文协议待核验。三者去留理由见候选表。

CoReMem与drydock仍v1，StateGraph与Reglos仍v1，本期仅原始记录元数据复查，不刷新其旧全文核验日期，不表示原有协议缺口已补齐。旧Architecture Cost-Success的12/13 SOP与汇总冲突未重核，维持暂缓；其他历史候选也未全部追踪，不称本周领域完整覆盖。

### 官方接口与独立网站来源

重开MCP[2025-11-25工具规范](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)错误/安全段：工具执行错误、协议错误与不可信注解分别处理；未完整复审最新规范，未刷新所有官方资料日期。Codex两架构页沿用11-02，其余日期不变。

只读检查独立网站同步脚本：来源是data/papers.csv及docs下reading-path/harness/rsi/monthly-picks四页，README/index不是该五文件流水线直接输入。网站仓库main来源清单本期读取为1af5f68dab65fe06be0eb9e6565ef1669a776c80、2026-11-16、92条；这纠正上周尚未同步的历史状态，但清单不是浏览器生产上线验证。本期只做内存转换/编译，不运行同步、不写网站、不部署；96条仍为本地候选。

## 2026-11-30 周审查

实际核验 2026-12-01。以下含作者报告与本库的阅读判断，未在本库运行实验。

- **[AGL-SKILL v1](https://arxiv.org/html/2611.31794v1)**：Ryan Tsui、Yuge Zhang、Yuqing Yang。11-24 01:46:48 UTC 首交。读 §3–5、表2–5。目标开局 gpt-5.4-mini，优化端使用三个 Harness，Claude Code 的模型与另外两组不同。五个训练/留出分母分别为 120/280、3553/134、50/172、400/1400、35/125；优化器可选择训练子集与目标推理努力。每条件至多三次，观察到优化技能、两阶段、子 Agent、worktree 缺乏一致优势。ALFWorld 转成确定性程序，LiveMath 部分结果与选择结构相关。表中 SkillOpt 数字引自他文；代码正文所列 Agent Lightning 是上游项目，未确认本实验独立仓库。
- **[HoMe v1](https://arxiv.org/html/2611.34624v1)**：Yifei Xu、Li Yu、Zhaoyang Liu、Ce Wang、Sen Huang、Yanyan Shen、Yun Lin、Linpeng Huang、Hong Mei。11-25 16:11:53 UTC 首交。读 §3–4、附录 A.3–4。固定 ReMe runtime，演化插件，记录会话快照；只有确认构建代码、配置、提示等价后才有概率复用。LongMemEval-S 500 单问案例均分；BEAM 20 个 100K 训练历史、35 个 1M 测试历史，每历史20问。六次正式候选评估前有全量基线。BEAM 两次搜索提供重复证据，论文配对 bootstrap 抽查询，同历史内相关性仍需考虑。报告查询原始 token，未扣除缓存费用。SimpleMem/A-MEM 用测试集调参，跨系统横比分开读。原文直接关联 [ReMe 的 HoMe 配置](https://github.com/agentscope-ai/ReMe/blob/main/benchmark/longmemeval/config_home.yaml)，确认此链接是划分配置，完整搜索环境未复跑。
- **[SIM v2](https://arxiv.org/pdf/2611.18856v2)**：Xin Yu、Fei Xia、Jiaqi Pan、Youbao Tang、Chengzhi Liu、Adams Yu、Sicong Jiang、Yanfei Chen、Lingzhou Xue、Ting Yu。11-13 19:08:56 UTC 首交，11-29 17:52:07 UTC 修订（核对版本化 PDF 与提交历史，通用摘要缓存有时仍返回 v1）。对读 v1 方法与 v2 的 §3–4.4、表3及局限，主要配对结论相同；未做逐页修订差分。演化集控制提案、筛选和停止，留出反馈隔离。每题五次执行与独立搜索分别计数；独立样本为10个源运行，平均配对差 2.36 点、95% CI 1.05–3.68。无匹配的专属代码确认，所引仓库不能替代。
- **[RAG in a Trenchcoat v1](https://arxiv.org/html/2611.22179v1)**：Jingyu Liu、Zongze Li、Zach Xu、Zhanhui Zhou、Tahseen Rabbani、Dawn Song、Ce Zhang。11-17 04:16:34 UTC 首交。读 §2–4、6 和评分附录。三套标准记忆问答的已报道比较预算并未统一；五类合成探针固定读者/嵌入/评委，原集每类20例；主表单次，附录部分复跑，延迟探针未纳入稳健性复验。规则探针做文本泄漏审查，合成来源和阅卷仍可能有偏差。作者用同一检索结果改变呈现，表4和主表是不同运行；评分分母排除不适用项，不能只看比例。官方代码由正文 [仓库](https://github.com/Jingyu6/rag-in-a-trenchcoat) 与仓库自述互证。作者标注 NeurIPS 2026 Main，检索未独立定位会议录。
- **[H2E v4](https://arxiv.org/html/2611.16246v4)**：Jinze Tao、Yuxiao Han、Kangkang Dong、Yancong Wei、Xiaojun Zhu、Bokui Chen、Houde Liu。11-22 07:36:36 UTC v4。对照 v3 正文和 v4 附录 A，新增 Uni-NaVid 串行离散动作、到达位姿重渲染、筛掉转换失败，测 3189 REVERIE-CE 题，SR 21.6%→30.9%，恢复分母为偏航子集，27.1%→30.4%。不能把该附录当成两模型均测两个导航基准。代码仍未独立核验。
- **[Safe Personal RSI v2](https://arxiv.org/html/2611.23651v2)**：11-20 修订。对照 v1/v2 正文文本，标题保留，首页改团队署名并加附录 K。arXiv 元数据作者顺序为 Jiapeng Pei、Yuhang Yao、Sitan Liu、Hanxin Chen、Hao Li、Guogeng Li、Jiapei Liu、Ruijie Chen、Hongshan Lin、Shangding Gu、Yang Mo、Tianyu Shi。核心实验协议和结果未见改变，旧指标不重写；未确认新的专属代码，保持空值。
- **官方接口**：重开 [MCP 2025-11-25 工具规范](https://modelcontextprotocol.io/specification/2025-11-25/server/tools#error-handling)，工具执行错误以结果的 isError 表示，协议失败用协议错误。此区分支持 Harness 已有分层，保留旧文。未核对新版协议全量变化或重新检查其他产品接口。
