# Kiro RPG 系统设计专家

[English](README.md) | [繁體中文](README_ZH.md) | [简体中文](README_CN.md) | [日本語](README_JP.md) | [한국어](README_KR.md)

> **语言可用性说明**：README 提供 5 种语言。steering 文件（领域知识）以繁体中文撰写，但**每一份文件开头都有 English Summary 区段**，因此你不必阅读中文正文也能判断该读哪一份，并取得关键结论。Power 本身会以你使用的语言回应。若遇到语言障碍，请开 issue。

把你的 IDE 变成 **RPG/ARPG 系统数值顾问**。本 Power 涵盖属性与等级曲线、伤害公式、skill tree、掉落表与稀有度、状态效果叠加、职业与队伍分工、任务 gating，以及最关键的——**交给模拟器验证这一切所需的量化规格**。

内含 **11 份领域知识文件（3,300+ 行）**、**21 份 JSON 数值模板**、**9 个顾问工作流程**。每个数字都附上产生它的公式、可在前提改变时自行重算的反推路径，以及显式的信心等级。

## 这是顾问，不是加速器

这个差别会实际改变你得到的答案：

| 你问 | 加速器回答 | 本 Power 回答 |
|---|---|---|
| “伤害公式该用哪个？” | `dmg = atk - def` | 先问：你的 level cap 是多少？`atk`／`def` 怎么成长？减法公式只有在 `def/atk` 固定时才是尺度不变的。否则防御的杠杆会在你的等级区间内相差约 46 倍——前期防御是你唯一有用的属性，后期防御近乎废属性。 |
| “legendary 掉率设多少？” | 0.1% | 这里给的是期望值**以及 P90/P99**。不管你选什么 `p`，约 10% 的玩家要花 2.3 倍期望时间、约 5% 要花 3 倍。请对着 P90 玩家 authoring 难度，而不是对着平均值。 |
| “我这棵 skill tree 好不好？” | 看起来很丰富！ | 扣掉必选节点后你的决策空间：40 选 20、其中 8 个 mandatory，从 137.8 billion 降到 226 million 种 build——**小 610 倍**——而玩家仍然要为它们付 8 点。 |
| 成功的样子 | 数值表填满了 | 你知道这组数字依赖哪些假设、哪个参数是知识边界、以及它会在哪里崩掉 |

**三条不可妥协的原则：**

1. **每个数字都要附上它在闭环中的位置与反推路径。** 正确性不来自“某款游戏也是这么做的”，而来自“这组值能反推回目标游玩时长与目标击杀次数”。
2. **期望值不是玩家体验，分布才是。** 掉落、暴击与状态命中都是随机过程，而玩家抱怨的是尾部。
3. **信心等级显式标注。** `HIGH`（可推导的数学，你可以自己重算并推翻它）、`MEDIUM`（设计惯例，附上理由）、`UNVERIFIED`（来自训练数据的行业印象——**必须**用你自己的遥测数据校准）。

## 核心概念

全文使用的术语。你不需要一开始就全部掌握。

- **闭环**——`属性 → 伤害 → 击杀时间 → 掉率 → 装备成长 → 属性`。这是一个正反馈环。没有随机装备掉落的游戏没有这个环，其数值容错高一个量级。
- **TTK**（Time To Kill）——击杀目标要多久。它的下界 `N ≥ HP/atk` 与公式无关：防御只能把它往上推。
- **EHP**（Effective HP）——经减伤折算后的 HP。它的*形状*因公式而异：减法是超线性、ratio 是**线性**、乘算是**指数**。
- **尺度不变性**——TTK 不随等级上升而漂移的条件。每一类公式家族都恰好有一个。
- **trap option／mandatory node**——没人该选的 skill 节点／所有人都必须选的节点。两者都可量化，而且两者都是 bug。
- **pity**——失败 K 次后保证掉落。它的期望值代价恰好等于它切掉的那段尾部概率，所以几乎是免费的。
- **coupon collector**——收集 `m` 件不同物品需要 `(m/p)·H_m` 次击杀，而不是 `m/p`。20 件物品时会低估 3.6 倍。
- **Little's law**——并发的状态层数是 `λ·T`（施加速率 × 持续时间）。这是一个*推导量*，不是你设定的值。
- **`HIGH`／`MEDIUM`／`UNVERIFIED`**——本 Power 为每个数字附上的信心标签。

## 功能

- **闭环误差分析**——量化 10% 的 authoring 误差如何在 10 个装备阶后放大成 2.59 倍，以及为什么即使每一段看起来都是线性的，战力随时间的成长仍是指数的
- **三类伤害公式家族**——完整的代数行为、极值与崩坏条件、尺度不变性条件，以及反推到目标击杀次数
- **属性与曲线设计**——衍生属性图必须是 DAG、等级／XP 曲线的闭式解、游玩时长反推、暴击定价、数值类型的精度上限
- **skill tree 健康度**——可推导的 trap 阈值 `θ`、mandatory node 检测、真实决策空间计算、respec 政策的影响
- **掉落与稀有度**——期望获取时间、长尾与掉率无关、嵌套表的除法陷阱、pity 的代价、套装收集的低估
- **状态效果**——六种叠加规则及其数值后果、用 Little's law 推导并发层数、DoT 阶梯函数、snapshot 漏洞、CC 递减上界
- **职业与队伍**——可计算的匹配闲置率、单一最优职业检测、为什么内容组成*就是*平衡权重、多人 `1/N²` 难度衰减
- **任务与进度**——rusher 与 completionist 等级差推导、五类 gating 失效模式、进度 DAG 可达性检查、夹取（clamping）
- **验证交接**——8 个模拟场景及可机械判定的通过标准、来源层级，以及一份标注日期的会过期断言清单
- **21 份 JSON 模板**——上述每个系统的起点，每个字段都带有指向其推导处的 `steering_ref` 与 `calibration_required` 清单

## 架构

本 Power 是 **Knowledge Base 型态**：纯知识，无 MCP server，无外部依赖。

```
用户（自然语言）
    → AI 层：理解意图、检查前提、选择要读哪份 steering
        → 本 Power ＝ 领域知识层
             POWER.md · 11 份 steering 文件 · 21 份数值模板
            → balance-tester：实际执行模拟
```

| 层 | 负责 | 不负责 |
|---|---|---|
| AI 层 | 意图、前提厘清、把知识套用到你的具体数字上 | 记住领域知识（会过时，所以放在这里） |
| 本 Power | 公式、极值、反推路径、阈值、模拟规格、信心等级 | 执行模拟、引擎实现、体验判断 |
| `balance-tester` | 撰写与执行模拟脚本、报告统计量 | 决定测什么、什么算通过（那在 `verification-policy.md`） |

**为什么知识放在 Power 里而不是 agent prompt 里**：手抄进 prompt 的领域知识会过时，而且无法独立更新。上游项目的 `unity-team` 在它的 prompt 里累积了 **7 处实际不存在的 API 引用**。所以不要把这些内容复制回 agent prompt——agent 需要时会来读。

## 前置需求

- [Kiro IDE](https://kiro.dev/docs/getting-started/installation)

就这些。不需要 MCP server、不需要 Node.js、不需要游戏引擎。产出是可移植的公式与参数表，不是绑定引擎的资源。

## 安装

Kiro → Powers 面板（左侧栏）→ `+` → **Add Custom Power** → 选择本项目的根目录（或填入 repo URL）。

安装后，确认 `~/.kiro/powers/installed/kiro-rpg-systems-expert/` 下有 `POWER.md`、`steering/` 与 `templates/`。

### 安装 Steering-First hook（推荐）

本 Power 的正确性依赖于回答前先读对应的 steering 文件。hook 把这件事从自律变成强制：

```bash
mkdir -p .kiro/hooks
cp hooks/rpg-steering-first.json .kiro/hooks/
```

hook 的触发时机是 `UserPromptSubmit`，动作是 `agent`——它把一段静态 prompt 追加到 context。它**不执行任何命令、不读取任何文件、不发起任何网络请求**。详见 [`hooks/README.md`](hooks/README.md)。

> ⚠️ **hook 在 subagent 内不会触发。** 如果你通过 subagent 调用本 Power（上游的多 agent 流水线就是这样做的），Steering-First 只能依靠 `POWER.md` 里的行为规则。这也是为什么同一条规则写在两个地方——不要因为装了其中一个就把另一个删掉。

### 语言

本 Power 会以你使用的语言回应，无法判断时默认繁体中文。要固定语言，请在你的项目中创建 `.kiro/steering/language-override.md`：

```markdown
---
inclusion: auto
---
# Language Override
- Respond in English for all interactions.
```

### 验证是否生效

问一个应该触发前提检查、而不是立刻给出数字的问题：

```
我在做一款 ARPG。我应该用什么伤害公式？
```

**预期结果**：它会*先*问你的 level cap 以及你有几个减伤来源，*然后*才推荐公式，并说明每个答案为什么会改变推荐。如果它直接丢给你 `dmg = atk - def`，那就是 Power 没加载。

## 使用方式

描述你正在做的事。本 Power 会挑选对应的工作流程与 steering 文件。

### 示例提问

```
“从零开始设计一款 40 小时 ARPG 的数值”
“我想让同等级敌人在 8 hits 内死亡。我需要多少 atk？”
“什么样的 XP 曲线能让我的玩家在 40 小时内达到 level 50？”
“如果我想要 4 小时的期望获取时间，legendary 应该有多稀有？”
“这棵 skill tree 健康吗？这是我的 40 个节点和 20 点。”
“三个玩家同时施加这个流血 debuff 时应该怎么叠加？”
“我的游戏里没人玩坦克。这件事的实际代价是多少？”
“我的 30 级玩家在轻松碾压为 30 级设计的内容。为什么？”
“上线前帮我审查一遍这组数值”
“帮我写一份给 balance-tester 的模拟规格”
```

### 顾问工作流程

九个工作流程，共用同一个外框——**Intake**（厘清前提）→ **Model**（决定结构）→ **Derive**（反推参数）→ **Hand off**（交付验证）。

| # | 工作流程 | 触发语句 |
|---|---|---|
| 1 | 新项目数值架构 | “该怎么开始”“给我一份数值表” |
| 2 | 伤害公式选型与反推 | “用哪个公式”“几下击杀怎么调” |
| 3 | 从目标游玩时长反推等级／XP 曲线 | “每级要多少 XP”“多久满级” |
| 4 | 掉落表与稀有度阶梯 | “掉率设多少”“玩家刷不到” |
| 5 | skill tree 健康度诊断 | “这棵树好不好”“这个节点有人选吗” |
| 6 | 状态效果叠加规格 | “buff 怎么叠”“CC 链上限” |
| 7 | 职业与队伍平衡诊断 | “避免单一最优职业”“没人玩坦克” |
| 8 | 既有数值健康检查（红旗扫描） | “这样合理吗”“我改了一处结果整体崩了” |
| 9 | 模拟规格交接 | “这个怎么验证”“什么算平衡” |

### 演示：40 小时 ARPG 的数值

这是 [`workshop/arpg-numbers-from-scratch.md`](workshop/arpg-numbers-from-scratch.md) 的精简版。顺序很重要——每一步都为下一步设下约束。

**阶段一——前提与闭环。** 先固定 `HP/atk` 会设下击杀次数的*下界*。防御只能把它往上推，所以在定这个比例之前就选公式，常见结果是目标根本不可达。

```
我在做一款单人 ARPG。目标游玩时长是 40 小时练到满级，
level cap 50，随机装备掉落是主要成长来源，
单角色，无 PvP。技能点可以付费 respec。

请从闭环开始：先固定 HP/atk 比例，并告诉我它对同等级
击杀次数设下了什么下界。
```

**阶段二——先定公式，再定满足它的曲线。** 曲线服从公式的尺度不变性条件，而不是反过来。

```
我想让同等级敌人在 8 hits 内死亡。请为 level cap 50、
约 4 个减伤来源的情况挑一个伤害公式，写下它的尺度不变性
条件，并反推参数。然后定义极值行为
与 def 下界。
```

```
接下来是属性与等级曲线，要满足那个尺度不变性条件。
从 40 小时反推系数，并明确说明活跃度系数。
确认衍生属性图是一个 DAG。
```

**阶段三——掉落，闭环增益实际上在这里被设定。**

```
五个稀有度层级，最高层级有 20 件物品，每次击杀 20 秒，
我想要最高层级的期望获取时间是 4 小时。给我这个阶梯、
特定物品的概率、P90 与 P99，以及一个 pity 阈值和
它的期望值代价。
```

**阶段四——验证手算不出来的部分。**

```
写给 balance-tester 的模拟规格。优先处理同等级 TTK 与
闭环敏感度。通过标准必须可机械判定，并告诉我我的哪些
问题是模拟无法回答的。
```

## 本 Power 不做什么

明说，因为上游 agent 会把这些限制照实转述给用户。

- **它不会告诉你游戏好不好玩。** 它能算出 TTK 是 8 hits、期望掉落时间是 4.34 小时、你的决策空间是 226 million 种 build。8 hits *打起来*爽不爽需要 playtest → `kiro-usability-expert`。
- **它不写引擎代码。** 公式与表格是可移植的。ScriptableObject、DataTable、浮点与定点的取舍，以及运行时性能属于引擎团队。只有当数值精度会改变设计结论时它才介入。
- **它不设计你的经济系统。** 掉落概率的数学在这里；软／硬货币分层、IAP 阶梯、抽卡期望成本与留存漏斗属于 `kiro-economy-balancing-expert`。分界在掉落：**作为战力来源在这里，作为付费捷径属于经济系统**。
- **它不做联网架构。** “伤害必须由服务器裁定”是它会提出的前提；状态同步、延迟补偿与反作弊属于 `kiro-mmo-netcode-expert`。
- **它不写叙事内容。** 任务的*结构*（DAG、gating、可达性）在这里；剧情、角色与对话属于 `kiro-narrative-adventure-expert`。
- **它不执行模拟。** 它产出规格——模拟什么、看哪些统计量、什么算通过。脚本属于 `balance-tester`；通用模拟方法论在 `kiro-economy-balancing-expert` 的 `simulation-methodology.md`，本 Power 刻意不重复。
- **它不知道任何商业游戏的真实数值。** 本 repo 里所有具体数字，要么是为演示数学行为而构造的，要么标注了 `UNVERIFIED`。

## 项目结构

```
kiro-rpg-systems-expert/
├── POWER.md                          # 主文件：架构、setup、9 个工作流程、错误处理
├── steering/                         # 11 份领域知识文件（3,300+ 行）
│   ├── advisory-engagement.md         #   ← 入口，任何任务都先读这份
│   ├── rpg-general.md                 #   闭环、误差放大、设计顺序、阻尼
│   ├── stat-and-level-curves.md       #   属性、DAG、XP 曲线、时长反推、精度
│   ├── damage-formulas.md             #   三类伤害公式家族（技术核心）
│   ├── skill-trees.md                 #   trap／mandatory 量化、决策空间
│   ├── loot-and-rarity.md             #   几何长尾、嵌套表、pity、coupon collector
│   ├── status-effects.md              #   六种叠加规则、Little's law、snapshot、CC 上界
│   ├── class-and-party.md             #   闲置率、内容权重、1/N² 缩放
│   ├── quest-and-progression.md       #   rusher／completionist 落差、gating、夹取
│   ├── verification-policy.md         #   模拟交接、来源层级、会过期的断言
│   └── language-zh-tw.md              #   术语、排版、信心等级措辞
├── templates/                        # 21 份 JSON 数值模板
│   ├── damage-formulas/               #   3：减法、ratio、乘算减伤
│   ├── level-curves/                  #   3：多项式、等比、章节夹取
│   ├── loot-tables/                   #   3：稀有度阶梯、pity、套装收集
│   ├── skill-trees/                   #   2：分支门槛、纯点数池
│   ├── status-effects/                #   2：叠加规则、CC 递减
│   └── simulation-specs/              #   8：每个验证场景各一份
├── hooks/
│   └── rpg-steering-first.json       # Steering-First 强制（UserPromptSubmit）
├── workshop/                         # 复制粘贴式实操教程
│   ├── arpg-numbers-from-scratch.md   #   闭环完整（ARPG）
│   └── jrpg-party-balance.md          #   闭环不存在（JRPG，无掉落）
├── LICENSE
└── README.md
```

## 故障排查

| 问题 | 原因与处理 |
|---|---|
| 它没问任何前提就直接给公式 | Power 没加载，或 hook 没安装。确认它出现在 Powers 面板里；跑一遍上面的“验证是否生效”提问 |
| 它只给期望值，没有 P90/P99 | 它没读 `loot-and-rarity.md`。要它读那份文件并重新给出分布 |
| 它引用了一个你找不到的节号 | 交叉引用格式是 `` `filename.md` §x.y ``。要它重读该文件并引用实际的节号——**绝不要接受一个找不到推导路径的数字** |
| 它拒绝判断你的 skill tree | 这是预期行为。`rel(i, A)` 需要一份 archetype 清单，而本 Power 不会替你编一份。请提供你的 archetype |
| 它拒绝判断职业平衡 | 这是预期行为。它需要内容组成权重，因为内容组成*就是*平衡权重 |
| 目标击杀次数“不可达” | 这是正确的，不是 bug。`N ≥ HP/atk` 与公式无关。提高 `atk` 或降低 `HP` |
| 你的数值用了 `UNVERIFIED` 的值 | 那些是量测的起点，不是设计输入。各项的校准路径见 `verification-policy.md` §6 |
| 模拟比值偏离 0.693 / 2.303 / 4.605 | 在没有 pity、没有渐增掉率、没有智能掉落的情况下，那是模拟或掉落实现的 bug。先修好它再解读结果 |
| subagent 里没有加载 steering | 已知限制——hook 在 subagent 内不会触发。明确要求 subagent 去读 steering |

## 接入 multi-agent studio

1. **安装** 本 Power（见上）
2. **`.kiro/steering/global/powers-registry.md`**——在 Agent ↔ Power 对照表中加一行
3. **`rpg-systems-expert.md`**——加上“领域知识来源”章节，以及“任务领域 → steering 文件”对照表，并写明优先顺序：**实际错误信息 > Power > 项目规范**
4. **删掉 agent prompt 里被本 Power 取代的手抄知识。** 这一步最常被跳过，但跳过它就等于留了第二份会过时的副本——那整个接入的意义就没了

**验证方式**：通过 subagent 委派该 agent 做一次诊断任务，并要求它报告读了哪些 steering 文件，以及引用其中一份的某一具体行。**如果它引用不出具体内容，那它就没有真的读过。**

## 相关

- 上游项目：[kiro-multi-agent-game-studio](https://github.com/hoycdanny/kiro-multi-agent-game-studio)
- 参考模板：[`kiro-slot-game-expert`](https://github.com/hoycdanny/kiro-slot-game-expert)
- 质量标准参照：[`kiro-unity-accelerator`](https://github.com/hoycdanny/kiro-unity-accelerator)
- 受益 agent：`rpg-systems-expert`

## 贡献

见 [CONTRIBUTING.md](CONTRIBUTING.md)。摘要：**数字必须可手算验证、信心等级必填、术语必须保持一致**——一个错误的交叉引用会让读者失去验算你工作的能力。

## License

MIT。见 [LICENSE](LICENSE)。
