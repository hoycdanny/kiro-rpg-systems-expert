# Kiro RPG Systems Expert

[English](README.md) | [繁體中文](README_ZH.md) | [简体中文](README_CN.md) | [日本語](README_JP.md) | [한국어](README_KR.md)

> **Note on language availability**: README files are available in 5 languages. Steering files (the domain knowledge) are written in Traditional Chinese with an **English Summary section at the top of every file**, so you can decide what to read and get the key results without reading the Chinese body. The Power itself responds in whatever language you write in. If you hit a language barrier, please open an issue.

Turn your IDE into an **RPG/ARPG systems numbers consultant**. This Power covers stats and level curves, damage formulas, skill trees, loot tables and rarity, status effect stacking, class and party composition, quest gating, and — crucially — the **quantified specs you hand to a simulator to verify all of it**.

It ships **11 domain knowledge files (3,300+ lines)**, **21 JSON numeric templates**, and **9 advisory workflows**. Every number comes with the formula that produced it, a reverse-derivation path so you can recompute when your premises change, and an explicit confidence level.

## This is a consultant, not an accelerator

That distinction changes the answers you get:

| You ask | An accelerator says | This Power says |
|---|---|---|
| "What damage formula should I use?" | `dmg = atk - def` | First: what's your level cap and how do `atk`/`def` scale? A subtractive formula is only scale-invariant when `def/atk` is fixed. Otherwise defence's leverage differs by ~46x across your level range — early defence is your only useful stat, late defence is nearly dead. |
| "What drop rate for legendaries?" | 0.1% | Here's the expected value **and P90/P99**. Whatever `p` you pick, ~10% of players spend 2.3x the expected time and ~5% spend 3x. Author difficulty against the P90 player, not the mean. |
| "Is my skill tree any good?" | Looks rich! | Your decision space after removing must-pick nodes: 40-choose-20 with 8 mandatory drops from 137.8 billion to 226 million builds — **610x smaller** — and players still pay 8 points for them. |
| Success looks like | The tables are filled in | You know which assumptions your numbers depend on, which parameter is a knowledge boundary, and where it breaks |

**Three non-negotiable principles:**

1. **Every number comes with its position in the closed loop and its reverse-derivation path.** Correctness doesn't come from "another game did it this way", it comes from "these values reverse-derive to the target playtime and target kill count".
2. **Expected value is not player experience; the distribution is.** Drops, crits and status hit chances are random processes, and players complain about the tail.
3. **Confidence levels are explicit.** `HIGH` (derivable math you can recompute and refute), `MEDIUM` (design convention with stated reasoning), `UNVERIFIED` (industry impression from training data — **must** be calibrated against your own telemetry).

## Key Concepts

Terms used throughout. You don't need all of them up front.

- **Closed loop** — `stats → damage → time-to-kill → drop rate → equipment growth → stats`. A positive feedback loop. Games without random equipment drops don't have it, and their numeric tolerance is an order of magnitude higher.
- **TTK** (Time To Kill) — how long killing a target takes. Its lower bound `N ≥ HP/atk` is formula-independent: defence can only push it up.
- **EHP** (Effective HP) — HP scaled by damage reduction. Its *shape* differs by formula: superlinear for subtractive, **linear** for ratio, **exponential** for multiplicative.
- **Scale invariance** — the condition under which TTK does not drift as levels rise. Each formula family has exactly one.
- **Trap option / mandatory node** — a skill node nobody should take / a node everybody must take. Both are quantifiable, and both are bugs.
- **Pity** — a guaranteed drop after K failures. Its expected-value cost is exactly the tail probability it removes, which makes it nearly free.
- **Coupon collector** — collecting `m` distinct items costs `(m/p)·H_m` kills, not `m/p`. At 20 items that's a 3.6x underestimate.
- **Little's law** — concurrent status stacks are `λ·T` (application rate × duration). This is a *derived* quantity, not a value you set.
- **`HIGH` / `MEDIUM` / `UNVERIFIED`** — the confidence labels attached to every number in this Power.

## Features

- **Closed-loop error analysis** — quantifies how a 10% authoring error becomes 2.59x over 10 equipment tiers, and why power growth is exponential in time even when every individual piece looks linear
- **Three damage formula families** — full algebraic behaviour, extreme values and breakage conditions, scale-invariance conditions, and reverse-derivation to a target hit count
- **Stat and curve design** — DAG requirement on derived stats, level/XP curve closed forms, playtime reverse-derivation, crit pricing, numeric type precision limits
- **Skill tree health** — derivable trap threshold `θ`, mandatory-node detection, real decision-space computation, respec policy effects
- **Loot and rarity** — expected acquisition time, the long tail's rate-independence, the nested-table division trap, pity cost, set collection underestimation
- **Status effects** — six stacking rules enumerated with their numeric consequences, concurrency via Little's law, DoT step functions, snapshot exploits, CC diminishing-returns bounds
- **Class and party** — computable matchmaking idle rates, single-best-class detection, why content composition *is* the balance weight, `1/N²` multiplayer difficulty decay
- **Quest and progression** — rusher vs completionist level gap derivation, five gating failure modes, progress DAG reachability checks, clamping
- **Verification handoff** — 8 simulation scenarios with mechanically decidable pass criteria, a source hierarchy, and a dated list of claims that expire
- **21 JSON templates** — starting points for every system above, each field carrying a `steering_ref` to its derivation and a `calibration_required` list

## Architecture

This is a **Knowledge Base Power**: pure knowledge, no MCP server, no external dependencies.

```
User (natural language)
    → AI Layer: understand intent, check premises, choose which steering to read
        → This Power = Domain Knowledge Layer
             POWER.md · 11 steering files · 21 numeric templates
            → balance-tester: actually runs the simulations
```

| Layer | Owns | Does not own |
|---|---|---|
| AI Layer | Intent, premise clarification, applying knowledge to your actual numbers | Remembering domain knowledge (it goes stale, so it lives here) |
| This Power | Formulas, extreme values, reverse-derivation, thresholds, simulation specs, confidence levels | Running simulations, engine implementation, experiential judgement |
| `balance-tester` | Writing and running simulation scripts, reporting statistics | Deciding what to test and what passes (that's `verification-policy.md`) |

**Why knowledge lives in a Power rather than an agent prompt**: hand-copied domain knowledge in prompts goes stale and can't be updated independently. The upstream project's `unity-team` accumulated **7 references to APIs that don't exist** in its prompt. So don't copy this content back into an agent prompt — the agent reads it when needed.

## Prerequisites

- [Kiro IDE](https://kiro.dev/docs/getting-started/installation)

That's it. No MCP server, no Node.js, no game engine required. The output is portable formulas and parameter tables, not engine-specific assets.

## Installation

Kiro → Powers panel (left sidebar) → `+` → **Add Custom Power** → select this project's root directory (or provide the repo URL).

After installing, confirm `~/.kiro/powers/installed/kiro-rpg-systems-expert/` contains `POWER.md`, `steering/` and `templates/`.

### Install the Steering-First hook (recommended)

This Power's correctness depends on reading the right steering file before answering. The hook makes that mandatory rather than self-imposed:

```bash
mkdir -p .kiro/hooks
cp hooks/rpg-steering-first.json .kiro/hooks/
```

The hook triggers on `UserPromptSubmit` and its action is `agent` — it appends a static prompt to context. It **runs no commands, reads no files, and makes no network requests**. See [`hooks/README.md`](hooks/README.md).

> ⚠️ **Hooks do not fire inside subagents.** If you invoke this Power through a subagent (as the upstream multi-agent pipeline does), Steering-First relies on the behavioural rules in `POWER.md` alone. That's why the rule is written in both places — don't remove one because you installed the other.

### Language

The Power responds in whatever language you write in, defaulting to Traditional Chinese when undetectable. To pin it, create `.kiro/steering/language-override.md` in your project:

```markdown
---
inclusion: auto
---
# Language Override
- Respond in English for all interactions.
```

### Verify it works

Ask something that should trigger a premise check rather than an immediate number:

```
I'm making an ARPG. What damage formula should I use?
```

**Expected**: it asks about your level cap and how many damage-reduction sources you have *before* recommending a formula, and it explains why each answer changes the recommendation. If it just hands you `dmg = atk - def`, the Power isn't loaded.

## Usage

Describe what you're working on. The Power picks the right workflow and steering files.

### Example prompts

```
"Design the numbers for a 40-hour ARPG from scratch"
"I want same-level enemies to die in 8 hits. What atk do I need?"
"What XP curve gets my players to level 50 in 40 hours?"
"How rare should legendaries be if I want a 4-hour expected acquisition time?"
"Is this skill tree healthy? Here are my 40 nodes and 20 points."
"How should this bleed debuff stack when three players apply it?"
"Nobody plays tank in my game. What's the actual cost of that?"
"My level-30 players are steamrolling content designed for level 30. Why?"
"Review these numbers before we ship"
"Write me a simulation spec for balance-tester"
```

### Advisory workflows

Nine workflows, all sharing the same outer frame — **Intake** (clarify premises) → **Model** (decide structure) → **Derive** (reverse-derive parameters) → **Hand off** (deliver verification).

| # | Workflow | Triggered by |
|---|---|---|
| 1 | New project numeric architecture | "How do I start", "give me a numbers table" |
| 2 | Damage formula selection and reverse-derivation | "Which formula", "how do I tune hits-to-kill" |
| 3 | Level/XP curve from target playtime | "How much XP per level", "how long to max" |
| 4 | Loot table and rarity ladder | "What drop rate", "players can't get it" |
| 5 | Skill tree health diagnosis | "Is this tree good", "does anyone pick this node" |
| 6 | Status effect stacking spec | "How do buffs stack", "CC chain limits" |
| 7 | Class and party balance diagnosis | "Avoid a single best class", "nobody plays tank" |
| 8 | Existing-numbers health check (red flag scan) | "Are these reasonable", "I changed one thing and it broke" |
| 9 | Simulation spec handoff | "How do I verify this", "what counts as balanced" |

### Demo: numbers for a 40-hour ARPG

A compact version of [`workshop/arpg-numbers-from-scratch.md`](workshop/arpg-numbers-from-scratch.md). Order matters — each step constrains the next.

**Phase 1 — premises and the loop.** Fixing `HP/atk` first sets the *lower bound* on hit count. Defence can only raise it, so choosing a formula before this ratio commonly produces an unreachable target.

```
I'm building a single-player ARPG. Target playtime is 40 hours to max level,
level cap 50, random equipment drops are the main progression source,
single character, no PvP. Skill points can be respecced for a cost.

Start with the closed loop: fix the HP/atk ratio and tell me what lower
bound it puts on same-level hit count.
```

**Phase 2 — formula, then curves that satisfy it.** The curves serve the formula's scale-invariance condition, not the other way around.

```
I want same-level enemies dead in 8 hits. Pick a damage formula for a level
cap of 50 with about 4 damage-reduction sources, write down its scale-invariance
condition, and reverse-derive the parameters. Then define the extreme-value
behaviour and the def lower bound.
```

```
Now the stat and level curves, satisfying that scale-invariance condition.
Reverse-derive the coefficients from 40 hours, and be explicit about the
activity coefficient. Confirm the derived-stat graph is a DAG.
```

**Phase 3 — loot, where the loop gain is actually set.**

```
Five rarity tiers, 20 items in the top tier, 20 seconds per kill, and I want
a 4-hour expected acquisition time for the top tier. Give me the ladder,
the specific-item probability, the P90 and P99, and a pity threshold with
its expected-value cost.
```

**Phase 4 — verify what can't be hand-computed.**

```
Write the simulation specs for balance-tester. Prioritise same-level TTK and
closed-loop sensitivity. Pass criteria must be mechanically decidable, and
tell me which of my questions simulation cannot answer.
```

## What this Power will not do

Stated plainly, because the upstream agent reports these limits verbatim to users.

- **It won't tell you whether your game is fun.** It computes that TTK is 8 hits, expected drop time is 4.34 hours, and your decision space is 226 million builds. Whether 8 hits *feels* good needs playtesting → `kiro-usability-expert`.
- **It won't write engine code.** Formulas and tables are portable. ScriptableObjects, DataTables, float-vs-fixed-point and runtime performance belong to the engine teams. It intervenes only when numeric precision changes a design conclusion.
- **It won't design your economy.** Drop probability math is here; soft/hard currency tiers, IAP ladders, gacha expected cost and retention funnels are `kiro-economy-balancing-expert`. The boundary is drops: **as a power source it's here, as a paid shortcut it's economy**.
- **It won't do netcode.** "Damage must be server-authoritative" is a premise it will raise; state sync, lag compensation and anti-cheat are `kiro-mmo-netcode-expert`.
- **It won't write narrative.** Quest *structure* (DAG, gating, reachability) is here; plot, characters and dialogue are `kiro-narrative-adventure-expert`.
- **It won't run simulations.** It produces specs — what to simulate, which statistics, what passes. Scripts are `balance-tester`; general simulation methodology lives in `kiro-economy-balancing-expert`'s `simulation-methodology.md` and is deliberately not duplicated.
- **It does not know any commercial game's real numbers.** Every concrete figure in this repo is either constructed to demonstrate mathematical behaviour, or labelled `UNVERIFIED`.

## Project Structure

```
kiro-rpg-systems-expert/
├── POWER.md                          # Main document: architecture, setup, 9 workflows, error handling
├── steering/                         # 11 domain knowledge files (3,300+ lines)
│   ├── advisory-engagement.md         #   ← entry point, read first for every task
│   ├── rpg-general.md                 #   closed loop, error amplification, design order, damping
│   ├── stat-and-level-curves.md       #   stats, DAG, XP curves, playtime derivation, precision
│   ├── damage-formulas.md             #   the three formula families (technical core)
│   ├── skill-trees.md                 #   trap/mandatory quantification, decision space
│   ├── loot-and-rarity.md             #   geometric tail, nested tables, pity, coupon collector
│   ├── status-effects.md              #   six stacking rules, Little's law, snapshot, CC bounds
│   ├── class-and-party.md             #   idle rates, content weighting, 1/N² scaling
│   ├── quest-and-progression.md       #   rusher/completionist gap, gating, clamping
│   ├── verification-policy.md         #   simulation handoff, source hierarchy, expiring claims
│   └── language-zh-tw.md              #   terminology, formatting, confidence phrasing
├── templates/                        # 21 JSON numeric templates
│   ├── damage-formulas/               #   3: subtractive, ratio, multiplicative reduction
│   ├── level-curves/                  #   3: polynomial, geometric, chapter-capped
│   ├── loot-tables/                   #   3: rarity ladder, pity, set collection
│   ├── skill-trees/                   #   2: branch-gated, flat point pool
│   ├── status-effects/                #   2: stacking rules, CC diminishing returns
│   └── simulation-specs/              #   8: one per verification scenario
├── hooks/
│   └── rpg-steering-first.json       # Steering-First enforcement (UserPromptSubmit)
├── workshop/                         # Hands-on copy-paste walkthroughs
│   ├── arpg-numbers-from-scratch.md   #   closed loop present (ARPG)
│   └── jrpg-party-balance.md          #   closed loop absent (JRPG, no drops)
├── LICENSE
└── README.md
```

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| It hands you a formula without asking anything | The Power isn't loaded, or the hook isn't installed. Confirm it appears in the Powers panel; run the "Verify it works" prompt above |
| It gives an expected value with no P90/P99 | It didn't read `loot-and-rarity.md`. Ask it to read that file and restate the distribution |
| It quotes a section number you can't find | Cross-references use `` `filename.md` §x.y ``. Ask it to re-read the file and cite the actual section — never accept a number without a locatable derivation |
| It won't judge your skill tree | Expected. `rel(i, A)` needs an archetype list, and the Power will not invent one. Supply your archetypes |
| It won't judge class balance | Expected. It needs content composition weights, because content composition *is* the balance weight |
| A target hit count is "unreachable" | Correct, not a bug. `N ≥ HP/atk` is formula-independent. Raise `atk` or lower `HP` |
| Your numbers use `UNVERIFIED` values | Those are starting points for measurement, not design inputs. See `verification-policy.md` §6 for the calibration path for each |
| Simulation ratios deviate from 0.693 / 2.303 / 4.605 | With no pity, ramping rate or smart loot, that's a bug in the simulation or the drop implementation. Fix it before interpreting results |
| Steering isn't loaded in a subagent | Known limitation — hooks don't fire in subagents. Instruct the subagent to read the steering explicitly |

## Integrating into the multi-agent studio

1. **Install** the Power (above)
2. **`.kiro/steering/global/powers-registry.md`** — add a row to the Agent ↔ Power table
3. **`rpg-systems-expert.md`** — add a "domain knowledge source" section plus a task-area → steering-file table, and state the precedence order: **actual error messages > Power > project conventions**
4. **Delete the hand-copied knowledge in the agent prompt that this Power replaces.** This step gets skipped most often, but skipping it leaves a second copy that will go stale — which defeats the whole integration

**Verification**: delegate a diagnostic task to the agent via subagent and require it to report which steering files it read and quote a specific line from one. **If it can't quote specifics, it didn't actually read them.**

## Related

- Upstream project: [kiro-multi-agent-game-studio](https://github.com/hoycdanny/kiro-multi-agent-game-studio)
- Reference template: [`kiro-slot-game-expert`](https://github.com/hoycdanny/kiro-slot-game-expert)
- Quality standard reference: [`kiro-unity-accelerator`](https://github.com/hoycdanny/kiro-unity-accelerator)
- Beneficiary agent: `rpg-systems-expert`

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The short version: **numbers must be hand-verifiable, confidence levels are mandatory, and terminology must stay consistent** — a wrong cross-reference costs the reader their ability to check your work.

## License

MIT. See [LICENSE](LICENSE).
