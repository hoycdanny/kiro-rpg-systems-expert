---
inclusion: auto
---

# 技能樹

<!-- File Purpose / 本檔案用途: Skill tree structure and node health / 技能樹結構與節點健康度指引，提供 trap option 與 mandatory node 的量化判定、決策空間的實際計算、解鎖節奏與 respec 成本對判定門檻的影響。 -->

## English Summary

**Scope**: Skill/talent tree **structure and node health** — tree-type tradeoffs, unlock pacing, and the two quantitative judgements that matter most: **trap options** (nodes you regret picking) and **mandatory nodes** (compulsory abilities disguised as choices).

Skill trees are the *last* step in the design order, because they are a multiplier layer on top of existing stats and damage. While the base is still moving, tree balance cannot be verified.

**Tree types and hand-balanceability** (§1): linear chains and layered/branch-gated trees can be balanced by hand (with arithmetic). Flat point lists need sampling. **Web/lattice trees cannot be hand-balanced at all** — a 40-node/20-point list already has `C(40,20) = 1.378e11` combinations, and webs are typically `S > 100`. Choosing a web means committing to simulation-based balancing, and that is a cost to know at selection time.

**Four node states** (§2): Specialist (healthy — top pick for some archetypes, clearly weaker for others), Trap, Mandatory, Filler. Trap and Filler differ: a trap is "a better option existed and many chose wrong"; filler is "every option is equivalent". The first harms players; the second wastes design and UI surface.

**Key results** (`HIGH` unless noted):
- **Trap threshold `θ` is derivable, not a magic number** (§3.2): `θ = [(1 − D)^{1/T}·(1 + x) − 1]/x` from acceptable final gap `D`, tree depth `T`, and per-layer bonus `x`. With `D=20%, T=10, x=20%` it is **0.868**, not 0.8. The common claim "θ ≈ 0.8" only holds for shallow trees (T ≈ 5) at 20% tolerance; deep trees or large bonuses need 0.93+.
- **Mistakes compound with depth** (§3.2): at `x=20%`, picking `rel = 0.8` each layer leaves you **28.8% behind after 10 layers and 49.2% behind after 20**.
- **Respec policy shifts the threshold** (§3.3): free respec can tolerate ~0.7; irreversible trees need higher, **and require complete up-front information** — the judgement assumes an informed choice, so if node values are not visible before spending, every node is potentially a trap from the player's view regardless of its real numbers.
- **Mandatory nodes shrink the decision space by 610x** (§4.2): 40-choose-20 with 8 mandatory drops from `C(40,20) = 137,846,528,820` to `C(32,12) = 225,792,840`. Players see "137 billion builds", actually have 226 million, and pay an 8-point toll first. Free points are only 60% of nominal. The fix is to fold the effect into base kit and reclaim the points — **not** to keep it and call it a "core talent", which is just packaging a tax as a choice.
- **Healthy layer criterion** (§4.4): `argmax_i v(i, A)` changes with archetype `A`. Fix filler layers by *swapping rankings* across archetypes, not by buffing some nodes (that just creates new mandatory nodes).
- **Tree size must far exceed the point budget** (§5.1): `S=60, B=50` excludes only 17% and degenerates into "spend order"; `S=150, B=50` excludes 67%.
- **The branch threshold `R` alone decides specialist-vs-hybrid** (§5.2): `floor(B/R)` capstones. `B=50` gives 2 at R=20, 1 at R=30, 3 at R=13. Decide how many simultaneous specialisations you want *before* setting R.
- **Early nodes must change behaviour, not just numbers** (§5.3). By the step function, `+2%` in low-hit-count content is *literally zero* effect. Numeric node steps need `≥ 1/(N−1)`.

**Blocking prerequisite** (§7): the **archetype list must be supplied by the designer**. `rel(i, A)` requires it, and if archetypes are wrong every judgement is invalid. This Power will not invent them.

**Confidence**: combinatorics and the `θ` derivation are `HIGH`. The choice of acceptable gap `D` is `MEDIUM`. The mandatory threshold `φ ≈ 0.95` is `UNVERIFIED` — prefer the gap in your own observed pick-rate distribution.

---

本指引處理技能樹／天賦系統的**結構與節點健康度**：樹型的取捨、解鎖節奏、以及最重要的兩個量化判定——**trap option**（選了會後悔的節點）與**mandatory node**（偽裝成選項的必選節點）。

技能樹是`rpg-general.md` §3.1設計順序的最後一步，因為它是在既有屬性與傷害基礎上的乘數層：底層還在變動時，樹的平衡無法驗證。

---

## 1. 樹型與各自的可平衡性

| 樹型 | 結構 | 組合規模 | 可否手工平衡 |
|------|------|---------|-------------|
| 線性技能鏈 | 每個節點只有一個前置 | 極小（只有投入順序） | 可以 |
| 分層＋分支門檻 | 需在分支投入R點才能往下 | 中等，由§4.3的R控制 | 可以（但需算過） |
| 純點數清單（無樹） | 無前置關係 | `C(S,B)` | 需抽樣 |
| 網狀／格狀（web） | 相鄰即可解鎖，多入口 | 接近`C(S,B)`，受相鄰性削減 | **不可能手工平衡** |

規模感：`S=40`節點、`B=20`點的無門檻清單有`C(40,20) = 1.378×10¹¹`種組合。網狀樹通常`S > 100`，組合數天文數字。

**推論：選了網狀或大型清單，就等於承諾要用模擬驗證平衡**（`verification-policy.md` §2.4）。這是選型時就該知道的成本，不是之後才發現的。

信心等級：組合數`HIGH`；「不可能手工平衡」是規模推論，`HIGH`。

---

## 2. 節點的四種狀態

先定義度量，後面兩節的判定都建立在它上面。

```
v(i, A) = 節點 i 對 archetype A 的邊際貢獻
          （用可量測的目標：DPS、EHP、清怪速度、通關率等）

rel(i, A) = v(i, A) / max_j v(j, A)
            j 取遍「同一層／同一點數成本」的可選節點
```

四種狀態：

| 狀態 | 特徵 | 該怎麼處理 |
|------|------|-----------|
| **Specialist（健康）** | 在某些A是首選（`rel ≈ 1`），在其他A明顯較弱 | 這是目標狀態，保留 |
| **Trap** | 在**所有**A都明顯低於同層最佳 | 提升數值、改成情境型、或刪掉 |
| **Mandatory** | 在**所有**A的最優build中都被選 | 折進職業基礎能力，並回收點數 |
| **Filler／中性** | 對所有A的`rel`都差不多且都不高 | 沒有決策價值，等於用點數換一個必然的小加成 |

**Trap與Filler不同**：Trap是「有更好的選項卻很多人誤選」，Filler是「所有選項都一樣，選什麼都無所謂」。前者傷害玩家，後者浪費設計與UI面積。

---

## 3. Trap option的量化判定

### 3.1 判定式

```
節點 i 是 trap  ⟺  max_A rel(i, A) < θ
```

即「即使在它最擅長的archetype裡，也只能提供同層最佳選項的θ倍價值」。

### 3.2 θ不是魔數，可以從「可接受的最終落差」反推

一次錯選不致命；問題是**錯選會沿著樹的深度複利**。設同層最佳節點提供`+x`的乘算加成、玩家選到`rel = θ`的節點（即`+θx`），走過`T`層：

```
最終戰力比 = [(1 + θx) / (1 + x)]^T
```

`x = 20%`、`T = 10`層：

| 每層`rel` | 每層比值 | 10層後 | 落後最優build |
|-----------|---------|--------|--------------|
| 0.90 | 0.9833 | 0.845 | **15.5%** |
| 0.80 | 0.9667 | 0.712 | **28.8%** |
| 0.80（20層） | 0.9667 | 0.508 | **49.2%** |

**每層只差20%，10層後落後29%，20層後落後49%。** 深樹對θ的要求遠高於淺樹。

反推θ（給定可接受的最終落差`D`、層數`T`、每層加成`x`）：

```
θ = [ (1 − D)^{1/T} · (1 + x) − 1 ] / x
```

| 可接受落差D | T | x | 推得的θ |
|------------|---|---|---------|
| 20% | 10 | 20% | **0.868** |
| 10% | 10 | 20% | **0.937** |
| 20% | 5 | 20% | **0.738** |
| 20% | 10 | 50% | **0.934** |

**所以「θ≈0.8」這個常見說法只在淺樹（T≈5）且落差容忍20%時成立。** 深樹或大加成幅度要用0.9以上。

信心等級：反推式與表格`HIGH`（可自行驗算）；**`D`（可接受落差）的選擇是設計決定，`MEDIUM`**——它取決於內容難度是對著最優build還是中位build authoring（見§3.4）。

### 3.3 respec政策會改變θ的要求

錯選的代價＝修正的代價：

| respec政策 | 錯選代價 | θ建議 |
|-----------|---------|-------|
| 免費隨時重置 | 幾秒鐘 | 可放寬（0.7左右也能接受，弱選項成為風味） |
| 有成本但可負擔 | 一次資源 | 用§3.2反推值 |
| **完全不可重置** | 整隻角色 | 提高（§3.2反推值再往上，例如目標落差D減半） |

**不可重置的樹必須配合完整的事前資訊**：節點的實際數值要能在投入前看到。若玩家無法預先得知數值，那麼從玩家視角每個節點都可能是trap，不論實際數值如何——§3.1的判定假設的是**知情選擇**。

信心等級：`MEDIUM`（結構性推理，門檻具體值屬設計判斷）。

### 3.4 內容難度authoring對著哪種build，決定trap的嚴重性

若內容是對著**最優build**調校，`rel = 0.8`的玩家落後29%就會撞牆 → trap是嚴重問題。
若內容是對著**中位build**調校，最優build會顯得過強（碾壓），但trap的懲罰較輕。

這是一個必須明確做出的選擇，並寫進規格。兩者都可行，但**不能兩者都不選然後假設它會自己平衡**。

---

## 4. Mandatory node的量化判定

### 4.1 判定式

```
節點 i 是 mandatory  ⟺  在所有 archetype 的最優 build 中的 pick rate > φ
                         φ ≈ 0.95
```

`φ`的意義是「幾乎沒有例外」。實務上用模擬產生各archetype的最優build，統計pick rate（`verification-policy.md` §2.4）。也可以用上線後的實際遙測，但那時已經來不及改設計。

信心等級：判定方法`HIGH`（pick rate是可直接量測的量）；**`φ = 0.95`是慣例門檻，本Power沒有可引用的實證依據，屬`UNVERIFIED`**——請用自家的實際pick rate分布決定門檻（多數樹會有一群明顯高於其餘節點的pick rate，門檻設在那個間隙處比設在某個固定數字更可靠）。

### 4.2 Mandatory node的實際代價：決策空間縮小610倍

```
名目：40 個節點選 20 個 → C(40,20) = 137,846,528,820

若其中 8 個是 mandatory：
實際：剩 32 個節點選 12 個 → C(32,12) = 225,792,840

比值 = 610.5
```

**玩家看到的是「1,378 億種build」，實際上只有 2.26 億種，而且要先付 8 點過路費。** 同時：

- 自由點數從20降到12（**實際預算只有名目的60%**）
- 每個mandatory節點都佔了一格UI、一段說明文字、一次玩家的閱讀成本，卻沒有提供決策

### 4.3 正確處理：折進基礎能力並回收點數

發現mandatory node時的兩個選項：

1. **折進職業基礎**：把效果直接內建，並把點數預算下調（40選20→32選12，玩家實際自由度不變但誠實）
2. **加入取捨**：給它一個代價或一個對手節點，讓它在某些archetype不再是最優

**不要保留它然後說「這是核心天賦」**——那只是把稅收包裝成選擇。

### 4.4 Filler節點的偵測

```
節點 i 是 filler  ⟺  對所有 A，rel(i, A) 的變異極小，且都不接近 1
```

即「怎麼選都差不多」。判定不需要精確門檻：畫出每層各節點在各archetype的`rel`矩陣，若整層的值都擠在一起，這一層就沒有決策。

修正方向：**讓節點在不同archetype的排序不同**（互換名次），而不是把某些節點單純加強（那只會把filler變成新的mandatory）。健康的判準是：

```
健康的一層：argmax_i v(i, A) 會隨 A 改變
```

---

## 5. 解鎖節奏與預算

### 5.1 樹的大小要遠大於點數預算

```
被排除的比例 = 1 − B/S      B = 點數預算, S = 節點總數

S=60,  B=50 → 排除 17%   ← 決策很弱，玩家最終幾乎全拿
S=150, B=50 → 排除 67%   ← 決策有意義
```

若`S ≈ B`，玩家最終會拿到所有節點，**技能樹退化成「投入順序」而非「選擇」**。順序本身有價值（前期強度曲線），但那是不同的設計目標，要自己知道。

信心等級：`HIGH`（算術）；「排除多少才夠」是設計判斷，`MEDIUM`。

### 5.2 分支門檻R決定build是純還是混

若每條分支需投入`R`點才能拿到頂點（capstone）：

```
可同時取得的capstone數 = floor(B / R)

B=50, R=20 → 2 條（雙修）
B=50, R=30 → 1 條（強制專精）
B=50, R=13 → 3 條（混雜）
```

**這一個參數就決定了整個系統是「專精制」還是「自由混搭」**，而它常常被當成隨手填的數字。決定`R`前先決定你要幾種同時專精。

信心等級：`HIGH`。

### 5.3 前期節點要能改變玩法，不只加數值

若前10點都是`+2%`屬性，玩家在最需要建立興趣的階段感受不到任何變化——而且由`stat-and-level-curves.md` §4.3的階梯函數，`+2%`在低擊殺次數的內容裡**字面上是0效果**（3下擊殺加2%攻擊還是3下）。

實務規則：

- 前段至少要有一個節點改變**行為**（新增技能、改變機制、解鎖新互動），不只改數值
- 數值型節點的步長要滿足`≥ 1/(N−1)`才有感（N＝典型內容的擊殺次數，見`damage-formulas.md` §0.2）

### 5.4 點數取得速率與樹深要對得上

```
若每級1點、等級上限L_max，則 B = L_max
若樹深T層、每層需k點，則需 T·k ≤ B 才能走完一條路
```

檢查：玩家在**內容需要capstone的時點**是否已能取得capstone。若最終boss預期在L45遭遇而capstone需要L50的點數，設計上就矛盾了。這個檢查要與`quest-and-progression.md` §2的等級gating一起做。

---

## 6. 交給模擬的部分

技能樹是本Power**最需要模擬**的系統：組合數大、交叉項多、`v(i, A)`無法手算。要交給`balance-tester`的三件事：

1. **各archetype的最優build搜尋** → 得到pick rate → 判定mandatory（§4.1）
2. **每個節點的邊際貢獻`v(i, A)`** → 判定trap與filler（§3.1、§4.4）
3. **build分布的輸出分散度** → 最優與中位build的落差，對應§3.4的authoring決定

規格格式、搜尋策略與通過標準見`verification-policy.md` §2.4。

**重要前提**：模擬得到的`v(i, A)`依賴於「模擬玩家怎麼打」的策略假設。同一個節點在完美操作與一般操作下的價值可能差很多（例如需要精準時機的節點）。這個偏誤的方向要標明——模擬通常**高估需要操作技巧的節點**。

---

## 7. 這份指引做不到什麼

- **無法定義archetype。** `rel(i, A)`的計算需要先有archetype清單（例如「近戰爆發」「遠程持續」「坦克」），那是設計決定。archetype定義錯了，所有判定都失效
- **無法量化「這個節點有趣嗎」。** 本指引判定的是數值健康度。一個數值上健康的節點仍可能無聊，一個數值上略弱的節點可能因為機制有趣而值得保留——後者需要playtest（`kiro-usability-expert`）
- **θ與φ的具體值不是推導出來的常數。** §3.2把θ從魔數變成可推導量，但推導的輸入（可接受落差D）仍是設計決定
- **不涵蓋技能樹的UI／資訊呈現實作。** §3.3提到「事前資訊必須完整」是設計要求，怎麼做是UI團隊與引擎團隊的事
- **不涵蓋技能的實際效果實作**（傷害計算、狀態施加）。那分別在`damage-formulas.md`與`status-effects.md`
