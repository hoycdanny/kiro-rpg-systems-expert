---
inclusion: auto
---

# RPG系統基準原則與閉環模型

<!-- File Purpose / 本檔案用途: Baseline principles and the closed-loop model / 基準原則與閉環模型，量化「屬性→傷害→擊殺時間→掉落→裝備→屬性」的回饋增益與誤差放大倍率，並給出設計順序、阻尼機制與屬性運算順序。 -->

## English Summary

**Scope**: The shared premise behind every numeric decision. Other files each handle one system; this one handles the *relationships between* systems — why RPG numbers cannot be designed in isolation, how error amplifies around the loop, what order to design in, and how to add damping.

**Read this before answering any single-system numeric question**, to locate that system in the loop.

**The core loop** (§1): `stats → damage → time-to-kill → drop rate → equipment growth → stats`. It is a *positive* feedback loop, and levels/XP and skill points form second and third parallel loops. Games without random equipment drops do not have this loop at all, and their numeric tolerance is an order of magnitude higher.

**Key results** (all `HIGH`, hand-verifiable):
- **Total elasticity around the loop is about 1** (§2.1) — a 10% error in `atk` becomes a 10% error in "time to reach the next equipment tier". Error does not decay; it carries into the next tier and multiplies again.
- **10% per-tier error over 10 tiers = 2.59x** (§2.2). The loop makes it worse than plain compounding, because players also arrive at each tier earlier — the difficulty curve is displaced by "stronger" *and* "sooner" multiplied together.
- **Drops granting absolute stats make power exponential in time, not linear** (§2.3). `dA/dt = k·A` gives `A(t) = A₀·e^{kt}`. Every individual piece looks linear; together they are exponential. At 5%/hour growth, 40 hours yields 7.04x.
- **A 20% damage nerf is a 32% power gap at 40 hours** (§2.4). Adjustment magnitude must be evaluated as a cumulative effect along the time axis, never at a single point.

**Design order** (§3.1): fix `HP/atk` first (it sets the *lower bound* on hit count), then the damage formula plus its scale-invariance condition, then stat and level curves that *satisfy* that condition, then drops and equipment tiers (this is where the loop gain is set), and only then skill trees and status effects.

**Damping** (§3.2): five mechanisms with their costs. Use **at least two, one of which must be gating**. Relying only on decreasing step size fails when the decay is too slow; relying only on the one-hit floor means abandoning design.

**Operation order** (§4): a single standard order for stat aggregation, defined once and obeyed system-wide. `(100+50)×1.5 = 225` vs `100×1.5+50 = 200` is a 12.5% silent discrepancy. Every bonus source must be labelled as additive-pool or independent-multiplicative; independent multiplicative sources must be enumerable and bounded.

---

本指引是所有數值決策的共同前提。其他指引各自處理一個系統；這一份處理**系統之間的關係**——為什麼RPG的數值不能分開設計、誤差怎麼沿閉環放大、該用什麼順序設計、以及怎麼加阻尼。

回答任何單一系統的數值問題前，先確認它在本文§1的閉環裡的位置。

---

## 1. 核心閉環

```
        ┌──────────────────────────────────────────┐
        │                                          │
     屬性(atk/def/HP) → 傷害 → 擊殺時間(TTK) → 掉落速率 → 裝備成長
        │                                                    │
        └────────────────────────────────────────────────────┘
```

五個環節與各自的傳遞函數：

| 環節 | 傳遞關係 | 由哪份指引處理 |
|------|---------|---------------|
| 屬性 → 傷害 | 傷害公式 | `damage-formulas.md` |
| 傷害 → TTK | `TTK = HP_target / DPS` | `damage-formulas.md` §4 |
| TTK → 掉落速率 | `drops/hr = 3600/TTK_total × p` | `loot-and-rarity.md` §2 |
| 掉落 → 裝備成長 | 稀有度階梯 × 每階屬性步長 | `loot-and-rarity.md` §3 |
| 裝備 → 屬性 | 屬性加成的疊加規則 | `stat-and-level-curves.md` §4 |

**這是一個正回饋環**：更強的屬性 → 更快擊殺 → 更多掉落 → 更強的屬性。等級與XP是第二個平行環（擊殺速度也決定XP速率），技能點又是第三個。多環並存是RPG數值難調的根本原因。

### 1.1 閉環存在與否是前提，不是細節

**沒有隨機裝備掉落的遊戲沒有這個環**。裝備由劇情固定給予時，玩家戰力曲線由authoring直接決定，可精確控制，數值容錯高一個量級。所以`advisory-engagement.md` §1.3把「是否有裝備掉落」列為必問——它決定後面所有建議的性質。

---

## 2. 誤差怎麼放大（本Power最重要的一節）

### 2.1 彈性鏈：為什麼總增益接近1

用彈性（elasticity，相對變化的比值）串起來。以ratio傷害公式、def固定為例：

```
ε₁ = ∂ln(dmg)/∂ln(atk)      ≈ 1   （傷害對atk近似線性）
ε₂ = ∂ln(killrate)/∂ln(dmg) = 1   （TTK = HP/dmg，killrate = 1/TTK）
ε₃ = ∂ln(loot/hr)/∂ln(killrate) = 1（掉落隨擊殺次數線性）
ε₄ = ∂ln(atk)/∂ln(loot)      ≈ 1   （單一裝備階內近似線性）

總彈性 ε = ε₁·ε₂·ε₃·ε₄ ≈ 1
```

總彈性≈1的意思是：**atk上的10%誤差，會變成「下一階裝備到手速度」上的10%誤差**。誤差不衰減，會傳到下一階再乘一次。

信心等級：`HIGH`（各段都是所在指引裡的公式微分，可自行驗算）。但「ε₄≈1」是簡化——實際的裝備屬性步長常是離散且遞減的，見§3.2。

### 2.2 沿環乘算：10%誤差走10階變2.59倍

若每個裝備階都帶著同方向的+10%authoring誤差：

```
累積倍率 = 1.10^10 = 2.5937

即滿階時玩家戰力是預期的 2.59 倍
```

這不需要閉環也成立（單純是複利），但**閉環讓它更糟**：因為到手速度也快了10%，玩家會比預期更早抵達每一階，難度曲線的錯位是「更強」與「更早」兩者相乘。

信心等級：`HIGH`（等比複利）。

### 2.3 掉落加絕對屬性時，戰力對時間是指數而非線性

這是最違反直覺、也最常被踩的一條。假設：每次掉落加固定的絕對屬性`δ`，而掉落速率正比於擊殺速率、擊殺速率正比於atk。則：

```
dA/dt = δ · rate = δ · c · A  =  k·A
⟹  A(t) = A₀ · e^{k t}
```

**每一段設計看起來都是線性的，合起來是指數的。**

具體化：若玩家在起點的成長速度是「每小時+5%atk」，則`k = ln(1.05) = 0.04879 /hr`：

| 遊玩時數 | 戰力倍率`e^{kt}` |
|---------|-----------------|
| 14.2 h | 2.0×（倍增時間`ln2/k`） |
| 20 h | 2.65× |
| 40 h | 7.04× |
| 60 h | 18.7× |

而以線性假設authoring的內容難度，在40小時處會被7倍戰力輾過。

信心等級：模型推導`HIGH`（一階線性微分方程）；「每小時+5%」這個起點是為說明而設的範例值，實際值必須從自家數據量測（`UNVERIFIED`）。

### 2.4 反向也會放大：20%的傷害nerf不是20%的體驗變化

同一個模型下把傷害調降20%（`k' = 0.8k = 0.039032`）：

```
40小時處：e^{0.039032 × 40} = e^{1.5613} = 4.77×
對照未調降：7.04×
⟹ 4.77 / 7.04 = 0.677，即戰力落後 32.3%
```

**帳面上的20%nerf，在40小時處變成32%的戰力差距**。這解釋了一個常見現象：數值調整的實際體驗影響總是比帳面數字大，而且時間越長差距越大。所以調整幅度要以「時間軸上的累積效果」評估，不能只看單點。

信心等級：`HIGH`（同§2.3模型的算術）。

### 2.5 推論：不要單獨最佳化一環

RPG數值最常見的失敗不是「某個公式寫錯」，而是**每個系統單獨看都合理，合起來崩壞**。實務規則：

- 改任一環的數值，要同時檢查下游兩環（傷害→TTK→掉落速率）
- 任何調整都要問「這會讓玩家更早或更晚抵達下一階嗎」
- 想驗證閉環，手算不夠——交叉項太多，必須模擬（`verification-policy.md` §2.7的敏感度分析就是為此設計）

---

## 3. 設計順序

閉環沒有「起點」，但authoring必須有順序。以下順序的理由是**每一步都為下一步設下可驗證的約束**，而不是反過來。

### 3.1 建議順序

**第一步：定`HP/atk`比。**
它設下擊殺次數的**下限**。ratio與乘算公式的傷害都`≤ atk`（減傷倍率≤1），所以：

```
N_min = HP_target / atk_player
```

例：`HP=5000, atk=1250` → `N_min = 4`，防禦只能把N往上推，不可能往下。**先定這個比，後面才有意義**；反過來先選公式再湊HP，會遇到「目標N根本不可達」（詳見`damage-formulas.md` §4.1的失敗範例）。

**第二步：選傷害公式並寫下它的尺度不變性條件。**
三類公式各有一個「維持TTK不隨等級漂移」的條件（減法要`def/atk`固定、ratio要`k`與def同階、乘算要減傷來源數受控）。條件寫下來，因為第三步要滿足它。見`damage-formulas.md` §5對照表。

**第三步：定屬性與等級曲線，讓curves滿足第二步的條件。**
這是順序的關鍵：**曲線服從公式的約束，不是公式遷就曲線**。同時在這一步反推等級曲線係數以對上目標遊玩時長（`stat-and-level-curves.md` §3.3）。

**第四步：定掉落與裝備階——閉環的增益在這裡決定。**
稀有度階比、每階屬性步長、掉落速率三者共同決定§2.3的`k`。這一步要明確選擇阻尼機制（§3.2）。

**第五步：技能樹與狀態效果。**
它們是**在既有基礎上的乘數層**，不是獨立系統。所以最後做——底層還在變動時，乘數層的平衡無法驗證。

### 3.2 阻尼機制（把指數壓成可控的階梯）

§2.3的指數成長必須刻意阻尼。可用手段與各自的代價：

| 機制 | 做法 | 代價 |
|------|------|------|
| 區域等級gating | 高階裝備只從高等級區域掉落，區域由等級／劇情gate | 需要另一套gating設計（`quest-and-progression.md` §2） |
| 遞減步長 | 每階裝備的屬性步長`δ_i`遞減（例如等比`δ_i = δ_0·q^i, q<1`） | 後期裝備感覺無感，可能觸發`stat-and-level-curves.md` §4.3的breakpoint問題 |
| 相對而非絕對加成 | 掉落給的是「相對當前內容等級的百分比」而非絕對點數 | 打破了「舊裝備會過時」的正回饋樂趣 |
| 內容階gating | 必須通關第k階才能取得第k+1階掉落 | 把指數轉成由authoring控制的階梯，是最可控的手段，但需要明確的通關門檻 |
| 1擊下限（自然上限） | `N ≥ HP/atk`，N觸底後atk增益對擊殺速率零貢獻 | 這是自然發生的飽和，**但發生時戰鬥已經退化成一擊必殺**，不能當設計手段用，只能當「最壞情況的邊界」 |

實務建議：**至少用兩種**，且其中一種必須是gating（前四項任一）。只靠遞減步長會在遞減不夠快時失效，只靠1擊下限等於放棄設計。

信心等級：`MEDIUM`（機制本身是結構性的，`HIGH`；「至少兩種」與「其中一種是gating」是設計慣例判斷）。

---

## 4. 屬性運算順序必須明文定義

同一組加成用不同順序運算會得到不同結果，而這類錯誤是**靜默的**——不會報錯，只會讓數值和規格不符。

```
atk 基礎 100，裝備 +50 flat，詞綴 +50%

(100 + 50) × 1.5 = 225
100 × 1.5 + 50   = 200
差 12.5%
```

### 4.1 建議的標準運算順序

```
1. base（等級與職業給的基礎值）
2. + flat 加值（同池內相加）
3. × (1 + Σ additive_pct)    ← 同池的百分比相加後一次套用
4. × Π (1 + multiplicative_i) ← 明確標為獨立乘算的來源
5. crit：E[dmg] = dmg × (1 + c·(m-1))
6. 減傷第一層（def，見 damage-formulas.md §2）
7. 減傷第二層（百分比 reduction，見 damage-formulas.md §3）
8. clamp／floor（下限與上限）
```

三條規則：

1. **順序寫進規格文件一次，全系統遵守。** 這是規格的一部分，不是實作細節
2. **每個加成來源要標明屬於第3步（加算池）或第4步（獨立乘算）。** 這個標註決定它的實際強度：加算池內的來源會互相稀釋（第n個+10%的邊際貢獻是`10/(100+10(n-1))`%），獨立乘算不會
3. **獨立乘算的來源要能列舉且數量受控。** 每多一個獨立乘算層，總戰力乘一次；6個+50%的獨立乘算是`1.5^6 = 11.39`倍（見`stat-and-level-curves.md` §4.2）

信心等級：`HIGH`（算術）。順序的**具體選擇**是`MEDIUM`——上面這個順序的理由是「加算池先收斂再乘算，便於預算控制」，換順序也可行，但必須一致。

---

## 5. 幾條跨系統的基準原則

1. **可量測的目標先於數值。** 每個系統都要有一個可量測的輸出（TTK、時數、通關率、pick rate、掉落等待時間），數值是達成它的手段。沒有可量測目標的數值無法驗證，也無法在改動後判斷是否退步
2. **玩家會找到最優解，然後只走它。** 任何「多條路等價」的設計都要驗證等價性；不等價時玩家會收斂到單一解，你設計的其他路等於沒做（`skill-trees.md` §3、`class-and-party.md` §3）
3. **隨機性要給分布。** 期望值不是體驗（`loot-and-rarity.md` §2）
4. **極端值是設計的一部分，不是例外處理。** 傷害為零、傷害為負、減傷100%、def為負、屬性溢位——這些都要在公式階段就定義行為，不是等QA報bug再補clamp
5. **數字要能顯示且能被玩家推理。** 玩家會做心算與比較；若運算順序或隱藏乘數讓「+10%攻擊」實際只帶來3%輸出，玩家會認為系統在騙人。這不是UI問題，是數值設計問題
6. **可攜性**：本Power的產出是公式與參數表，不綁引擎。實作時的型別選擇由引擎團隊決定，但精度上界會回頭限制設計（`stat-and-level-curves.md` §5）

---

## 6. 這份指引做不到什麼

- **閉環模型是簡化。** 真實遊戲有多個並行環（等級、技能點、聲望、材料、貨幣），它們互相耦合。§2的單環推導給出的是**誤差放大的量級與方向**，不是精確預測。精確預測要靠模擬（`verification-policy.md`）
- **無法判斷指數成長「多快才算太快」。** §2.3能算出倍率，但「40小時7倍」是否為問題，取決於內容authoring的假設與玩家期待。前者要使用者提供，後者要playtest（`kiro-usability-expert`）
- **§2.3的`k`不可能從第一原理算出。** 它是掉落速率、步長、擊殺時間的複合結果，必須量測。本Power給的是模型與反推路徑，不是值
