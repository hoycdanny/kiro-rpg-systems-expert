---
inclusion: auto
---

# 掉落與稀有度

<!-- File Purpose / 本檔案用途: Drop rates and rarity ladders / 掉落機率與稀有度指引，涵蓋期望取得時間、幾何分布長尾的與掉率無關性、巢狀表的除法陷阱、保底機制的期望值代價、套裝收集的 coupon collector 低估、以及對 P90 玩家 authoring 難度的原則。 -->

## English Summary

**Scope**: The "drops" link of the closed loop — loot table structure, expected acquisition time, **the geometric distribution's long tail**, rarity ladders, and the mathematical cost of pity mechanics.

**Core position**: **Expected value is not player experience; the distribution is.** Designs that only cite expected drop rates systematically understate the source of player frustration, and the amount understated is exactly computable.

**Key results** (all `HIGH`, hand-verifiable):
- **The tail's shape is independent of the drop rate** (§2.2 — the most important section here). Since `ln(1−p) ≈ −p` for small `p`, `n_q / E[X] ≈ −ln(1 − q)`: **median 0.693x, P90 2.303x, P99 4.605x, P99.9 6.908x, for any `p` whatsoever.** Whether the rate is 1%, 0.1% or 0.001%, 10% of players spend over 2.3x the expected time. Changing the rate translates the tail; it does not reshape it.
- Restated as player share: `P(X > k/p) ≈ e^{−k}` — **13.5% of players hit 2x expected, 4.98% hit 3x, 0.67% hit 5x.** So "I farmed three times the average and got nothing, this must be a bug" is mathematically the normal outcome for 1 player in 20. Three operational consequences follow: the community *will* allege the rate was changed and the complainants' observations are real; do not author difficulty against the mean; and support/ops must be able to query an individual player's actual kill count, or "unlucky" cannot be distinguished from "actually broken".
- **Nested tables: the division trap** (§3.3 — the most common practical error). `P(specific item) = P(tier)/M`. With a 0.128% legendary tier and 20 items in it, the designer sees "0.128%, 4.34 hours" while the player experiences **86.8 hours expected, 200 hours at P90, 400 at P99** for the specific sword they want. Any nested loot spec **must** state the specific-item probability and time, not just the tier.
- **`R` is a high-leverage parameter** (§3.1). A five-tier geometric ladder at `R=5` gives a 0.128% top tier (781 kills, 4.34 h at 20 s/kill). Moving `R` from 4 to 6 multiplies the top tier's expected time by **4.56x**. Choose `R` deliberately; derive it from the target acquisition time rather than picking tiers and `R` and seeing what happens.
- **Pity is almost free** (§5.2). The expected-value cost of a hard pity at K exactly equals the tail probability it cuts: `relative reduction = (1−p)^K = P(X > K)`. Pity at P90 raises the effective rate by only ~10% (1% → 1.11%), and that can be compensated by lowering the base rate to `p·(1 − (1−p)^K)`. **Omitting pity is usually not a tradeoff, it is an oversight.**
- **Set collection is a coupon collector problem** (§6). Expected kills are `(m/p)·H_m`, not `m/p` — an underestimate of 2.28x at m=5, 3.60x at m=20, 4.50x at m=50. The **last item alone** costs `m/p` (the first costs `1/p`), so "stuck on the final piece" is arithmetic, not psychology. Going from a 5-piece to a 10-piece set multiplies completion time by 2.57x, not 2x.
- **Author difficulty against the P90 player, not the mean** (§4.2). This is a design rule *derived* from the tail rather than a convention: if content assumes the player already holds X with expected acquisition time E, 10% of players only get X at 2.3E. So the content must be completable without X, or X's acquisition must be pity-bounded.
- **Rarity must not scale power geometrically** (§4.1, `MEDIUM`). A five-tier `R=5` ladder spans 625x in rarity; if legendaries were 20x stronger, the long tail becomes a hard wall for 10% of players. Prefer "better suited to this build" over "simply stronger".

**Also covered**: single weighted table vs nested table tradeoffs (§1.1), multiple rolls per kill (`1 − (1−p)^N`, never `N·p`) (§1.2), mandatory over-level decay on drops (§1.3), soft pity which has no closed form and must be simulated (§5.4), duplicate-to-shard conversion which turns an unbounded tail into a deterministic bound (§5.3).

**When simulation is actually needed** (§7): drops are the most hand-computable part of this Power, so most drop questions need no simulation. Only three cases do — soft pity, complex interacting sources, and the closed loop itself. When simulating, **you must actually sample**; substituting expected values deletes the very tail you are trying to verify.

**Confidence**: all distribution math is `HIGH`. `R = 5` and the rarity-vs-power guidance are `MEDIUM`. Player tolerance for wait time is `UNVERIFIED` and deliberately not given a baseline.

---

本指引處理閉環的「掉落」環節：掉落表結構、期望取得時間、**幾何分布的長尾**、稀有度階梯、保底機制的數學代價。

核心立場：**期望值不是玩家體驗，分布才是。** 只給期望掉率的設計會系統性低估玩家的挫折來源，而低估的量是可精確計算的（§2.2）。

掉落速率如何回頭放大整個系統見`rpg-general.md` §2.3；掉落作為變現手段（抽卡期望成本、付費繞道）屬`kiro-economy-balancing-expert`，本指引只處理掉落作為戰力來源。

---

## 1. 掉落表結構

### 1.1 兩種結構與各自的陷阱

**A. 單層加權表**：一次roll，各物品有權重。

```
P(item_i) = w_i / Σw
```

優點：機率直接可讀。缺點：新增物品會稀釋所有既有物品的機率（加一件傳說裝，所有其他物品的掉率都變動）。

**B. 巢狀表**：先roll稀有度，再roll該稀有度內的物品。

```
P(特定物品) = P(稀有度) × 1/M
                              M = 該稀有度內的物品數
```

優點：稀有度階梯與物品池可獨立維護。**陷阱：設計者常常只看`P(稀有度)`就下結論**，忘了除以`M`。這是實務上最常見的掉落設計錯誤，量化見§3.3。

### 1.2 每次擊殺多次獨立roll

```
P(至少一次) = 1 − (1 − p)^N
```

`N`次roll每次`p`，不等於`N·p`。`p=0.05, N=5`：`1 − 0.95^5 = 0.2262`，而非0.25。低機率時差異小，高機率時差異大——不要用加法近似。

### 1.3 掉落必須套用越級遞減

高等級玩家秒殺低等級怪取得全額掉落，是`rpg-general.md` §2.3指數成長的加速器（擊殺時間趨近0而獎勵不變）。掉落與XP兩條線都要有等級差遞減，見`stat-and-level-curves.md` §3.5。

---

## 2. 期望取得時間與長尾

### 2.1 基本量

單次擊殺掉率`p`、每次擊殺耗時`t`秒。擊殺次數`X`服從幾何分布：

```
E[X] = 1/p                          期望擊殺次數
E[時間] = t/p                        期望取得時間
P(X > n) = (1 − p)^n                 打了n次還沒掉的機率
分位數：n_q = ln(1 − q)/ln(1 − p)    達成率q所需的次數
```

反推掉率（實務上最常用的方向）：

```
p = t / E_目標時間

例：想讓期望取得時間是4小時、每次擊殺20秒
    p = 20 / 14,400 = 0.00139 = 0.139%
```

信心等級：`HIGH`（幾何分布的標準結果，可自行驗算）。

### 2.2 長尾的形狀與掉率無關（本指引最重要的一節）

`p = 1%`的完整分布：

| 統計量 | 擊殺次數 | 相對期望值 |
|--------|---------|-----------|
| 期望值 | 100 | 1.00× |
| **中位數** | 69 | **0.69×** |
| P90 | 230 | 2.29× |
| P99 | 459 | 4.58× |

驗算：`ln(0.5)/ln(0.99) = −0.6931/−0.010050 = 68.97`；`ln(0.1)/ln(0.99) = 229.1`；`ln(0.01)/ln(0.99) = 458.2`。

**關鍵性質**：`p`很小時`ln(1−p) ≈ −p`，所以

```
n_q / E[X] ≈ −ln(1 − q)      ← 與 p 完全無關

q=0.50 → 0.693×
q=0.90 → 2.303×
q=0.99 → 4.605×
q=0.999 → 6.908×
```

**不管掉率是1%、0.1%還是0.001%，都有10%的玩家要花超過2.3倍的期望時間、1%的玩家要花超過4.6倍。** 調掉率不會改善尾端的形狀，只會平移它。

反向看，「打了k倍期望次數還沒掉」的玩家比例：

```
P(X > k/p) = (1 − p)^{k/p} ≈ e^{−k}

k=2 → 13.5%       約每 7 人 1 個
k=3 → 4.98%       約每 20 人 1 個
k=4 → 1.83%       約每 55 人 1 個
k=5 → 0.67%       約每 150 人 1 個
```

（`p=1%`的精確值：`0.99^300 = 4.91%`，與`e^{−3} = 4.98%`相符。）

**所以「我打了三倍期望次數還是沒掉，這一定是bug」在數學上是每20個玩家就有1個會遇到的正常結果。** 這件事有三個直接的設計後果：

1. **社群一定會出現「掉率是不是被改了」的指控**，而且指控者的觀測是真的。準備好機制（保底、可查詢的計數器）或說明，而不是等事後解釋機率
2. **不要用期望值authoring難度**（§4.2）
3. **客服／營運要能查單一玩家的實際擊殺數**，否則無法區分「運氣差」與「真的有bug」

信心等級：`HIGH`（全部可自行驗算；`e^{−k}`的近似在`p ≤ 5%`時誤差可忽略）。

### 2.3 一定要用時間單位講，不要用次數

「781次擊殺」對使用者沒有意義，「4.3小時」才有。所有掉落規格都要換算成時間並附上P90／P99：

```
p = 0.128%、t = 20 s：
    期望   = 781 次 = 15,620 s = 4.34 小時
    P90    = 2.303 × 4.34 = 10.0 小時
    P99    = 4.605 × 4.34 = 20.0 小時
```

---

## 3. 稀有度階梯

### 3.1 等比階梯

最容易維護的結構是等比權重：

```
w_i = 1/R^i          R = 相鄰稀有度的稀有比
```

`R = 5`、五階（Common → Legendary）：

| 階 | 權重 | 機率 | 期望擊殺次數 | t=20s的期望時間 |
|----|------|------|------------|----------------|
| Common | 1 | 80.03% | 1.25 | 25 s |
| Uncommon | 0.2 | 16.01% | 6.25 | 2.1 min |
| Rare | 0.04 | 3.201% | 31.2 | 10.4 min |
| Epic | 0.008 | 0.6402% | 156 | 52 min |
| Legendary | 0.0016 | 0.1280% | 781 | 4.34 h |

（權重和1.2496，機率＝權重/1.2496。）

改`R`的效果是複利的（五階、正規化後的最高階機率與期望次數）：

| `R` | Legendary機率 | 期望擊殺次數 |
|-----|--------------|------------|
| 4 | 0.2933% | 341 |
| 5 | 0.1280% | 781 |
| 6 | 0.0643% | 1,555 |

**`R`從4改到6，最高階的期望時間變成4.56倍。** 所以`R`是一個高槓桿參數，要刻意選，不要當成隨手填的數字。

信心等級：算術`HIGH`；`R = 5`只是常見量級的示例，`MEDIUM`——實際值取決於階數與目標取得時間。

### 3.2 階數與`R`的取捨

總稀有比是`R^(階數−1)`：

- 5階、R=5 → 最高階比最低階稀有625倍
- 6階、R=5 → 3,125倍
- 5階、R=8 → 4,096倍

**先決定「最高階的目標取得時間」，再回推`R`**，不要先選階數與`R`再看結果：

```
R = (t / (p_top · E_目標時間))^{1/(階數−1)}  的近似
實務做法：直接用 p_top = t/E_目標，再把權重表湊出這個 p_top
```

### 3.3 巢狀表的除法陷阱：特定物品比稀有度稀有M倍

延續§3.1，若Legendary階內有20件不同物品：

```
P(某一件特定的Legendary) = 0.1280% / 20 = 0.0064%
期望擊殺次數 = 15,625
期望時間（t=20s） = 312,500 s = 86.8 小時
P90 = 2.303 × 86.8 = 200 小時
P99 = 4.605 × 86.8 = 400 小時
```

**設計者看到的是「傳說裝掉率0.128%，4.3小時」，玩家體驗到的是「我想要的那把劍要86.8小時，運氣差要200小時」。**

這是掉落設計最常見的實務錯誤。三個修正手段：

1. **縮小每階的物品池**（`M`直接除進去，`M`減半時間減半）
2. **加入定向機制**（特定敵人只掉特定物品、可用貨幣兌換指定物品）
3. **重複轉換**（§5.3）——把「沒有掉」變成「進度累積」

任何巢狀掉落表的規格都必須列出**特定物品**的機率與時間，不只列稀有度層。

信心等級：`HIGH`。

---

## 4. 稀有度與強度的關係

### 4.1 強度階不能跟著稀有階一起放大

稀有度是等比的（§3.1的625倍），強度不能等比跟上。若Legendary比Common強20倍，遊戲就變成「沒有Legendary無法進行」，而§2.2的長尾會變成硬牆——10%的玩家在2.3倍時間處被卡住。

實務規則：**稀有度提供的是「更適合這個build」而不是「純粹更強」**，或至少讓純強度步長遠小於稀有度步長。前者（詞綴品質／組合的差異）能讓高稀有度有價值而不必然，後者（線性小步長）簡單但高階物品的吸引力較低。

信心等級：`MEDIUM`（這是設計慣例判斷。若你的遊戲刻意要「畢業裝」概念，等比強度是可行的，但必須配合定向取得或保底，讓長尾有界）。

### 4.2 內容難度要對著P90玩家authoring，不是對著期望值

由§2.2：任何掉落機制下都有約10%玩家在2.3倍期望時間處還沒取得。所以：

```
若某段內容假設玩家已持有X，
而X的期望取得時間是 E，
則有 10% 的玩家在 2.3E 時才拿到 X。

⟹ 內容難度要在「沒有X」的情況下仍可通過（可能較慢／較難），
   或 X 的取得要保底在可接受的時間內（§5）。
```

**這是本指引可以直接給的設計規則，而且是從長尾推導出來的，不是慣例。** 反之若內容硬性要求X，就必須有保底。

---

## 5. 保底與抗霉機制

### 5.1 硬保底：第K次必得

在第`K`次擊殺若尚未取得則保證取得。期望值變成等比和：

```
E[X | 保底K] = Σ_{n=0}^{K−1} (1 − p)^n = (1 − (1 − p)^K) / p
```

`p = 1%`的完整對照（`ln 0.99 = −0.0100503`）：

| 保底K | `(1−p)^K` = 尾端機率 | 對應分位 | `E[X|保底K]` | 期望值降幅 |
|-------|---------------------|---------|-------------|-----------|
| 無 | — | — | 100.00 | — |
| 459 | 0.00992 | P99 | 99.01 | 0.99% |
| 300 | 0.04904 | ≈P95 | 95.10 | 4.90% |
| 230 | 0.09910 | P90 | 90.09 | 9.91% |
| 200 | 0.13397 | ≈P87 | 86.60 | 13.40% |
| 100 | 0.36603 | ≈P63 | 63.40 | 36.60% |

### 5.2 保底的代價恰好等於它切掉的尾端機率

```
E降低量 = 1/p − (1 − (1−p)^K)/p = (1 − p)^K / p
相對降幅 = [(1−p)^K/p] / (1/p) = (1 − p)^K = P(X > K)
```

比對§5.1表格最後兩欄：降幅百分比與`(1−p)^K`逐列相等。所以設計規則非常乾淨：

```
把保底設在 Pq 分位 ⟹ 期望掉落速率上升 (1−q) 的比例

保底在P90 → 有效掉率上升約10%（1% → 1.11%）
保底在P99 → 有效掉率上升約1%
```

若要維持原本的有效掉率，把基礎掉率降到`p·(1 − (1−p)^K)`即可補償。

**保底幾乎是免費的**：把最糟的10%玩家體驗切掉，代價只是10%的有效掉率（而且可以補償回來）。沒有保底通常不是取捨，是漏做。

信心等級：`HIGH`（可自行驗算：`E[X] = Σ_{n=0}^{K−1}(1−p)^n`為等比和）。

### 5.3 重複轉換：把長尾變成確定性進度

若重複掉落可轉換成指定物品的碎片（`D`個碎片換一件指定物品）：

```
取得指定物品的上界 = D × (1/p_tier) 次擊殺（確定）
而非幾何分布的無界尾端
```

這個機制同時解決§3.3的除法陷阱：玩家不必抽到「那一件」，累積該階任意物品即可。代價是「開箱驚喜」被削弱，且要維護一套兌換貨幣。

### 5.4 漸增保底（soft pity）

```
p_n = p₀ + s · max(0, n − n₀)
```

在`n = n₀ + (1 − p₀)/s`處`p_n ≥ 1`，即自然形成硬保底。優點是尾端逐漸收緊而非突然截斷，玩家感受較平滑；缺點是期望值沒有封閉式，必須用模擬算（交`balance-tester`，見`verification-policy.md` §2.3）。

---

## 6. 套裝／收集完成度：coupon collector

要收集`m`件不同物品（每次擊殺以機率`p`掉出其中隨機一件）：

```
期望擊殺次數 = (m / p) · H_m        H_m = Σ_{i=1}^{m} 1/i

⟹ 比直覺估計「m/p」多出 H_m 倍
```

| `m` | `H_m` | 低估倍數 |
|-----|-------|---------|
| 5 | 2.283 | 2.28× |
| 10 | 2.929 | 2.93× |
| 20 | 3.598 | 3.60× |
| 50 | 4.499 | 4.50× |

範例：`m=5, p=0.1` → 直覺「50次」，實際`5 × 2.283 / 0.1 = 114.2`次。

而且**最後一件單獨就要`m/p`次**（`m=5, p=0.1` → 50次），而第一件只要`1/p = 10`次。「差最後一件卡很久」不是心理作用，是最後一件的期望等待就是第一件的`m`倍。

信心等級：`HIGH`（coupon collector的標準結果）。

設計後果：套裝件數是高槓桿參數。從5件加到10件，完成時間變成`(10×2.929)/(5×2.283) = 2.57`倍，不是2倍。

---

## 7. 交給模擬前要確認的事

掉落是本Power最適合手算的部分（幾何分布有封閉式），所以**大部分掉落問題不需要模擬**。需要模擬的只有三種情況：

1. 漸增保底（§5.4）——無封閉式
2. 多個掉落來源＋轉換貨幣＋定向機制交互——組合太多
3. 掉落速率回饋到戰力再回饋到掉落速率（`rpg-general.md` §2.3的閉環）——這是真正需要模擬的部分

規格格式見`verification-policy.md` §2.3。關鍵提醒：**模擬掉落時必須真的抽樣，不能用期望值代入**——用期望值代入等於刪掉了整條長尾，而長尾就是要驗證的東西。

---

## 8. 這份指引做不到什麼

- **無法判斷「4.3小時等一件傳說裝」是否可接受。** 這是忍受度問題，需要playtest與玩家調查（`kiro-usability-expert`）。本指引能算出時間與分位數，不能算出情緒
- **不處理掉落機率的公示義務。** 部分市場對隨機獎勵有機率揭露要求，那屬`kiro-game-compliance-expert`
- **不處理付費取得的掉落。** 抽卡期望成本、付費繞道、與變現指標的關係屬`kiro-economy-balancing-expert`。兩者的界線：掉落作為戰力來源在本指引，作為付費商品在economy
- **玩家對等待時間的忍受度屬`UNVERIFIED`。** 本指引不提供「傳說裝應該幾小時掉一件」這類基準值
- **假設掉落是獨立同分布的。** 若實作用了「智慧掉落」（依玩家build調整權重）或伺服器端的動態調整，本指引的封閉式不再適用，必須改用模擬
