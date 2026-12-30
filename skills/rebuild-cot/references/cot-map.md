# CoT Map · v0.1

为场景卡编排精选的研究索引，不是综述或性能排行榜。「原研究」只概括论文做了什么、在什么任务上观察到什么；「项目用法」是 rebuildCOT 的迁移建议，尚未在本项目的对话或业务数据上验证。这里既有 CoT 提示，也有解码、搜索、工具交互和可靠性研究；它们不是同一层的「模型开关」。

## 编排决策：先看失败会发生在哪

1. 先写清交付物、可用输入和最可能的失败。简单任务直接做，不需要模式标签。卡片不以领域名称选模式：同是财务或产品，算一个数、做一份简报和探索多套方案，用法不一样。
2. 从表里选能解决该失败的最轻模式。只有两个模式分别解决不同失败时才组合。把它们改写成 `inputs`、`steps`、`rules` 或 `output` 中可观察、可验收的动作，而不是把论文名当指令。
3. 遇到工具、证据、判据或预算不足，删去做不到的步骤，或写明降级结果。样例选用的模式用 `pattern_refs` 留痕即可，字段含义和与已定版卡的关系见[场景卡约定](scene-card.md)。

## 模式索引：如何借用

| 模式 ID | 适用信号 | 项目用法与退出条件 |
| --- | --- | --- |
| `example-guided` | 用户的好坏标准难以用一句话说清，但有清晰范例。 | 给一个脱敏范例；如反差有帮助，再给一个不合格范例并点明差别。范例用于说明可见做法或交付效果，不要求复述思考轨迹。标准已明确时省略。参见 [R1](#research-papers)，[R2](#research-papers) 是不同的提示基线。 |
| `decompose` | 子任务有真实依赖；后面的判断必须等前面的结果。 | 写出关键依赖及各步产物，例如先统一统计口径，再汇总，最后算变化。上游信息缺失时只停住受影响的部分。若只是三个输出栏目，不必称作分解。参见 [R3](#research-papers)。 |
| `sample-and-aggregate` | 有多个候选解法，最终答案可以按明确规则归为同一答案。 | 仅在宿主支持多次生成且成本可接受时使用；写明候选上限、等价规则和不一致时的处理。多数票不是独立证据，不能拿来裁决业务材料冲突。参见 [R4](#research-papers)。 |
| `branch-and-search` | 早期决定会排除后续选项，而且可以评价中间方案。 | 写明如何扩展、筛掉或回退，以及搜索上限；若只是比较已有的两三个方案，直接用约束对比，不叫树搜索。没有执行器时不得声称执行了 ToT。参见 [R5](#research-papers)。 |
| `act-and-observe` | 下一步取决于查到的数据，而答案不能仅凭现有材料得出。 | 规定允许读取的来源、读取结果怎样改变下一步、何时停止。无工具或权限则报告缺口；场景卡不授权额外操作。参见 [R6](#research-papers)。 |
| `verify` | 交付物的关键主张可与独立材料、原始记录、计算或测试对照。 | 将起草和核验区分开；从原始材料检查高影响主张，标记矛盾与缺证，再修订输出。仅换个问法让模型重答，不叫独立取证。参见 [R7](#research-papers)、[R8](#research-papers)。 |

**不作为模式的两条约束：** 额外推理预算只有在需要且可负担时才分配，不能把更长回复当成收益（[R9](#research-papers)）；解释文本不保证忠实反映模型如何得出答案，验收看来源、规则和结果，不看解释写得多像思考（[R10](#research-papers)、[R11](#research-papers)）。

## 项目里的两种用法

- **网页短聊**：用户说「最近会太多了」，可以先提炼判断：「会议值不值，要看它省掉了多少后续协调。」再用假设反差落地：「有的会十分钟就避免三天扯皮，有的会一小时只定了下次会。」如果这已回应用户，就收住；如果话题里有尚未对齐的分歧，可以再推一步：有些会的价值是及时暴露分歧，不一定要当场拍板。短聊不自动触发搜资料、长答或编卡。
- **业务周报**：「读完材料写三段」本身足够简单；真正的失败是把分歧写成已确认事实。所以 [示例周报卡](scenes/business-weekly.yaml) 借 `verify`：关键状态找回原文，冲突就并列来源。它不需要树搜索，也不让多个回答投票决定事实。这是对 CoVe 思路的项目改编，不是原论文算法的复现。

<a id="research-papers"></a>
## 原始研究与证据边界

| 编号 | 原论文 | 研究范围与局限 |
| --- | --- | --- |
| R1 | Wei 等，NeurIPS 2022，[Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2022/hash/9d5609613524ecf4f15af0f7b31abca4-Abstract.html) | 用带中间推解的少样本示例提示模型；在论文评测的算术、常识和符号任务上观察到收益。不能据此推断每种模型和任务都需要显式推解。 |
| R2 | Kojima 等，NeurIPS 2022，[Large Language Models are Zero-Shot Reasoners](https://proceedings.neurips.cc/paper/2022/hash/8bb0d291acd4acf06ef112099c16f326-Abstract-Conference.html) | 无人工示例，通过通用提示触发分步生成，并提取答案；展示了当时模型在若干推理基准上的提升。不是默认让对话回答变长的理由。 |
| R3 | Zhou 等，ICLR 2023，[Least-to-Most Prompting Enables Complex Reasoning in Large Language Models](https://arxiv.org/abs/2205.10625) | 先拆成较简单的子问题，再顺序解决并利用前面的答案；评测包含组合泛化、符号和数学任务。拆错或上游答案错了，后续仍可能受影响。 |
| R4 | Wang 等，ICLR 2023，[Self-Consistency Improves Chain of Thought Reasoning in Language Models](https://arxiv.org/abs/2203.11171) | 采样多个推解后按最终答案聚合；论文在算术与常识基准验证。不等于给同一问题生成几次就能保证事实正确。 |
| R5 | Yao 等，NeurIPS 2023，[Tree of Thoughts: Deliberate Problem Solving with Large Language Models](https://proceedings.neurips.cc/paper/2023/hash/271db9922b8d1f4dd7aaef84ed5ac703-Abstract.html) | 搜索和评估中间状态，可以前瞻或回退；实验包括 24 点、创意写作和迷你填字。不是对任意开放业务问题的收益保证。 |
| R6 | Yao 等，ICLR 2023，[ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) | 交替生成任务规划与外部动作并利用观察；评测包括问答、事实核查和交互环境。原论文不决定业务系统的数据权限或工具授权。 |
| R7 | Dhuliawala 等，Findings of ACL 2024，[Chain-of-Verification Reduces Hallucination in Large Language Models](https://aclanthology.org/2024.findings-acl.212/) | 起草后生成核验问题、分开回答，再修订；在列表问答、闭卷问答和长文生成等评测中减少幻觉。原法的分开回答不等于引入独立证据；本项目有原始记录时优先用它。 |
| R8 | Huang 等，ICLR 2024，[Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798) | 在作者研究的推理设置中，缺少外部反馈的自我纠错不稳定、有时退步。不是对所有模型或所有自修订方法的否定。 |
| R9 | Snell 等，ICLR 2025，[Scaling LLM Test-Time Compute Optimally Can be More Effective than Scaling Parameters for Reasoning](https://proceedings.iclr.cc/paper_files/paper/2025/hash/1b623663fd9b874366f3ce019fdfdd44-Abstract-Conference.html) | 在数学推理实验中研究验证器搜索和应答修订，收益随题目难度和策略而变。不能把该结果或预算直接移植到网页闲聊。 |
| R10 | Turpin 等，NeurIPS 2023，[Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting](https://proceedings.neurips.cc/paper_files/paper/2023/hash/ed3fea9033a80fea1376299fa7863f4a-Abstract-Conference.html) | 对提示中的偏置信号做干预；模型决策可受影响却不在解释中提及。流畅解释不能代替可核对依据。 |
| R11 | Chen 等，2025，[Reasoning Models Don't Always Say What They Think](https://arxiv.org/abs/2505.05410)（arXiv 版本） | 在所测推理模型和带提示线索的任务中，有些被利用的提示没反映在生成的推理文本里。结果不代表所有真实任务。 |

## 什么时候才把一种模式设为默认

先保留「直接做」作为对照，在同一批场景材料上比较有卡和无卡：看关键事实错误、未标出的来源冲突、不必要的追问，以及延迟或调用次数。不因论文结果直接改默认项；先看它在自己的任务里解决了什么、增加了什么成本。
