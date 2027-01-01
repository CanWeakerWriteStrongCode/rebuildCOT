# rebuildCOT

rebuildCOT 帮助对话中的 AI 做两件事：把用户还没说清楚的需求聊出来，把验证过的做法沉淀成下一次能直接复用的「场景卡」。方法论和执行细节的唯一出处是 [SKILL.md](skills/rebuild-cot/SKILL.md)；本文件只做导航和快速上手，不复述那套方法，避免两处描述走样。

## 这是什么

- **闲聊时**：把模糊的诉求（例如「最近会太多了」）拓展成几个可检验的方向，让用户自己认出真正在意哪个。
- **任务明确时**：补上字面请求之外、会影响交付的目标、约束、取舍，直接体现在交付物里，不先铺垫一段方法论。
- **沉淀**：验证过、可迁移的判断规则，经用户确认后写成结构化的「场景卡」（YAML）。卡里存的是这个场景的判断方向——往哪儿发散、往哪儿收敛——不是流程；下次匹配同类任务时自动套用。临时要求和一次性业务事实只用于当次，不进卡。

具体怎么做、何时追问、怎么编排判断规则，见 [SKILL.md](skills/rebuild-cot/SKILL.md)。

## 文件结构

| 文件 | 职责 |
| --- | --- |
| [SKILL.md](skills/rebuild-cot/SKILL.md) | 入口：闲聊与明确任务中如何拓展理解，执行时如何提炼判断规则，以及如何试跑、修订、复用场景卡。 |
| [场景卡约定](skills/rebuild-cot/references/scene-card.md) | 卡片字段、[存储与命名](skills/rebuild-cot/references/scene-card.md#storage)、定版与复用规则；[方向性写法](skills/rebuild-cot/references/scene-card.md#writing-rules) 规定按方向写卡，不凑条数。 |
| [业务周报样例](skills/rebuild-cot/references/scenes/business-weekly.yaml) | 用 `verify` 模式编成的草稿卡，仅供明确试跑，不参与自动匹配。 |
| [转发型卡示例](skills/rebuild-cot/references/scenes/explain-topic.yaml) | 转发到外部方法论的草稿卡，示范如何声明转发范围和追问权归属。 |
| [子场景写法示例](skills/rebuild-cot/references/子场景/rebuildCOT/async-code-handoff.md) | 转发后按具体意图生成的内部子场景示例；只是包内写法参考，不自动参与路由。 |

## 安装

### 从 Git 安装

发布到 GitHub 后，把 `YOUR_ORG` 换成实际账号或组织名。需要 Node.js 和 npm（含 `npx`）。

```bash
# 查看可安装的 Skill
npx skills add https://github.com/YOUR_ORG/rebuildCOT --list

# 安装到 Codex
npx skills add https://github.com/YOUR_ORG/rebuildCOT --skill rebuild-cot -a codex
```

`skills/rebuild-cot/` 是完整安装包：入口、参考资料和示例卡都在包内。周报示例仍是草稿，只在明确试跑时使用；团队自己的场景卡可由宿主另行提供，不必随包发布。

### 手动让其他 AI 读取

让 AI 读取 [SKILL.md](skills/rebuild-cot/SKILL.md)，再按需加载包内参考资料。没有本地文件访问权限时，可上传所需文件。本项目不依赖 `.agents` 自动发现。

## 两种入口，各看一个例子

- **从闲聊发现需求**：「最近会太多了。」AI 用「会开太久」和「会后没人跟进」两个假设情境检验问题出在哪；用户发现自己更在意后者，接着说「帮我设计一个会后跟进模板」，AI 再按这个目标交付。
- **带着明确需求来**：「根据这些纪要和工单，给老板写周报。」AI 不先讲周报写法：材料里有待拍板的预算，就在简报里写清要决定什么、缺哪些依据；纪要和工单说法不一致就并列来源。用户之后说「以后把待决策放最前面」，AI 先改本次周报，再把这条要求转成可试跑的卡片规则。

## 试一下场景卡

1. **编卡**：「以后写周报只报交付、风险和待决策；工单与纪要不一致时并列来源。这套做法帮我编个场景。」
2. **试跑**：「试跑这张草稿。纪要说 A 已上线，工单说 A 尚未上线；预算要负责人拍板。」检查是否保留两种说法和来源，而不是替用户定结论。
3. **自动复用**：确认定版并让宿主能够读取后，直接说「根据这些纪要和工单，帮我给老板整理这周的进展、风险和需要拍板的事。」有适用的定版卡就自动用；也可以点名版本，或说「这次不用卡」。当前示例仍是草稿，只能明确试跑。
4. **用反馈改卡**：「以后每条风险都写下一步和跟进人，缺了就标待确认。」AI 先改这次周报，再起草卡片修订；确认定版前，原定版继续用于自动匹配。

自动匹配需要宿主先加载这个 Skill，并能读取候选定版卡；卡片在库里如何命名、修订版本如何落盘，见[卡片存储与命名](skills/rebuild-cot/references/scene-card.md#storage)。项目尚未实现网页宿主、卡片存储检索或独立路由服务。
