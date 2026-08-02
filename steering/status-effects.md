---
inclusion: auto
---

# 狀態效果

<!-- File Purpose / 本檔案用途: Status effect stacking and duration math / 狀態效果疊加規則指引，窮舉刷新／疊層／獨立計時／取最大值／延長／遞減六種規則的數值後果與實作複雜度，含並發層數的 Little's law 推導、DoT 階梯函數、snapshot 漏洞與 CC 遞減上界。 -->

## English Summary

**Scope**: Stacking rules and duration math for buffs, debuffs, DoTs and crowd control.

**Core claim**: A stacking rule is not an implementation detail. It is a design decision that can change an effect's real strength by several times over, so it must be specified per effect — together with "how much state each target must maintain".

**Six stacking rules** (§1), each with its effect magnitude, per-target state cost, complexity and failure mode:

| Rule | Magnitude | State | Failure mode |
|---|---|---|---|
| Refresh | `m` | O(1) | Second caster is worth zero |
| Stack, shared timer | `min(N,C)·m` | O(1) | Settles at `C·m`, stronger than expected |
| Stack, independent expiry | `min(λT,C)·m` | O(N) | Cap `C` is decorative if `C > λT` |
| Fully independent | `N·m`, `E[N]=λT` | O(N) | Magnitude is a product; easily many times expected |
| Take-max | `max(m_i)` | O(1) | Weaker casters contribute nothing |
| Extend | `m`, `T` accumulates | O(1) | Unbounded without a cap |

Each effect must also specify whether same-caster and different-caster follow the same rule.

**Key results** (`HIGH` unless noted):
- **Concurrency is derived, not configured** (§2 — the most overlooked point). By Little's law, `E[N] = min(C, λ·T)`. The designer writes `m`; the player takes `λT·m`. At `λ=0.5, T=12` that is **6x**. Three consequences: any attack-speed or cooldown-reduction mechanic *linearly amplifies* status strength via a path that is invisible on the stat budget sheet; duration bonuses amplify it too (and are a double gain under independent instances); and `λ` is a player-optimisable variable, so concurrency must be budgeted at its **upper bound**, not a typical value.
- **A stack cap only exists if `λT ≥ C`** (§1.3). At `λ=0.5, T=12, C=10`: shared-timer settles at 10 stacks, independent-expiry settles at `λT = 6` — a **67% strength difference from one word**, and the documented cap of 10 is never reached in the second case.
- **Refresh wastes most applications in a party** (§1.2). A 12 s effect needs `1/12 = 0.083` applications/s; three teammates each casting every 6 s supply 0.5/s — **6x oversupply, 83% wasted**. The rule degenerates into "one person handles it" and makes everyone else's copy of the skill dead.
- **Recommended default: per-caster instances** (§1.6, `MEDIUM`) — one instance per caster per target. Fixes the useless-second-caster problem and binds state count to party size rather than application rate, so it cannot explode when attack speed rises.
- **DoT total damage is a step function** (§3.1): `d · floor(T/τ)`. At `τ=3, T=10`, a +20% duration bonus gives +33% damage; at `τ=3, T=9`, the same bonus gives **+0%**. Three handling options, all requiring explicit specification.
- **Snapshot is exploitable with computable leverage** (§3.2): `T_dot/T_buff × targets`. A 5 s double-damage buff on a 20 s DoT across 5 targets is **20x leverage**. Snapshot or dynamic are both defensible, but the choice must be explicit, and **mixing them is the worst option** because players cannot build a mental model.
- **Percentage resistance is safe on duration and explosive on damage** (§4.2). Damage reduction's player-facing metric is `EHP = 1/(1−r)`, a convex function that explodes near 100%; duration resistance's is `T(1−res)`, which is linear with constant marginal value. This is why CC resistance can use simple additive percentages while damage reduction usually needs ratio or a hard cap. Two caveats: the 100% cliff still exists, and tactical value is not linear (0.5 s stun vs 5 s stun is not a 10x difference in practice).
- **CC diminishing returns bound total control time by a geometric series** (§5.2): upper bound `T/(1−q)`. **Pure halving bounds it at `2T` without needing an immunity stage** — a frequently overlooked result. Three parameters must be defined explicitly: category granularity, time window `W` (`UNVERIFIED`, strongly coupled to combat length), and counter scope — **per-target shared is mandatory if the goal is to prevent chained CC from multiple casters**.
- **Binary immunity must not be reachable by stacking stats** (§4.3). Make it an explicit state with duration, visuals and cooldown, so it is designable, balanceable and comprehensible instead of a stat-sheet overflow.

**Interfaces** (§6): every stat-modifying effect must declare which operation-order layer it enters; defence-reduction debuffs **must** apply the def lower bound or ratio damage goes negative; attack-speed gear carries more closed-loop weight than its face value suggests.

**Boundary**: Little's law is a steady-state result. Combats shorter than `2T` will measure below `λT`, and that is not a bug — report grouped by combat length.

---

本指引處理buff／debuff／DoT／控場的**疊加規則**與**持續時間數學**。核心主張：疊加規則不是實作細節，而是決定該效果強度可以差好幾倍的設計決定，必須在規格裡逐一指定，而且要連同「每個目標要維護多少狀態」一起評估。

§1窮舉六種疊加規則與各自的數值後果與實作複雜度，§2給並發層數的推導，§3處理DoT與snapshot，§4處理抗性與免疫，§5處理控場鏈的上界。

狀態效果對屬性的修改要遵守`rpg-general.md` §4.1的運算順序；減防debuff的下界問題見`damage-formulas.md` §2.5。

---

## 1. 六種疊加規則

先定義符號：`m`＝單次施加的效果量、`T`＝持續時間、`λ`＝施加速率（次/秒）、`N`＝同時存在的實例數、`C`＝疊層上限。

### 1.1 規則總表

| 規則 | 效果量 | 每目標狀態 | 複雜度 | 主要失效模式 |
|------|-------|-----------|--------|-------------|
| **A. 刷新（refresh）** | `m`（不變） | 1個實例 | O(1) | 第2個施法者價值為0 |
| **B. 疊層＋共用計時** | `min(N, C)·m` | 層數＋1個到期時間 | O(1) | 持續維持時穩定在`C·m`，比預期強 |
| **C. 疊層＋各層獨立到期** | `min(λT, C)·m` | N個到期時間 | O(N) | 上限`C`若`> λT`則形同虛設 |
| **D. 完全獨立實例** | `N·m`，`E[N] = λT` | N個完整實例 | O(N) | 效果量是`λT`的乘積，容易數倍於預期 |
| **E. 取最大值（take-max）** | `max(m_i)` | 1個實例 | O(1) | 較弱的施加者完全無貢獻 |
| **F. 延長（extend）** | `m`，`T` 累加 | 1個實例＋累積時間 | O(1) | 無上限時可累積到永久 |

**每個狀態效果都必須在規格中明確指定用哪一條，並且指定「同一施法者」與「不同施法者」是否適用同一規則。**

### 1.2 A：刷新——第2個施法者價值為零

刷新規則下效果量固定為`m`，所以：

```
有效施加速率上限 = 1 / T
超過此速率的施加，邊際價值 = 0
```

範例（實務上很常見的浪費）：

```
效果持續 12 s（需要的施加速率 = 1/12 = 0.083 次/s）
3 名隊員各以 1次/6s 施加 → 總速率 0.5 次/s
⟹ 供給是需求的 6 倍，83% 的施加完全浪費
```

**所以「刷新」規則的效果在隊伍中會退化成「只需要一個人負責」**，而其他人的該技能變成廢技。若不希望這樣，改用per-caster實例（§1.6）。

信心等級：`HIGH`。

### 1.3 B與C的差異：一個字造成67%強度差

兩者都叫「疊層」，但到期方式不同：

```
λ = 0.5 次/s、T = 12 s、C = 10

B（共用計時，每次施加刷新全部）：持續施加下穩定在 C = 10 層 → 10m
C（各層獨立到期）：平衡層數 = λT = 6 層 → 6m

差異 = 67%
```

而且**C的上限只有在`λT ≥ C`時才會被觸及**。上例`λT = 6 < C = 10`，那個「10層上限」從未生效——規格上寫著上限10，實際上遊戲永遠只有6層。這是設計文件與實際行為脫節的典型來源。

檢查規則：**寫下`C`時一併算`λT`，確認`λT ≥ C`，否則`C`只是裝飾。**

信心等級：`HIGH`（推導見§2）。

### 1.4 D：獨立實例——效果量是乘積，最容易失控

完全獨立的實例下效果量是`N·m`，而`N`不是設計者指定的，是**推導出來的**（§2）。這是最容易產生「為什麼傷害是預期的6倍」的規則。

除此之外它的成本最高：每目標`O(N)`狀態、UI要處理N個圖示或聚合顯示、且到期時間對玩家不透明。

實務建議：只用在`λT`很小（≤2）的短效果上。

### 1.5 E：取最大值——避免「降級覆蓋」bug

若同一個buff有多個強度版本（不同等級的同一技能、不同品質的裝備效果），用刷新規則會發生**低階覆蓋高階**：玩家先吃了`+20%`，隊友補了`+10%`，結果變成`+10%`。

`take-max`可避免：`m_new > m_current`時才替換數值，`m_new ≤ m_current`時只刷新時間（或連時間都不刷新，需明確指定）。代價是較弱的施加者對數值毫無貢獻。

### 1.6 折衷方案：per-caster實例（實務上最常用）

```
規則：每個施法者對同一目標最多一個實例
效果量 = Σ over casters（或取max，需指定）
每目標狀態 = O(施法者數)，在隊伍上限下有界
```

好處：解決§1.2「第2個施法者無用」，同時把狀態數綁在隊伍人數而非施加速率上（不會因為攻速提升而爆炸）。這通常是隊伍制遊戲的正確預設。

信心等級：`MEDIUM`（結構性優點`HIGH`，「應該當預設」是設計判斷）。

### 1.7 F：延長——必須有上限

`T`累加而`m`不變。無上限時玩家可以在戰鬥開始前把debuff堆到覆蓋整場。上限的兩種寫法：

```
硬上限：T_total ≤ T_max
滑動上限：T_total ≤ T_base × k（相對於基礎時間的倍數）
```

滑動上限在有「持續時間+X%」詞綴時比較不容易失控。

---

## 2. 並發層數是推導量，不是設定值（Little's law）

```
穩定狀態下的平均並發實例數：
    E[N] = λ · T                    （施加速率 × 持續時間）

若有上限 C：
    E[N] = min(C, λ·T)
```

範例：`λ = 0.5 次/s`（每2秒一次）、`T = 12 s` → `E[N] = 6`。

**這是最常被忽略的一條。** 設計者寫「每次施加造成`m`點效果」時想的是`m`，玩家實際承受的是`6m`。而且`λ`會隨玩家攻速、技能冷卻縮減、隊伍人數上升——**`λ`是玩家可以最佳化的變數，所以並發層數也是**。

三個直接推論：

1. **任何提升攻速／減CD的機制都會同時放大狀態效果的實際強度**，而且是線性放大。這條放大路徑在屬性預算表上通常看不到
2. `T`的任何加成（「持續時間+30%」）也線性放大`E[N]`——`T`加成在獨立實例規則下是**雙重獲益**（更長＋更多層）
3. 若要讓效果強度可預測，用有上限且`λT ≥ C`的規則（§1.3），或用per-caster實例（§1.6）

信心等級：`HIGH`（Little's law，穩定狀態下成立；戰鬥很短時實際值低於穩態，需模擬）。

---

## 3. DoT與snapshot

### 3.1 DoT的總傷害是階梯函數

```
tick 數 = floor(T / τ)              τ = tick間隔
總傷害 = d · floor(T / τ)
```

**持續時間加成常常完全無效**：

```
τ = 3 s、T = 10 s → 3 ticks（用掉9秒，浪費1秒）
+20% 持續 → T = 12 s → 4 ticks，實際 +33%

τ = 3 s、T = 9 s  → 3 ticks
+20% 持續 → T = 10.8 s → 3 ticks，實際 +0%
```

與`stat-and-level-curves.md` §4.3是同一個階梯函數問題。三種處理方式：

1. **部分tick按比例結算**（最後一個不完整的tick按比例給傷害）——消除階梯，但要在規格明說
2. **tick數固定、間隔隨持續時間縮放**（`τ = T/n`）——持續時間加成變成「傷害更密集」而非「更多次」
3. **接受階梯**，但要把`τ`設小（`τ`小則階梯細）並在數值表上標出各持續時間對應的tick數

### 3.2 Snapshot會被利用，而且槓桿倍率可算

**Snapshot**＝施加時算好每tick傷害並存起來；**Dynamic**＝每次tick重算。

Snapshot的漏洞與槓桿：

```
buff：+100% 傷害，持續 5 s
DoT：持續 20 s

流程：開buff → 施加DoT → buff結束 → DoT仍以雙倍傷害跑完20秒
⟹ 5秒的buff換到20秒的效果，槓桿 = 4倍

若在buff視窗內對 5 個目標施加：槓桿 = 20 倍
```

這不是理論漏洞，是玩家一定會找到的最優解（`rpg-general.md` §5第2條）。

| | Snapshot | Dynamic |
|---|---|---|
| 可被buff視窗利用 | **會**（槓桿＝`T_dot/T_buff × 目標數`） | 不會 |
| 執行成本 | 低（施加時算一次） | 高（每tick重算） |
| 傷害數字穩定性 | 穩定（玩家易理解） | 中途會變（常被誤報為bug） |
| 玩家換裝／buff掉落時 | 已施加的DoT不受影響 | 立即反映 |

**選哪個都可以，但必須明確選一個並在規格寫明**，因為它決定了整套buff機制的最優玩法。混用（有些DoT snapshot、有些dynamic）是最糟的選擇：玩家無法建立心智模型。

信心等級：槓桿計算`HIGH`；「哪個更好」是設計取捨，兩者都有成功案例（`MEDIUM`）。

---

## 4. 抗性與免疫

### 4.1 三種抗性模型

```
(a) 乘算持續時間：  T_eff = T · (1 − res)
(b) ratio：         T_eff = T · k/(k + res)
(c) 機率抵抗：      p_apply = p_base · (1 − res)
```

### 4.2 持續時間抗性是線性的（比傷害減免安全）

這是一個容易被誤解的重要差異：

| | 傷害減免`r` | 持續時間抗性`res` |
|---|---|---|
| 玩家關心的量 | EHP `= 1/(1−r)` | 受控時間 `= T(1−res)` |
| 對抗性的形狀 | **凸函數，接近100%時爆炸** | **線性** |
| 邊際價值 | 遞增（`res=0.9→0.91`比`0.5→0.51`值25倍以上） | 恆定 |
| 100%處 | 免疫 | 免疫 |

（傷害減免的凸性推導見`damage-formulas.md` §3.1。）

**所以百分比抗性用在持續時間上是安全的，用在傷害上會爆炸。** 這解釋了為什麼「控場抗性」可以用簡單的百分比加算，而「傷害減免」通常需要ratio或硬上限。

但兩個保留：

1. **100%的懸崖仍然存在**。`res = 99%`與`res = 100%`在「一次控場就會死」的戰鬥裡是無限差距。所以`res`的來源要有硬上限（例如90%），或改用ratio模型（b）永遠不到零
2. **戰術價值不是線性的**。0.5秒的暈眩與5秒的暈眩在實戰中不是10倍差距（0.5秒可能什麼都做不了）。這是數學之外的事，需要playtest

信心等級：線性／凸性的對比`HIGH`；戰術價值的非線性是設計觀察，`MEDIUM`。

### 4.3 二元免疫不要從屬性堆出來

`res ≥ 100%`造成完全免疫。若免疫可由屬性堆疊達成，會出現：

- 玩家精算到剛好100%，之後該屬性完全死掉（§1與`damage-formulas.md` §3.1的同一問題）
- 內容設計者無法假設任何控場會生效 → 控場類敵人機制對某些build完全無效

**需要免疫時，把它做成明確的狀態**：有持續時間、有視覺表現、有冷卻、有明確的取得方式。這樣它是可設計、可平衡、可被玩家理解的資源，而不是屬性表的溢出副作用。

### 4.4 控場只能對持續時間做遞減，不能對強度

暈眩、定身、沉默這類是**二元效果**——不存在「50%被暈眩」。所以：

- 對CC做遞減報酬**只能縮短持續時間**（見§5）
- 對數值型debuff（減攻、減速）才能縮減強度

這個限制決定了CC的平衡手段比數值debuff少，所以CC的上界必須靠§5的機制而非靠抗性。

---

## 5. 控場鏈的上界（Diminishing Returns）

### 5.1 為什麼需要

沒有機制限制時，`N`個施法者可以把同一目標控到永久（`N·T ≥` 戰鬥長度即可）。這在PvP與多人PvE都是無法接受的狀態，而**單純降低單次持續時間無法解決**（那只是需要更多施法者）。

DR的作用是**設定一個上界**，不是降低單次效果。

### 5.2 遞減表與上界計算

同一類別在時間窗`W`內的第n次施加，持續時間乘上遞減係數：

```
方案一（帶免疫階）：100% → 50% → 25% → 免疫
    窗內總控時間上界 = T(1 + 0.5 + 0.25) = 1.75·T

方案二（純折半，無免疫階）：100% → 50% → 25% → 12.5% → …
    窗內總控時間上界 = T · Σ(1/2)^k = T · 1/(1−0.5) = 2·T
```

**純折半不需要免疫階也能把總控時間界在`2T`**（等比級數收斂）。這是個常被忽略的漂亮結果：DR的上界由公比決定，公比`q`的上界是`T/(1−q)`。

```
q = 0.5 → 上界 2.00·T
q = 0.6 → 上界 2.50·T
q = 0.7 → 上界 3.33·T
```

信心等級：`HIGH`（等比級數，可自行驗算）。

### 5.3 三個必須明確定義的參數

1. **類別（category）**：哪些效果共用一個DR計數器。太細（每個技能一類）＝DR無效；太粗（所有CC一類）＝機制之間互相擠壓。至少要把「完全失控」（暈眩類）與「限制移動」（緩速類）分開
2. **時間窗`W`**：計數器重置的時間。`W`太短DR形同無效，太長則正常戰鬥中也會累積到免疫。`W`的具體值屬設計判斷（`UNVERIFIED`：不同遊戲差異很大，且與戰鬥長度強相關，必須自行測）
3. **計數器範圍**：per-target（所有來源共用）還是per-target-per-caster？前者能真正界定上界，後者無法防止多人接力控場——**若目的是防接力，必須是per-target共用**

### 5.4 DR要對玩家可見

被控方需要知道「下一次控場只有25%時間」才能做決策，控方需要知道「再控無效」才不會浪費技能。DR不可見時，兩邊都在做無資訊的操作，而這會被理解為系統不穩定而非設計。

---

## 6. 與其他系統的介面

### 6.1 修改屬性的狀態效果要遵守運算順序

`+20%攻擊`的buff屬於加算池還是獨立乘算層？這決定它的實際強度（`rpg-general.md` §4.1、§4.2）。**每個狀態效果的規格都要標明它進入哪一層**。

### 6.2 減防debuff必須套用下界

ratio傷害公式下`def < −k`會產生負傷害（治療目標）。減防debuff是把def推到負值的主要來源，尤其多個來源疊加時。下界的算法見`damage-formulas.md` §2.5。

**同時注意**：`−def%`與`−def`固定值在減法與ratio公式下的行為完全不同（`damage-formulas.md` §6.1），所以同一個debuff換傷害公式後強度會變。

### 6.3 狀態效果與閉環

提升`λ`（攻速、CD縮減）的裝備會同時放大狀態效果強度（§2），所以它們在閉環中的權重高於帳面數值。做屬性預算時要把這條放大路徑列出來，否則`rpg-general.md` §2.1的彈性鏈會低估攻速類屬性的貢獻。

---

## 7. 交給模擬的部分

需要模擬的三件事（規格見`verification-policy.md` §2.5）：

1. **實際並發層數**：§2的`λT`是穩態值，短戰鬥中實際值較低。要驗證的是「在典型戰鬥長度下實際達到幾層」
2. **狀態效果對總輸出的貢獻占比**：判斷它是主要輸出來源還是輔助。若某個debuff貢獻超過總輸出的相當比例，它實際上是核心機制而非輔助
3. **控場總時間分布**：在多人情境下驗證DR確實把總控時間界在§5.2算出的上界內（實作bug常讓DR失效）

---

## 8. 這份指引做不到什麼

- **無法決定時間窗`W`與具體遞減表。** 這些與戰鬥長度、遊戲節奏強相關，屬`UNVERIFIED`，必須自行測。本指引只給上界公式讓你算出後果
- **無法判斷控場「感覺公平嗎」。** 被控住不能操作是最容易引起挫折的機制，數學上界對了不代表體驗可接受（`kiro-usability-expert`）
- **不涵蓋連線下的狀態同步。** 誰是狀態的權威來源、施加時機的延遲補償、狀態不同步的處理屬`kiro-mmo-netcode-expert`
- **不涵蓋狀態效果的執行期效能。** `O(N)`的狀態管理在大量單位時的實際成本、物件池化屬引擎團隊與`kiro-game-systems-expert`
- **穩態假設有邊界。** §2的Little's law在戰鬥遠長於`T`時準確；短戰鬥（`< 2T`）要用模擬
