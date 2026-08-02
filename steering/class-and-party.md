---
inclusion: auto
---

# 職業與隊伍

<!-- File Purpose / 本檔案用途: Classes, party roles and multiplayer scaling / 職業與隊伍指引，涵蓋角色需求比與人口比不匹配造成的閒置率計算、職業落差的容忍門檻、內容組成即平衡權重、以及多人縮放的 1/N² 難度衰減與四種修正手段。 -->

## English Summary

**Scope**: The numeric consequences of class differentiation and party composition — **idle rates caused by role demand not matching player population** (§2), **avoiding a single best class** (§3), and **multiplayer difficulty scaling** (§4).

**Relationship to `skill-trees.md`**: that file handles choices *within* one character; this one handles differences *between* characters. Both use the same trap/mandatory judgement framework, with archetypes swapped for classes.

**Key results** (`HIGH` unless noted):
- **Class identity test** (§1): if class X's output can be replaced by a linear scaling of class Y in *every* content scenario, they are one class with two art sets. At least one scenario must **reverse their ranking**. Note that choosing a differentiation axis *is* choosing which balance problem to solve — introducing the tank/healer/DPS axis simultaneously introduces the matchmaking arithmetic below, which is not a detail to postpone.
- **Idle rate is computable** (§2): `teams = min_r(f_r·P/n_r)`, `utilisation_r = min_s(f_s/n_s)/(f_r/n_r)`. At a 15/15/70 population with 1 tank/1 healer/3 DPS, **25% of all players cannot join a party at any given moment** (= 35.7% of DPS players). This is not a matchmaker implementation problem; it is arithmetic, and no better matchmaker resolves it. **Counterintuitively, smaller parties are worse**: 1/1/2 pushes idle DPS from 25% to 40%. Zero idle requires `f_r ∝ n_r` — verified: `f = [0.20, 0.20, 0.60]` with `n = [1, 1, 3]` gives 100% utilisation for all roles.
- The same arithmetic applies to **fixed parties** in another form (§2.4): 8 classes, 4 party slots, 2 mandatory → `C(6,2) = 15` real choices, not `C(8,4) = 70`. A mandatory class is a mandatory node; handle it the same way.
- **PvE and PvP tolerances differ by an order of magnitude** (§3.2). PvE compares against content (an absolute threshold), so 10% behind does not make a class unplayable. PvP compares against other players, and **in a deterministic damage race any positive gap is a 100% win rate**: a 5% DPS edge wins with 4.8% HP remaining, a 1% edge wins with 1.0% remaining. What makes win rate continuous is randomness and player skill variance, not the size of the gap. So the PvP standard cannot be "gap under X%"; it must be **class gap < within-class player skill variance**, and that requires telemetry to calibrate.
- **Content composition *is* the balance weight** (§3.3 — most often missed). If A leads by 30% on trash and B leads by 30% on bosses, with content that is 80% trash / 20% boss, A's weighted value is 1.24 vs B's 1.06 — **A leads overall by 17%**. "Each has a specialty" is not balance. To actually balance, B would need to lead by **120%** on bosses. Three consequences: content composition is a balance parameter that must be versioned and rechecked on change (adding one large farming dungeon can flip the entire class ranking); specialisation magnitude must be inversely proportional to scenario weight; and if you do not want to manage this, do not use scenario specialisation as your primary differentiation axis.
- **Pets and summons invisibly inflate a class's budget** (§3.4): 40% pet output means the class's real output budget is 1.4x, and it does not appear on the stat sheet. Same for clones, totems and mines.
- **Linearly scaling boss HP for N players barely changes TTK but drops difficulty sharply** (§4.1). `N·H/(N·d) = H/d`, so TTK is unchanged — but difficulty comes from failure probability, and three independent factors reduce it at once: per-player incoming damage falls as `1/N` while survival resources are per-player; "at least one player succeeds" rises from 70% at N=1 to **99.76% at N=5**; and the failure condition shifts from "one player down" to "everyone down". Hence "roughly `1/N²`" — a heuristic simplification (`MEDIUM`); the true exponent lies between 1 and 2 depending on encounter mechanics.
- **Four corrections** (§4.2): superlinear HP, boss output scaling with N, per-player mechanics, and all-must-succeed. The recommendation (`MEDIUM`) is **boss output scaling plus a few per-player mechanics** — HP alone makes fights longer rather than harder. All-must-succeed overcorrects (`0.7^5 = 16.8%`) and can only be used sparingly.
- **Scaling basis matters** (§4.3): scaling to the party cap punishes short-handed groups so players will demand full parties; scaling to actual headcount may let players deliberately under-man. **Both directions must be verified** with a clear-rate curve across `N = 1…N_max`, checked for monotonicity.

**Confidence**: all derivations and tables are `HIGH`. The 15/15/70 population ratio is `UNVERIFIED` — it varies by game, market and era, and idle rates computed from a guessed ratio are only an order-of-magnitude reference. Acceptable PvP class gap is `UNVERIFIED` and cannot be derived from first principles.

---

本指引處理職業分工與隊伍組成的數值後果：**角色需求比與玩家人口比不匹配造成的閒置**（§2）、**避免單一最優職業**（§3）、以及**多人內容的難度縮放**（§4）。

`class-and-party`與`skill-trees.md`的分工：技能樹處理「同一個角色內的選擇」，本指引處理「角色之間的差異」。兩者用同一套trap／mandatory判定邏輯（`skill-trees.md` §2–§4），只是把archetype換成職業。

---

## 1. 職業必須在「種類」上不同

與屬性的判定相同（`stat-and-level-curves.md` §1.2）：

```
若職業 X 的輸出在所有內容情境下都能被職業 Y 的線性縮放取代，
則 X 與 Y 是同一個職業的兩套美術。
```

「兩個都是單體物理輸出，只是動畫與數值不同」的職業，必然有一個較優，另一個成為死職業。要讓職業真的不同，必須存在**至少一種內容情境使它們的排序反轉**（§3.3）。

### 1.1 三個常見的差異軸

| 軸 | 例子 | 平衡難度 |
|----|------|---------|
| 目標數（單體 vs 群體） | 爆發單體 vs 範圍清場 | 中（由內容組成決定，見§3.3） |
| 時間結構（爆發 vs 持續） | 短窗高輸出 vs 平穩輸出 | 高（爆發在有時限的戰鬥中價值不同） |
| 承擔角色（輸出／承傷／支援） | 坦／補／輸出 | 高（會引發§2的配對問題） |

**選擇差異軸即選擇了要解決的平衡問題。** 引入「承擔角色」這一軸就同時引入了配對數學，這不是可以之後再處理的細節。

---

## 2. 角色需求比與人口比不匹配 → 可計算的閒置率

### 2.1 推導

設玩家人口中角色`r`的比例為`f_r`、隊伍中角色`r`的需求數為`n_r`、玩家總數`P`：

```
可組成的隊伍數 = min_r ( f_r · P / n_r )

角色 r 的使用率 = 隊伍數 · n_r / (f_r · P)
                = min_s(f_s/n_s) / (f_r/n_r)
```

**瓶頸角色**是`f_r/n_r`最小的那一個。

### 2.2 具體後果

以坦15%／補15%／輸出70%的人口比（**`UNVERIFIED`——這是產業印象值，必須用自家數據校準**）計算：

| 隊伍組成 | 隊伍數 | 坦使用率 | 補使用率 | 輸出使用率 | 閒置輸出（占總人口） |
|---------|--------|---------|---------|-----------|-------------------|
| 1坦/1補/3輸出 | 0.150P | 100% | 100% | **64.3%** | **25.0%** |
| 1坦/1補/2輸出 | 0.150P | 100% | 100% | **42.9%** | **40.0%** |
| 1坦/1補/4輸出 | 0.150P | 100% | 100% | **85.7%** | **10.0%** |

1坦/1補/3輸出下：**25%的玩家（＝35.7%的輸出職業玩家）在任何時刻都無法組進隊伍。** 這不是配對系統的實作問題，是組成比與人口比的算術結果——換再好的matchmaker也解不掉。

而且注意**縮小隊伍反而更糟**：1/1/2把閒置輸出從25%推到40%，因為每隊能吸收的輸出更少。

### 2.3 零閒置的條件

```
所有角色使用率 = 100%  ⟺  f_r ∝ n_r
```

驗算：`f = [0.20, 0.20, 0.60]`、`n = [1, 1, 3]` → 三個角色使用率皆100%、隊伍數0.20P、無人閒置。

所以四種修正手段：

| 手段 | 機制 | 代價 |
|------|------|------|
| 調整隊伍組成使`n_r ∝ f_r` | 上例改成1/1/4較接近 | 內容設計要能容納更多輸出 |
| 提高稀缺角色的人口比 | 稀缺角色獎勵、更好的單人體驗、降低操作門檻 | 需要持續投入，且效果延遲 |
| 彈性角色 | 一個職業可切換擔任兩種角色 | 平衡面積變大（每個職業要平衡兩套） |
| 取消固定角色 | 所有人都能組（`隊伍數 = P/S`，結構上零閒置） | 失去角色分工帶來的戰術深度 |

信心等級：推導與表格`HIGH`（可自行驗算）；**人口比15/15/70屬`UNVERIFIED`**——它會隨遊戲、市場、時期變動，只能當起始值。

### 2.4 這條數學也適用於非配對情境

固定隊伍（玩家自己控制全隊）沒有配對問題，但同一個算術仍以另一種形式出現：**如果隊伍上限4人而遊戲有8個職業，且有2個是必帶的，那實際的隊伍選擇只有`C(6,2) = 15`種**，而非`C(8,4) = 70`種。必帶職業＝`skill-trees.md` §4的mandatory node，處理方式相同（折進基礎或給它一個取捨）。

---

## 3. 避免單一最優職業

### 3.1 判定沿用技能樹的框架

把`skill-trees.md` §2的`rel(i, A)`裡的「節點」換成「職業」、「archetype」換成「內容情境」：

```
rel(職業 c, 情境 S) = v(c, S) / max_c' v(c', S)

健康：argmax_c v(c, S) 會隨 S 改變
死職業：對所有 S，rel(c, S) < θ
必帶職業：在所有情境的最優隊伍中 pick rate > φ
```

### 3.2 PvE與PvP的容忍度差一個量級

**PvE的比較對象是內容**（絕對門檻）：只要職業能通過內容，落後10%不會讓它無法遊玩。落差的實際影響取決於內容是對著最優職業還是中位職業調校（同`skill-trees.md` §3.4）。

**PvP的比較對象是其他玩家**（相對），而純輸出競賽下任何優勢都近乎決定性：

```
雙方HP相同，A的DPS比B高 5%：
A擊殺B所需時間 = H/d_A
同時間內B造成 = H/1.05 = 0.952H
⟹ A以 4.8% 剩餘HP獲勝

高 1% → A以 1.0% 剩餘HP獲勝
```

**在確定性的傷害競賽中，勝負是落差的階梯函數——任何正的落差都是100%勝率。** 讓勝率變成連續函數的是隨機性與玩家技巧差異，不是落差本身的大小。

所以PvP的平衡標準不能是「落差要小於X%」，而是：

```
職業間落差 < 同職業玩家間的技巧變異
⟹ 「用喜歡的職業打得好」勝過「用最強職業打得差」
```

這個判準需要遙測（同職業玩家輸出的分位距）才能校準。**判準本身是結構性的（`MEDIUM`），具體數值屬`UNVERIFIED`且無法從第一原理推導。**

### 3.3 情境專精只有在內容組成配合時才平衡（最常被漏掉的一點）

假設A擅長雜兵、B擅長boss，兩者各在自己的情境領先30%。若內容是80%雜兵、20%boss：

```
A的加權價值 = 0.8×1.3 + 0.2×1.0 = 1.24
B的加權價值 = 0.8×1.0 + 0.2×1.3 = 1.06
⟹ A整體領先 17%
```

**「各有擅長」不等於平衡——內容組成就是權重。** 要真正平衡，弱權重情境的優勢必須放大到補足權重差：

```
0.8×1.0 + 0.2×x = 1.24  ⟹  x = 2.2
⟹ B在boss上必須領先 120%，才能補足A在雜兵上領先 30%
（因為boss只占20%的內容，權重是雜兵的1/4）
```

實務推論：

1. **內容組成是一個平衡參數**，要寫進規格並在改動時重新檢查。加了一個大型刷怪副本就可能翻轉整個職業排序
2. 專精的優勢幅度要與情境權重成反比。稀有情境的專精必須非常強才有意義——但太強又會讓那個情境變成「必帶某職業」
3. 若不想處理這個問題，就不要用「情境專精」當主要差異軸（改用§1.1的其他軸）

信心等級：`HIGH`（加權平均的算術，可自行驗算）。

### 3.4 寵物／召喚物會隱形放大職業預算

若寵物輸出等於主人的40%，該職業的實際輸出預算是`1.4×`。這在屬性表上看不到（寵物有自己的數值），所以常被漏算。

檢查方式：**把寵物輸出計入職業的總輸出後再做§3.1的判定**。同樣適用於分身、圖騰、地雷這類延遲／持續來源。

---

## 4. 多人內容的難度縮放

### 4.1 只把敵人HP線性放大會讓難度大幅下降

設`N`名玩家、每人輸出`d`、敵人HP從`H`放大到`N·H`：

```
擊殺時間 = N·H / (N·d) = H/d      ← TTK不變 ✓
```

TTK不變看似正確，但難度來自「會不會失敗」而非「打多久」，而失敗機率被三個獨立因素同時降低：

**(a) 每人承受的傷害 ∝ 1/N。** 單體boss輸出`D`不變，透過仇恨轉移或隨機選目標攤在N人身上 → 每人平均承受`D/N`。玩家的生存資源（HP、治療、減傷）是每人各自的 → 生存餘裕隨N線性上升。

**(b) 「至少一人成功」的機制幾乎不會失敗。** 需要有人打斷／閃避／攜帶物件的機制，成功率從`s`變成`1 − (1−s)^N`：

```
s = 0.7：
N=1 → 70.0%
N=2 → 91.0%
N=3 → 97.3%
N=5 → 99.76%
```

單人時30%會失手的機制，5人時幾乎不可能失敗。

**(c) 失敗條件從「1人倒下」變成「全員倒下」。** 有復活機制時，個別失誤可被隊友補救。

三者都是獨立的減難因素，所以**難度下降快於`1/N`**。「約`1/N²`」是把(a)與(b)/(c)合起來的簡便說法：實際指數落在1到2之間，取決於遭遇戰的機制組成。

信心等級：(a)與(b)的算式`HIGH`；「約`1/N²`」是啟發式簡化，`MEDIUM`——實際值必須靠模擬或實測（`verification-policy.md` §2.7）。

### 4.2 四種修正手段

| 手段 | 做法 | 副作用 |
|------|------|--------|
| 超線性HP | `HP ∝ N^a`，`a > 1` → `TTK ∝ N^{a−1}` | 戰鬥變長，`a`過大時人多反而更難湊人 |
| 敵人輸出隨N縮放 | `D ∝ N` → 每人承受量恆定，抵銷(a) | 需要仇恨與治療模型跟著調 |
| per-player機制 | 每個人都必須各自處理某件事 → (a)與(b)同時失效 | 對人數少時可能過難，要分級 |
| 全員必須成功 | 成功率變`s^N`（`s=0.7, N=5 → 16.8%`） | **過度矯正**，人越多越難，只能極少量使用 |

實務建議：**用「敵人輸出隨N縮放」加「少量per-player機制」**，避免只調HP。單靠超線性HP會讓戰鬥拖長而不是變難。

信心等級：機制與算式`HIGH`；組合建議`MEDIUM`。

### 4.3 縮放要以實際人數還是隊伍上限為準

若以隊伍上限縮放（不論實際到場幾人），缺人的隊伍會面對超出比例的難度 → 玩家會嚴格要求滿人。若以實際人數縮放，玩家可能刻意減員以觸發更容易的版本（若§4.1的減難因素仍在，少人反而更難；若修正過度，少人反而更容易——**兩個方向都要驗證**）。

檢查項：以`N = 1 … N_max`跑一次通關率模擬，確認曲線單調且落在目標區間（規格見`verification-policy.md` §2.7）。

---

## 5. 交給模擬的部分

1. **各職業在各內容情境下的輸出／生存**（`v(c, S)`矩陣）→ §3.1的判定
2. **加權後的整體職業價值**，權重＝內容組成 → §3.3
3. **各人數下的通關率** → §4.3的單調性檢查
4. **配對閒置率**：§2.2是穩態算術，實際還受上線時間分布影響（同時在線的角色比例可能與整體人口比不同）→ 需要按時段模擬

規格格式見`verification-policy.md` §2.6與§2.7。

---

## 6. 這份指引做不到什麼

- **無法預測玩家人口比。** §2.2的15/15/70是`UNVERIFIED`起始值。真實比例取決於各角色的操作難度、單人體驗、社群文化，只能實測。**用推測的人口比算出的閒置率只能當量級參考**
- **無法判斷「當坦克好玩嗎」。** 稀缺角色的人口比可以靠獎勵拉高，但如果那個角色玩起來有壓力（要負責、被責怪），獎勵的效果有限。這是體驗問題（`kiro-usability-expert`）
- **無法從第一原理算出PvP的可接受落差。** §3.2給的是判準結構，數值需要遙測
- **不涵蓋配對系統的實作。** 排隊演算法、跨區配對、延遲考量屬`kiro-mmo-netcode-expert`與引擎團隊
- **不涵蓋社交因素。** 公會、固定隊、朋友一起玩會大幅改變§2的配對數學，而這無法用人口比模型描述
