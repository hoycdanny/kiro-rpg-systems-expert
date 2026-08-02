---
inclusion: auto
---

# 傷害公式

<!-- File Purpose / 本檔案用途: The three damage formula families / 三類傷害公式（減法／ratio／乘算減傷）的完整數值行為分析，含極端值與崩壞條件、尺度不變性條件、EHP 推導、反推目標擊殺次數的作法與三者對照表。 -->

## English Summary

**Scope**: The technical core of this Power. The three formula families (subtractive / ratio / multiplicative reduction) behave completely differently algebraically, and **picking the wrong one cannot be fixed by tuning parameters**.

**Three facts that come before the formula** (§0):
- **Hit count has a formula-independent lower bound**: `N ≥ HP_target / atk_player`, because all three satisfy `dmg ≤ atk`. **Defence can only push N up, never down.** So the `HP/atk` ratio must be fixed before choosing a formula.
- **"How many hits" is a step function**: `N = ceil(HP/dmg)`. Going from N to N−1 requires `1/(N−1)` relative damage gain — 33.3% at N=4, but only 5.3% at N=20. Low-hit-count content makes stat growth feel useless.
- **Extreme-value behaviour must be defined at formula time**, not patched when QA files a bug: `def ≥ atk`, `def < 0`, 100% reduction, overflow.

**Subtractive** — `dmg = max(floor, atk − def)`:
- Scale-invariant **only if `def/atk` is fixed** (§1.2).
- **Defence leverage differs about 46x across the level range** when it is not (§1.3): `ε_def = −def/(atk−def)` is −4.00 at `atk=10, def=8` but −0.087 at `atk=10000, def=800`. Early defence is the only stat worth buying; late defence is nearly dead. Only two fixes: make the curves proportional, or change formula.
- **Floor form decides the worst case by two orders of magnitude** (§1.4): a fixed floor of 1 gives `N_max = 5000` (effective immunity); a 5%-of-atk floor gives `N_max = 80` (bounded).
- **Amplifies both attack advantage and random variance** (§1.5): `ε_atk = atk/(atk−def) = 1.48` in the worked example, so +20% attack becomes +29.6% damage. The same mechanism turns a ±20% attack roll into ±100% damage variance early on.

**Ratio** — `dmg = atk × k/(k+def)`:
- **`k` is literally "the def value that halves damage"** (§2.1) — that is the only correct way to choose it.
- **EHP is linear in def**: `EHP = HP(1 + def/k)`, marginal EHP per def point is a constant `HP/k` (§2.2). The reduction multiplier looks like diminishing returns, but survivability grows linearly. This makes multi-source stacking auditable.
- **The one common fatal error: writing `k` as a constant** (§2.4). With `atk=25L, def=6L, HP=100L`, tuning `k=6` at L1 makes N grow from 8 to **204** by L50 (25.5x inflation); tuning `k=300` at L50 makes N only 4.1 at L1. `k` must scale with `def`.
- **`def < −k` produces negative damage, i.e. healing the target** (§2.5). Reachable in practice by stacking defence-reduction debuffs. The correct clamp is derived from a chosen max amplification: `def_floor = −k(1 − 1/m_max)`.

**Multiplicative reduction** — `dmg = atk × (1 − r_total)`:
- **Additive composition** `Σr` needs a hard cap, and **marginal EHP explodes near the cap** (§3.1): each extra percentage point is worth +2.0% EHP at r=0.5 but +25.0% at r=0.95. Reduction is linear in damage but *accelerating* in survivability.
- **Multiplicative composition** never reaches 100% but **EHP is exponential** (§3.2): five 50% sources = 32x EHP. This replaces a visible cliff with an invisible exponential curve, which is harder to catch in testing. It is the standard path to ARPG "invincible builds".
- **Recommendation** (§3.4, `MEDIUM`): convert percentage reductions into def points (`def = x·k`) and run a single ratio layer, so stacking becomes linear and auditable. Ten sources then give 3.5x instead of 9.31x.
- **Constant `r` multiplicative is algebraically identical to ratio** (§3.6). The real question is never "which operator" but "how many reduction sources and how do they compose".

**Reverse-derivation** (§4): always verify feasibility first via `HP/atk`, then `atk = HP/N + def` (subtractive), `k = def/(N·atk/HP − 1)` (ratio), `r = 1 − HP/(N·atk)` (multiplicative). All three hit the same N but require different attack budgets, which feeds back into the stat curves.

**Default recommendation** (`MEDIUM`): level cap above ~30 or more than three reduction sources → ratio with level-scaling `k`; otherwise subtractive's readability usually wins.

**Also covered**: penetration (§6.1), true/percent-max-HP damage which sits outside the loop (§6.2), level-difference correction layers (§6.3), crit integration (§6.4).

**Confidence**: all algebra, extreme values, EHP derivations and the comparison table are `HIGH` and hand-verifiable. Formula-choice guidance is `MEDIUM`. Typical TTK per genre is deliberately **not** provided (`UNVERIFIED`).

---

本指引是本Power的技術核心。三類公式（減法／ratio／乘算減傷）的代數行為完全不同，而**選錯公式無法靠調參數補救**。每一節給：公式、數值行為、極端值與崩壞條件、尺度不變性條件。§4是反推目標擊殺次數的作法，§5是三者對照表。

屬性與等級曲線見`stat-and-level-curves.md`；本公式在閉環中的位置見`rpg-general.md` §1。

---

## 0. 三個先於公式的事實

### 0.1 擊殺次數有下限，而且與公式無關

只要減傷機制**只會減少**傷害（不會放大），三類公式都滿足`dmg ≤ atk`，因此：

```
N ≥ HP_target / atk_player      （N = 擊殺所需命中次數）
```

**防禦只能把N往上推，不可能往下。** 所以`HP/atk`比是第一個要定的東西，比選公式更早（見`rpg-general.md` §3.1）。先選公式再湊HP的常見結果是「目標N根本不可達」（實例見§4.1）。

信心等級：`HIGH`（`dmg ≤ atk`直接可驗證）。

### 0.2 「幾下擊殺」是階梯函數

實際擊殺次數是`N = ceil(HP/dmg)`。因此提升傷害在跨過門檻前**完全無感**：

```
從 N 下降到 N−1 需要傷害相對提升：N/(N−1) − 1 = 1/(N−1)

N=4  → 需 +33.3%
N=8  → 需 +14.3%
N=10 → 需 +11.1%
N=20 → 需 +5.3%
```

**低擊殺次數的內容讓屬性成長顯得無用**（打小怪3下擊殺時，+20%攻擊常常還是3下）。這不是公式問題而是設計取捨，詳見`stat-and-level-curves.md` §4.3。

信心等級：`HIGH`。

### 0.3 極端值行為要在公式階段定義，不是等QA報bug

每個公式都要明文寫出以下四種情況的行為：`def ≥ atk`、`def < 0`、減傷達100%、數值溢位。這些會被玩家觸發（減防debuff疊加、buff堆疊、極端裝備組合），不是理論邊界。

---

## 1. 減法（Subtractive）

```
dmg = max(floor, atk − def)
```

### 1.1 基本行為

- 每點def固定擋掉1點傷害，**絕對邊際值恆定**
- 擊殺次數：`N = HP / (atk − def)`
- EHP（相對於未減傷的atk計算的等效HP）：`EHP = HP · atk/(atk − def)`，**對def超線性**

### 1.2 尺度不變性條件：`def/atk`必須固定

若`atk = αL`、`def = βL`、`HP = γL`（同階成長）：

```
N = γL / ((α−β)L) = γ/(α−β)   ← 與L無關
```

**只要三條曲線同階，減法公式是尺度不變的**，TTK不隨等級漂移。這是減法公式的最大優點，也是它唯一的成立條件。

信心等級：`HIGH`。

### 1.3 崩壞條件一：`def/atk`漂移 → 防禦的槓桿差46倍

實務上`def/atk`很難固定，因為敵人def常是手工表格authoring而玩家atk由等級＋裝備複合成長。看防禦的相對槓桿（彈性）：

```
ε_def = ∂ln(dmg)/∂ln(def) = −def/(atk − def)

atk=10,    def=8   → −8/2      = −4.00     （def多1% → 傷害少4%）
atk=10000, def=800 → −800/9200 = −0.087    （def多1% → 傷害少0.087%）

槓桿比 = 4.00 / 0.087 ≈ 46 倍
```

**同一條公式在等級區間兩端，防禦的效力差約46倍。** 前期防禦是唯一值得投資的屬性（`def/atk = 0.8`時EHP是5倍），後期近乎廢屬性（`def/atk = 0.08`時EHP只有1.087倍）。

修正手段只有兩個：**讓curves等比**（§1.2）或**換公式**（§2）。調係數無法解決——問題出在`def/atk`這個比值本身在移動。

信心等級：`HIGH`（彈性是公式的微分，可自行驗算）。

### 1.4 崩壞條件二：`def ≥ atk`時傷害歸零，且floor的形式決定上界

`def ≥ atk`時`dmg ≤ 0`，必須clamp。**floor用固定值或百分比，後果差兩個量級**：

```
HP=5000, atk=1250

floor = 1（固定值）        → N_max = 5000 下  ← 實質免疫
floor = 5% × atk = 62.5   → N_max = 80 下    ← 有界，仍可擊殺
```

**百分比floor能界定最壞情況，固定值floor不能。** 若要保留「高防禦近乎免疫」的設計意圖，那應該是一個有持續時間的明確狀態，不是floor的副作用。

信心等級：`HIGH`。

### 1.5 崩壞條件三：減法會放大攻擊差與隨機波動

**攻擊彈性大於1**：

```
ε_atk = ∂ln(dmg)/∂ln(atk) = atk/(atk − def)

atk=925, def=300 → 925/625 = 1.48
⟹ 攻擊 +20% 換來傷害 +29.6%
```

同一個機制也放大隨機性。傷害的相對標準差：

```
σ_dmg/dmg = σ_atk/(atk − def)

σ_atk = 20%·atk：
atk=10,    def=8   → 2/2      = 100%
atk=10000, def=800 → 2000/9200 = 21.7%
```

同樣的±20%攻擊浮動，在前期造成100%的傷害波動、後期只有21.7%。所以減法公式的前期戰鬥天生高變異，容易出現「同一隻怪有時3下有時8下」。

若想要「等級差有壓迫感」，這個放大特性是優點；若想要可預測的平衡，是缺點。

信心等級：`HIGH`。

### 1.6 適用情境

適合：數字小且可讀（玩家能心算）、等級區間窄、減傷來源少、**刻意要讓等級／裝備差產生壓迫感**的設計。
不適合：等級區間寬（>30級）、減傷來源多、需要嚴格可審計的平衡。

---

## 2. 除法／比例（Ratio）

```
dmg = atk × k/(k + def)

m = k/(k + def)   ← 減傷倍率，恆在 (0, 1]（def ≥ 0時）
```

### 2.1 基本行為與`k`的物理意義

```
def = k 時 m = 0.5
```

**`k`就是「讓傷害減半所需的def值」。** 這是選`k`的唯一正確思路：先決定你希望在哪個等級／哪種敵人身上達到50%減傷，`k`就等於那個def。

### 2.2 EHP對def是線性的——這是ratio公式的核心優點

```
EHP倍率 = 1/m = (k + def)/k = 1 + def/k

⟹ EHP = HP · (1 + def/k)
⟹ 每點def的邊際EHP = HP/k，恆定
```

減傷倍率有漸近上限（看起來是遞減報酬），但**生存力是線性成長的**。這個性質讓ratio公式：

- 多來源疊加天然可審計（def直接相加，EHP線性相加）
- 不會歸零、不需要floor
- 屬性預算可以用「def點數」為單位分配，不會出現邊際值爆炸

信心等級：`HIGH`（一行代數，可自行驗算）。

### 2.3 擊殺次數

```
N = HP/(atk·m) = (HP/atk) · (1 + def/k)
```

N對def線性，且`def=0`時退化為下限`HP/atk`（§0.1）。

### 2.4 崩壞條件一：`k`寫成常數 → TTK隨等級漂移

這是ratio公式**唯一但極常見**的錯誤。以`atk = 25L`、`def = 6L`、`HP = 100L`（`HP/atk = 4`）、目標`N = 8`為例：

| `k`的設定 | L=1的m | L=1的N | L=50的m | L=50的N | 後果 |
|-----------|--------|--------|---------|---------|------|
| `k = 6`（在L1調校） | 0.500 | 8 | 0.0196 | **204** | 後期TTK膨脹25.5倍 |
| `k = 300`（在L50調校） | 0.980 | **4.1** | 0.500 | 8 | 前期防禦幾乎無效，TTK只有預期的51% |
| `k = 6L`（與def同階） | 0.500 | 8 | 0.500 | 8 | 尺度不變 ✓ |

**不管你在哪一級調校常數`k`，另一端都會漂移。** 一般條件：

```
m 不變 ⟺ def/k 不變 ⟺ k ∝ def

若 def = β·L^q，則 k 必須 ∝ L^q（同一函數形式）
```

實作上把`k`寫成等級的函數（`k = β·L`）或以「同級敵人的def」為基準即可。

信心等級：`HIGH`（表中每格可用公式驗算）。

### 2.5 崩壞條件二：`def < −k`時傷害為負（等於治療目標）

減防debuff、破甲、負詞綴都可能把def壓到負值：

```
k = 300：
def = −150 → m = 300/150  = 2.0    → 傷害翻倍（合理，可作為設計）
def = −300 → m = 300/0     → 除以零 → 崩潰或 Inf
def = −400 → m = 300/(−100) = −3.0  → 傷害 = −3·atk → 治療目標 3 倍攻擊力
```

**這是可實際觸發的崩壞，不是理論問題**（多個減防來源疊加即可）。

正確clamp的寫法是**先決定最大放大倍率`m_max`，再反推def下界**：

```
def_floor = −k · (1 − 1/m_max)

想讓最大放大 2 倍 → def_floor = −0.5k
想讓最大放大 5 倍 → def_floor = −0.8k
```

驗算：`m = k/(k + def_floor) = k/(k/m_max) = m_max` ✓

信心等級：`HIGH`。

### 2.6 適用情境

適合：等級區間寬、減傷來源多且需要可審計、要避免歸零與免疫、需要用點數做屬性預算。
代價：`k`必須隨等級成長（多一個要維護的曲線）；傷害數字對玩家較不直觀（「+100防禦」的效果要看`k`）。

---

## 3. 乘算減傷（Multiplicative Reduction）

```
dmg = atk × (1 − r_total)
```

`r_total`如何從多個來源`r_1..r_N`合成，有兩種模式，**行為天差地遠**。

### 3.1 加算合成：`r_total = Σr_i`

- 會超過100% → 傷害歸零甚至為負，**必須硬上限**
- EHP倍率 = `1/(1 − Σr)`
- **邊際EHP在接近上限時爆炸**（與直覺相反）：

```
每多 1 個百分點減傷帶來的 EHP 相對增幅 = (1−r)/(1−r−0.01)

r = 0.50 → 0.50/0.49 = +2.0%
r = 0.80 → 0.20/0.19 = +5.3%
r = 0.90 → 0.10/0.09 = +11.1%
r = 0.95 → 0.05/0.04 = +25.0%
```

**「減傷」在傷害面是線性遞減、在生存面是加速遞增。** 多數設計者誤以為百分比減傷有遞減報酬，實際上生存力是`1/(1−r)`的凸函數。這是「堆到90%減傷後突然無敵」的數學來源。

上限的副作用：觸到上限後每個新來源價值為0，該屬性變成死屬性；而觸限前後的價值落差極大，玩家會精算到剛好觸限。

信心等級：`HIGH`。

### 3.2 相乘合成：`r_total = 1 − Π(1 − r_i)`

- 永遠不到100%，沒有歸零懸崖
- 但EHP是**指數**的：

```
EHP倍率 = 1/Π(1 − r_i) = Π 1/(1 − r_i)

N 個 50% 減傷：EHP = 2^N
N=1→2×  N=2→4×  N=3→8×  N=4→16×  N=5→32×
```

**相乘合成把「懸崖」換成「隱形的指數曲線」，而後者更難發現**——測試時每個來源單獨看都只有50%，合起來32倍生存力。這是ARPG「無敵build」的標準生成路徑。

### 3.3 三種疊加方式的直接對照（每來源20%減傷）

| 來源數N | 加算`Σr` | EHP加算`1/(1−Σr)` | EHP相乘`1.25^N` | EHP換算成def點數（每來源`0.25k`）`1+0.25N` |
|---|---|---|---|---|
| 1 | 20% | 1.25× | 1.25× | 1.25× |
| 2 | 40% | 1.67× | 1.56× | 1.50× |
| 3 | 60% | 2.50× | 1.95× | 1.75× |
| 4 | 80% | 5.00× | 2.44× | 2.00× |
| 5 | 100% | **∞（免疫）** | 3.05× | 2.25× |
| 6 | 120% | **傷害為負** | 3.81× | 2.50× |
| 10 | 200% | — | 9.31× | 3.50× |

驗算：`1.25^5 = 3.0518`、`1.25^10 = 9.3132`。信心等級：`HIGH`。

### 3.4 建議：把減傷來源折算成def點數，走單一ratio層

§3.3最右欄是關鍵。**把「20%減傷」改寫成「+0.25k防禦」，疊加就從指數變成線性且可審計**：

```
想讓單一來源提供 EHP ×(1+x)：
    1 + def/k = 1 + x  ⟹  def = x·k

「+20%減傷」 → EHP ×1.25 → def = 0.25k
```

好處：來源數量增加時總EHP線性成長（10個來源3.5倍，而非相乘的9.3倍或加算的無限），且屬性預算可以直接用點數加總。

若一定要保留百分比語意（例如要對玩家顯示「傷害減免」），可以在UI層由def反算顯示`1 − m`，計算層仍走單一ratio。

信心等級：折算式`HIGH`；「應該折算」是設計建議，`MEDIUM`——若你的遊戲刻意要讓極端build存在，指數疊加就是特色而非bug，但要知道自己在做什麼。

### 3.5 任何100%來源都必須是明確的免疫狀態

`r_i = 1`時無論哪種合成方式傷害都是0。**不要讓100%從屬性堆出來**；需要免疫時把它做成有持續時間、有明確視覺與冷卻的狀態（見`status-effects.md` §4.3的二元免疫問題）。

### 3.6 常數r的乘算等價於ratio

若`r`是固定常數，`dmg = atk(1−r)`與`dmg = atk·k/(k+def)`在`def/k`固定時完全等價。**乘算與ratio的差異只在多來源疊加時才顯現**——這也是為什麼公式選擇的真正問題是「減傷來源有幾個、怎麼合成」，而不是「用哪個運算符」。

---

## 4. 反推參數以命中目標擊殺次數

### 4.1 先驗證目標可達（真實會發生的失敗）

```
目標：L50同等級 N = 8
現況：HP = 5000, atk = 600, def = 300

ratio公式：dmg ≤ atk = 600 ⟹ N_min = ceil(5000/600) = 9 > 8
⟹ 目標不可達。防禦再低也做不到 8 下。
```

修正只有兩條：提高atk或降低HP。設`atk = 1250` → `N_min = 4`，目標8下才有調校空間。

**每次反推都先算`HP/atk`確認可達，再算減傷參數。**

### 4.2 三個反推式

```
減法：  atk   = HP/N + def
ratio： k     = def / (N·atk/HP − 1)        需 N > HP/atk
乘算：  r     = 1 − HP/(N·atk)              需 N > HP/atk
```

以`HP = 5000, atk = 1250, def = 300, 目標 N = 8`為例：

```
減法： atk = 5000/8 + 300 = 925                （若沿用atk=1250則N=5.3）
ratio：N·atk/HP = 8×1250/5000 = 2 → k = 300/1 = 300
乘算： r = 1 − 5000/(8×1250) = 1 − 0.5 = 0.5
```

三者都命中N=8，但**所需的atk預算不同**（減法只需925），這會回頭影響屬性曲線的係數。

信心等級：`HIGH`（每式都是前面公式的代數重排，可反代驗證）。

### 4.3 三者在等級／裝備差下的行為差異

各自調校到同等級N=8後，把攻擊方的atk提高20%（等級或裝備領先）：

| 公式 | 傷害變化 | 攻擊彈性 | N |
|------|---------|---------|---|
| 減法（atk 925→1110, def 300） | 625 → 810，**+29.6%** | `atk/(atk−def) = 1.48` | 8 → 6.2 |
| ratio（atk 1250→1500, k=300） | 625 → 750，**+20.0%** | `1.00` | 8 → 6.7 |
| 乘算（常數r=0.5） | 625 → 750，**+20.0%** | `1.00` | 8 → 6.7 |

**減法放大攻擊優勢（1.48倍），ratio與常數乘算1:1傳遞。** 選公式時這是最實際的差異：想讓等級／裝備差有壓迫感選減法，想讓差距可預測選ratio。

注意：三者都會讓「+10級」在低等級比高等級更有威力，因為+10級在L10是+100%atk、在L50只有+20%——**這是等級曲線的性質，不是公式的性質**，換公式不會改善（見`stat-and-level-curves.md` §3.4）。

---

## 5. 三類公式對照表

| 性質 | 減法 | ratio | 乘算（相乘疊加） |
|------|------|-------|-----------------|
| 公式 | `atk − def` | `atk·k/(k+def)` | `atk·Π(1−r_i)` |
| 傷害對atk彈性 | `atk/(atk−def)` > 1，會放大 | 1.0 | 1.0 |
| 傷害對def彈性 | `−def/(atk−def)`，範例中兩端差46倍 | `−def/(k+def)`，只看`def/k` | 不適用 |
| EHP對防禦 | 超線性`HP·atk/(atk−def)` | **線性**`HP(1+def/k)` | **指數**`HP/Π(1−r)` |
| 傷害歸零 | 會（`def ≥ atk`），需floor | 不會 | 加算會，相乘不會 |
| 傷害為負 | floor後不會 | **會**（`def < −k`） | `r>1`才會 |
| 尺度不變條件 | `def/atk`固定 | `k ∝ def` | `r`受控 |
| 多來源疊加 | 天然加算，可審計 | 天然加算（def相加），線性可審計 | 指數，最難審計 |
| 需維護的曲線 | atk, def, HP | atk, def, HP, **k** | atk, HP, 減傷來源清單 |
| 數字可讀性 | 高（玩家能心算） | 中（要知道k） | 中（%語意直觀但疊加不直觀） |
| 主要風險 | 槓桿隨等級漂移 | 忘了讓`k`成長；負def | 疊加指數失控 |
| 適合 | 窄等級區間、少量減傷來源、要壓迫感 | 寬等級區間、多減傷來源、要可審計 | 少量來源且需要明確%語意 |

**預設建議**：等級上限超過約30、或減傷來源超過三個時，用ratio並讓`k`隨等級成長；其餘情況減法的可讀性優勢通常更值得。這是設計慣例判斷，`MEDIUM`。

---

## 6. 其他會改變公式行為的機制

### 6.1 穿透／減防

```
def_eff = max(def_floor, def·(1 − pen_pct) − pen_flat)
```

- **固定穿透（`pen_flat`）在減法公式下前期極強**：`atk=10, def=8`時`pen_flat=4`讓傷害從2變成6（3倍）；`atk=10000, def=800`時同樣的4只讓傷害從9200變9204（+0.04%）。固定穿透的價值和§1.3的槓桿問題同源
- **ratio公式下百分比穿透可審計**：`def=300, k=300`（EHP 2.0×），50%穿透→`def=150`→EHP 1.5×→傷害×1.333。線性且可預算
- 穿透必須套用`def_floor`（§2.5），否則它就是把def壓成負值的來源

### 6.2 真實傷害與百分比最大生命傷害

```
dmg = HP_target × x        （無視所有減傷）
```

**這類傷害脫離閉環**：它不隨atk成長、也不被def影響，所以在低等級微不足道、在高HP敵人上無限強。必須獨立編列預算，並明確寫下它在§4.2的反推裡不參與。對boss（高HP）尤其危險：`x=5%`意味著固定20次擊殺，與玩家所有裝備無關。

### 6.3 等級差修正層

MMO常見的做法：在公式外再乘一個等級差係數。

```
dmg_final = dmg × f(L_atk − L_def)，f 需 clamp 在 [f_min, f_max]
```

用途是**界定碾壓與被碾壓的上下界**（防止高等級玩家秒殺低等級內容、或低等級完全打不動）。代價是打破「數字可讀」原則：玩家算出的傷害和實際不符。若採用，`f`必須對玩家可見或至少可推導。

信心等級：機制本身`HIGH`；具體的`f`形狀與clamp範圍是設計選擇，`MEDIUM`。

### 6.4 暴擊如何進入公式

```
E[dmg] = dmg × (1 + c·(m_crit − 1))     c = 暴擊率, m_crit = 暴擊倍率
```

暴擊率與暴擊傷害**互為乘數**，不能各自獨立定價（推導見`stat-and-level-curves.md` §4.4）。暴擊套用的位置（減傷前或減傷後）會改變結果，必須寫進§4的運算順序（`rpg-general.md` §4.1）。

---

## 7. 這份指引做不到什麼

- **無法判斷哪個N「打起來爽」。** 本指引能保證N可控、不漂移、不出現退化值；「同等級8下擊殺是否有趣」需要playtest（`kiro-usability-expert`）
- **不涵蓋命中判定的技術實作。** hitscan／projectile、連線下的權威判定屬引擎團隊與`kiro-mmo-netcode-expert`
- **不涵蓋各引擎的浮點行為差異。** 公式在數學上確定，但實作的型別與運算順序可能造成微小差異；精度上界對設計的影響見`stat-and-level-curves.md` §5，各引擎的實際行為以官方文件為權威
- **各遊戲類型的「典型TTK」屬`UNVERIFIED`。** 本指引不提供「ARPG小怪應該幾下死」這類基準——那些數字來自訓練資料的產業印象，會隨年份與品類變動，只能當起始值並用自家playtest校準
