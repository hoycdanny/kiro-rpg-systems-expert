---
inclusion: auto
---

# 屬性與等級曲線

<!-- File Purpose / 本檔案用途: Stats and level/XP curves / 屬性與曲線設計指引，涵蓋衍生圖必須是 DAG、等級與 XP 曲線的封閉式解與目標時長反推、乘算屬性的組合爆炸、擊殺次數的階梯函數行為與整數／浮點精度限制。 -->

## English Summary

**Scope**: The "stats" and "growth" ends of the closed loop — how to partition stats, how to write derived relationships, how to reverse-derive level and XP curves from target playtime, how stat bonuses stack, and when numeric type precision starts constraining design.

**Key results** (`HIGH` unless noted):
- **The derived-stat graph must be a DAG** (§2.3). If `atk` boosts `crit` and `crit` boosts `atk`, solving gives `atk = (a + k₁c)/(1 − k₁k₂)`, which tends to infinity as `k₁k₂ → 1` and goes negative beyond it. **Single-point testing cannot detect this** — it tests fine at `k₁k₂ = 0.5` and explodes when a player pushes it to 0.95. This is an immediate red flag.
- **The real observable is "kills per level", not the XP requirement curve** (§3.2). With `xp_required ∝ n²` and `xp_per_kill ∝ n`, grind rises linearly with level. Flat grind requires both to grow at the same order — an explicit design decision, not a detail to leave alone.
- **Playtime reverse-derivation** (§3.3): `a/c = T / (t · N(N+1)/2)`. Worked both directions. Three premises must be checked with it: `t` must come from the damage formula (not guessed), the formula assumes 100% combat time so an activity coefficient is required (`UNVERIFIED`, must be measured), and it estimates the main-path only.
- **The same "+10 levels" is worth completely different amounts at different levels** (§3.4). Under `atk = 25L`, L10→L20 is +100% but L50→L60 is only +20%. This is a property of the curve, not the damage formula — changing formulas does not help. Consequences: level gates work early and fail late; PvP brackets need relative ranges; consistent over-levelling penalties need a level-difference correction layer.
- **Additive pools self-dilute** (§4.1) — the nth `+10%` contributes `10/(100+10(n−1))%`. Usually good (budgetable), but must be explained to players.
- **Independent multiplicative layers combinatorially explode** (§4.2) — six independent `+50%` is `1.5^6 = 11.39x`. Beyond three or four such layers, hand budgeting is impossible.
- **Stat growth is a step function** (§4.3). `dmg 100 → 109` against `HP 1000` leaves `N = 10` unchanged; `+11.2%` is needed to reach 9. So growth step size and content HP must be set together.
- **Crit chance and crit damage cannot be priced independently** (§4.4). They are mutual multipliers, so the exchange rate moves with the build. Pricing must target a stated build range. `c = 1.0` makes crit chance a completely dead stat.
- **Numeric precision** (§5): `int32` = 2,147,483,647; `float32` exact integers only to `2²⁴ = 16,777,216` (above that, damage numbers skip values). Intermediate products overflow earlier than results. Long-running accumulators must be `int64` — floats accumulate order-dependent, non-reproducible error.

**Confidence**: all derivations `HIGH`. Curve exponent choices (`p=2`, `r ∈ [1.05, 1.15]`) are `MEDIUM`. The activity coefficient and typical playtimes per genre are `UNVERIFIED`.

---

本指引處理閉環的「屬性」與「成長」兩端：屬性怎麼切、衍生關係怎麼寫、等級與XP曲線怎麼從目標遊玩時長反推、屬性加成怎麼疊、以及數值型別精度何時會回頭限制設計。

傷害公式對曲線的約束（尺度不變性條件）見`damage-formulas.md` §5；曲線在閉環中造成的指數放大見`rpg-general.md` §2.3。

---

## 1. 屬性設計

### 1.1 屬性的數量成本

每多一個主屬性，設計與驗證面積都會放大：build組合數上升、平衡矩陣的維度上升、UI要多一列、每件裝備的詞綴池要多一項。所以屬性數量要是**刻意的預算決定**，不是「多幾個比較豐富」。

### 1.2 屬性必須在「種類」上不同，不只在數值上不同

判定測試：

```
若屬性 X 在所有 build 中都能被其他屬性的線性組合取代，
則 X 不是一個屬性，是另一個屬性的別名 → 應該合併。
```

例：「攻擊力」與「傷害加成%」若都只是線性放大同一個輸出，且沒有任何機制只吃其中一個，它們就是同一個屬性。要讓它們真的不同，必須存在**至少一個機制對兩者反應不同**（例如某技能只吃基礎攻擊力、或百分比加成不套用在DoT上）。

### 1.3 屬性應該對某個build是首選、對某個build是次選

一個對所有build都同等重要的屬性，等於基礎數值（該直接內建在等級成長裡）；一個對所有build都不重要的屬性，是trap（浪費裝備詞綴位與玩家決策）。判定方法與技能樹節點相同，見`skill-trees.md` §3。

---

## 2. 主屬性與衍生屬性

### 2.1 單向映射

```
主屬性（STR/DEX/INT/VIT…）→ 衍生數值（atk / crit / HP / def …）
```

映射寫成明確的函數表，例如`atk = 2·STR + 0.5·DEX`。這張表是規格的一部分，會被引擎團隊、QA、模擬腳本三方引用，所以要有唯一版本。

### 2.2 衍生鏈必須是DAG

**主屬性 → 衍生數值 → 最終輸出的有向圖不可以有環。**

### 2.3 有環會發生什麼：線性輸入產生無界輸出

假設有人把`atk`與`crit`互相耦合（`atk`提升`crit`、`crit`又回頭提升`atk`）：

```
atk  = a + k₁·crit
crit = c + k₂·atk

代入：atk = a + k₁(c + k₂·atk)
     atk(1 − k₁k₂) = a + k₁c
     atk = (a + k₁c) / (1 − k₁k₂)
```

這個式子在`k₁k₂ → 1`時**趨於無限大**，在`k₁k₂ > 1`時變成負值（或在迭代式實作中直接不收斂）。

後果：`k₁`或`k₂`上一個微小的authoring調整，在接近`k₁k₂ = 1`時會造成任意大的輸出變化。**而且單點測試看不出來**——你在`k₁k₂ = 0.5`測試一切正常，玩家用某個裝備組合把它推到0.95，戰力就爆炸。

實務規則：

1. 衍生圖畫出來，確認無環
2. 若設計上真的需要互相增益（例如「攻速提升傷害、傷害提升攻速」的機制），把它做成**單次結算**（用結算前的值計算，不迭代），並在規格中明確寫「不遞迴」
3. 任何「A提升B、B提升A」的提案都要先算`k₁k₂`的上界

信心等級：`HIGH`（線性方程的極點，可自行驗算）。

---

## 3. 等級與經驗曲線

### 3.1 兩種曲線家族

```
冪次（polynomial）： xp(n) = a·n^p
    p=1 累積 = a·N(N+1)/2
    p=2 累積 = a·N(N+1)(2N+1)/6

等比（geometric）：   xp(n) = a·r^(n−1)
    累積 = a·(r^N − 1)/(r − 1)
```

範例（可自行驗算）：

```
p=2, a=50, N=50：
    Σn² = 50·51·101/6 = 42,925
    累積 = 50 × 42,925 = 2,146,250

r=1.12, a=100, N=50：
    1.12^50 ≈ 289.0
    累積 = 100 × (289 − 1)/0.12 = 240,000
    第50級單級成本 = 100 × 1.12^49 ≈ 25,803
    ⟹ 末級成本是首級的 258 倍
```

選擇建議：等級上限低（≤60）時冪次`p=2`的陡度通常足夠且數字可讀；等級上限高或要明顯的「後期變慢」時用等比，但`r`要壓在1.05–1.15之間，因為`r=1.2`在N=50時末級是首級的`1.2^49 ≈ 7,584`倍（實質不可完成）。

信心等級：公式與算例`HIGH`；`p=2`與`r∈[1.05,1.15]`的建議是設計慣例，`MEDIUM`。

### 3.2 真正的觀察量是「每級要打幾隻」

XP需求曲線單獨看沒有意義——玩家感受到的是`每級所需擊殺數`：

```
kills(n) = xp_required(n) / xp_per_kill(n)

若 xp_required = a·n²、xp_per_kill = c·n：
    kills(n) = (a/c)·n     ← 線性上升的grind

a=50, c=5（a/c=10）：
    kills(10) = 100
    kills(50) = 500        ← 50級每級要打5倍的怪
```

**若要「每級擊殺數固定」，`xp_per_kill`必須與`xp_required`同階成長**（兩者都`∝n^p`，或都等比且`r`相同）。否則grind會隨等級單向上升或下降。這是個明確的設計決定，不是可以放著不管的細節。

信心等級：`HIGH`。

### 3.3 從目標遊玩時長反推係數（最實用的一節）

```
總擊殺數 = Σ kills(n) = (a/c) · N(N+1)/2
總時間 T = t · (a/c) · N(N+1)/2          t = 每次擊殺平均秒數

⟹ 反推：a/c = T / (t · N(N+1)/2)
```

正算範例：

```
t=15s、a/c=10、N=50
總擊殺 = 10 × 1275 = 12,750
總時間 = 12,750 × 15 = 191,250 s = 53.1 小時
```

反推範例（目標40小時到滿級）：

```
T = 144,000 s、t = 15 s、N = 50
a/c = 144,000 / (15 × 1275) = 7.53
驗算：7.53 × 1275 × 15 = 143,986 s ≈ 40.0 小時 ✓
```

三個必須一併檢查的前提：

1. **`t`（每次擊殺秒數）來自傷害公式**，不是獨立猜的。`t`要用`damage-formulas.md` §4的N乘以每次攻擊間隔算出來
2. **這條算式假設玩家100%時間在打怪**。實際要乘一個活動係數（移動、對話、整理背包、死亡復活）。若估60%在戰鬥，時長要除以0.6 → 上例的53.1小時實際是88.5小時
3. **這是主線最短路徑的估計**。有支線時rusher與completionist的差距見`quest-and-progression.md` §3

信心等級：反推式`HIGH`；活動係數（60%這類）`UNVERIFIED`，必須用實測校準。

### 3.4 同樣的「+10級」在不同等級價值完全不同

```
atk = 25L：
    L10 → L20：atk 250 → 500，+100%
    L50 → L60：atk 1250 → 1500，+20%
```

**冪次成長下，同樣的絕對等級差在高等級的相對價值遞減**。這是曲線的性質，換傷害公式不會改善（`damage-formulas.md` §4.3）。

一般結論：`atk ∝ L^q`時，`atk(L+Δ)/atk(L) = (1+Δ/L)^q`對L遞減，任何`q > 0`都一樣。**唯一能讓「每級價值恆定」的是指數成長**：

```
atk = A·b^L  ⟹  atk(L+Δ)/atk(L) = b^Δ   ← 與L無關
```

但指數成長會很快撞上數值上界（§5）：`b=1.1`在L=250時是`1.1^250 ≈ 2.2×10^10`，已超過int32。

實務後果：

- **等級門檻在前期有效、後期失效**。用「等級≥X」gating後期內容的效果會越來越弱（`quest-and-progression.md` §2）
- **PvP分級要用相對區間**（例如±10%等級）而非固定級距，否則低等級的同樣級距壓迫感遠大於高等級
- 若要「越級打怪」有一致的懲罰，需要`damage-formulas.md` §6.3的等級差修正層，而不是靠曲線

信心等級：`HIGH`。

### 3.5 越級的XP遞減是必要的阻尼

若高等級玩家可以回頭刷低等級怪並取得全額XP／掉落，`rpg-general.md` §2.3的指數成長會被加速（擊殺時間趨近0而獎勵不變）。標準阻尼是讓獎勵隨等級差遞減：

```
xp_gain = xp_base(mob) × g(L_player − L_mob)，g 遞減且在大差距時趨近 0
```

同樣的遞減要套用在掉落上，否則玩家會用「秒殺低階怪」刷高階掉落。這是掉落與XP兩條線都要處理的同一個漏洞。

---

## 4. 屬性加成的疊加

運算順序的定義見`rpg-general.md` §4.1（那份是全系統唯一的順序定義，本節只講各層的數值行為）。

### 4.1 加算池會互相稀釋

同一個加算池內，第n個`+10%`的實際邊際貢獻：

```
邊際 = 10 / (100 + 10(n−1)) %

n=1  → 10.0%
n=5  → 10/140 = 7.14%
n=10 → 10/190 = 5.26%
```

這是自帶的遞減報酬，通常是好事（可預算、不爆炸）。但要對玩家說明，否則「我加了10個+10%為什麼沒有+100%」會被當成bug。

### 4.2 獨立乘算層會組合爆炸

```
6 個獨立的 +50% 乘算：1.5^6 = 11.39 倍
```

所以**獨立乘算的來源必須可列舉且數量受控**。每新增一個獨立乘算來源，都要重新檢查總戰力上界。若一個系統有超過三、四個獨立乘算層，實質上已經無法用手算預算，只能靠模擬（`verification-policy.md` §2.6）。

信心等級：`HIGH`。

### 4.3 屬性成長是階梯函數，不是連續的

即使屬性連續成長，玩家感受到的「擊殺次數」是離散的：

```
dmg = 100, HP = 1000 → N = 10
+9% 傷害 → 109 → N = ceil(1000/109) = 10   ← 完全無感
需 dmg > 1000/9 = 111.1，即 +11.2% 才會變成 9 下
```

門檻公式見`damage-formulas.md` §0.2。設計後果：

- 對付**低擊殺次數**的目標（雜兵3–5下），小幅屬性成長常常完全無感 → 若成長感是設計目標，雜兵的HP要足夠高，或成長步長要足夠大
- 對付**高擊殺次數**的目標（boss數十下），屬性成長是平滑可感的 → 這是「boss戰讓人感覺變強」的數學原因
- 若要讓每次成長都有感，需要讓成長步長`≥ 1/(N−1)`，而N由內容決定 → **成長步長與內容HP設計必須一起定**

信心等級：`HIGH`。

### 4.4 暴擊率與暴擊傷害不能各自獨立定價

```
E[dmg] = base × (1 + c·(m − 1))       c = 暴擊率, m = 暴擊倍率

∂E/∂c = base·(m − 1)     ← 暴擊率的價值 ∝ 暴擊倍率
∂E/∂m = base·c           ← 暴擊倍率的價值 ∝ 暴擊率
```

兩者互為乘數，所以**交換率會隨build移動**：

```
c=0.2, m=2.0（期望倍率 1.20）
    +10% 暴擊率 → 1.30，+8.33%
    +0.5 暴擊倍率 → 1.30，+8.33%      ← 兩者等價

c=0.5, m=2.0（期望倍率 1.50）
    +10% 暴擊率 → 1.60，+6.67%
    +0.5 暴擊倍率 → 1.75，+16.7%      ← 暴擊倍率的相對價值變成 2.5 倍
```

實務規則：

1. **不要用固定的「1%暴擊率＝X點屬性」定價**，那只在某一個特定build點上正確
2. 定價要對著**目標build區間**做，並明確寫出該區間（例如「本表假設暴擊率在20–40%」）
3. `c = 1.0`（100%暴擊）之後暴擊率是**完全死屬性**。若不希望出現死屬性，就要有上限外的轉換（例如超額暴擊率轉為暴擊倍率），或直接把暴擊率硬上限設在1.0以下並說明
4. 暴擊率與暴擊倍率是天然的synergy pair，會誘導玩家極端化。若不希望，把其中一者的來源數量壓低

信心等級：`HIGH`（微分與算例可驗算）。

### 4.5 遞減報酬要用一致的機制實作

若要為多個屬性加遞減報酬，用**同一個變換**（推薦ratio型`value = x/(x+k)`或它的EHP等價形式），而不是每個屬性各自寫一套上限與分段。理由：

- 單一變換可審計、可預算、可在模擬中一併驗證
- 分段折線（例如「前100點1:1、之後1:0.5」）會產生breakpoint，玩家會精算到折點停手，等於你設計了一個隱形的最優解

減傷來源折算成def點數的做法見`damage-formulas.md` §3.4。

---

## 5. 數值型別精度：什麼時候它會限制設計

這些是IEEE-754與整數表示範圍的事實，不是引擎差異。

| 型別 | 可精確表示的整數上界 | 備註 |
|------|--------------------|------|
| `int32` | 2,147,483,647（≈2.15×10⁹） | 超過即溢位（多數語言為未定義或環繞） |
| `float32` | 2²⁴ = 16,777,216 | 超過後**間距變2、再變4**，數字會跳號 |
| `int64` | 9.22×10¹⁸ | |
| `float64` | 2⁵³ ≈ 9.01×10¹⁵ | |

信心等級：`HIGH`（IEEE-754與二補數表示的定義）。

### 5.1 三個實際會踩到的地方

**一、指數成長的等級曲線會撞上界。** `atk = A·b^L`時：

```
b=1.10, L=250 → 1.1^250 ≈ 2.2×10¹⁰   ← 超過 int32
b=1.15, L=200 → 1.15^200 ≈ 1.4×10¹²  ← 超過 int32，且 float32 早已失去整數精度
```

若設計上要「數字越來越大」的爽感（放置類常見），**必須一開始就用int64或double，並且顯示層做單位縮寫**。事後改型別會影響存檔格式（那是`kiro-game-systems-expert`的存檔遷移問題）。

**二、float32下傷害數字會跳號。** 傷害超過16,777,216後，`float32`只能表示偶數，玩家會看到「20,000,000」與「20,000,002」之間沒有中間值。這在高倍率build常見，且會被誤報為bug。

**三、中間值溢位比結果溢位更早發生。** `atk × HP`這類乘積在最終結果落在範圍內時，中間值仍可能溢位（例如`int32`下`50,000 × 50,000 = 2.5×10⁹`已溢位）。乘除混合的公式要指定運算順序與中間型別。

### 5.2 長期累加器一律用整數

「總造成傷害」「累積XP」「總擊殺數」這類單向累加的量若用浮點，會隨累加次數累積相對誤差，而且誤差不可重現（順序相依）。用`int64`。這也讓模擬結果與遊戲內數字可以對得上（`verification-policy.md` §3）。

### 5.3 本節的邊界

**各引擎的實際型別與序列化精度以官方文件為權威**，且會隨版本變動（例如某些引擎的`float`在腳本層實際是64-bit）。本指引只斷言IEEE-754與整數表示範圍這類語言／硬體層的事實；「在Unity該用什麼型別、DataTable怎麼存」交給對應引擎團隊。

---

## 6. 這份指引做不到什麼

- **無法決定屬性該有幾個、叫什麼名字。** 那與遊戲主題與受眾有關，本指引只提供合併判定（§1.2）與trap判定的方法
- **無法決定「多久滿級才算對」。** §3.3是換算工具；目標時長本身是使用者的產品決定。各類型的典型時長屬`UNVERIFIED`
- **活動係數（玩家有多少時間真的在戰鬥）無法推導**，必須實測。用推測值算出的時長會系統性低估
- **不涵蓋各引擎的型別實作細節**（§5.3）
