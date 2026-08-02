---
inclusion: auto
---

# 驗證政策與模擬交接

<!-- File Purpose / 本檔案用途: Verification policy and simulation handoff / 驗證政策與模擬交接規格，定義七項 RPG 專屬模擬情境與各自的統計量與通過標準、交付格式、RPG 模擬特有的不可信條件、來源層級、以及會過期的斷言清單。 -->

## English Summary

**Scope**: Two responsibilities. **(A)** Turning RPG systems into simulation specs `balance-tester` can execute directly (§1–§4). **(B)** Defining this Power's source hierarchy and its list of expiring claims (§5–§6).

**Division of labour (important)**: general simulation methodology — tick granularity, run length, player archetypes, RNG stream separation, seed management, common random numbers, sample size derivation, convergence checks, output formats, script skeletons, common modelling errors — **all lives in `kiro-economy-balancing-expert`'s `simulation-methodology.md`** and is deliberately not duplicated here. This file covers only the RPG-specific part: **what to simulate, which statistic to read, what counts as passing, and the RPG-specific conditions that make results untrustworthy.** Hand both files to `balance-tester` together.

**What simulation can and cannot answer** (§1): it can answer "what numeric consequences does the system produce" (TTK drift, drop-time tails, trap/mandatory nodes, single-best-class, whether players are overpowered at hour 40). It **cannot** answer "how will players feel" (is 8 hits fun, is 4.3 hours punishing, will players skip side quests). That boundary must be stated to the user so simulation output is not mistaken for a quality guarantee.

**Seven RPG-specific simulation scenarios** (§2), each with inputs, statistics, pass criteria and its own particular trap:

| § | Scenario | Note |
|---|---|---|
| 2.1 | Same-level TTK and scale invariance | **Mandatory, highest priority.** A monotonic trend in `N(L)` is a *structural* fault, not a tuning issue |
| 2.2 | Cross-level matrix | Must be run at several base levels, since the same absolute gap is worth far more at low level |
| 2.3 | Drop-time distribution | Includes a **self-verification mechanism** (see below) |
| 2.4 | Build search: trap/mandatory | Requires a designer-supplied archetype list |
| 2.5 | Status concurrency | Measured concurrency far above `λT` indicates an implementation bug, not imbalance |
| 2.6 | Class × content matrix | Requires designer-supplied content composition weights |
| 2.7 | **Closed-loop sensitivity** | **Most recommended to do first** — the only check that catches "every system looks fine alone, broken together" |

**The self-verification mechanism** (§2.3): under a pure geometric distribution, `median/mean ≈ 0.693`, `P90/mean ≈ 2.303`, `P99/mean ≈ 4.605`. If simulated ratios deviate noticeably, **suspect the simulation or the drop implementation before interpreting the result**. Legitimate causes of deviation are only pity, ramping probability, or non-independent drops. If none apply, it is a bug.

**Handoff format** (§3): a YAML block with `id`, `scenario`, `purpose`, `frozen_params` (including `spec_version`), `sweep`, `outputs`, `pass_criteria`, `known_bias`, `methodology_ref`. Three delivery rules: **`pass_criteria` must be mechanically decidable** ("N in [6.4, 10.0]", never "N should be reasonable"); **`known_bias` is mandatory**; and **`frozen_params` must carry a `spec_version`**, or results cannot be judged still-valid after a design change.

**RPG-specific untrustworthiness conditions** (§4), each with its bias *direction*, because a bias of known direction is still usable as a bound: perfect play overestimates DPS; no positioning overestimates melee; substituting expected values for equipment deletes the entire tail (invalidating drop conclusions); fixed enemy behaviour overstates clear rates; combats shorter than `2T` measure below steady state; greedy build search overestimates direct stat nodes; and closed-loop simulation with an optimising farming strategy makes `k` an **upper bound** rather than a typical value.

**Source hierarchy** (§5), highest first: self-derivable mathematics (the user can recompute and refute it) > measurements of the actual implementation (valid for this project, **not extrapolable**) > engine/platform official docs (dated) > published design literature and GDC talks > community speculation and wiki-reverse-engineered numbers (**not usable as the basis for a claim**). Two rules: math beats convention, and measurement beats speculation but does not generalise.

**Expiring claims** (§6): a table of every `UNVERIFIED`/`MEDIUM` claim in this Power, why it expires, and how to calibrate it. **Checked date: 2026-08-02.** Includes the 15/15/70 population ratio, typical TTK ranges, target playtimes, the ~60% activity coefficient, acceptable class gaps, DR window length, drop-wait tolerance, `R = 5`, curve exponents, `θ`/`φ` thresholds, and per-engine numeric precision. **What does not expire**: everything marked `HIGH` — geometric distribution properties, the three damage formulas' algebra and extreme values, EHP derivations, Little's law, coupon collector, series closed forms, combinatorics, IEEE-754 and integer ranges.

**Limits** (§7): this file produces specs, not scripts; it does not duplicate general methodology; it cannot verify any experiential conclusion; and §2.4/§2.6 **cannot run at all** without designer-supplied archetypes and content weights. The specific numeric bands in the pass criteria are `MEDIUM` starting points — the *structure* of the criteria is the `HIGH` part.

---

本指引有兩個職責：**(A)** 把RPG系統轉成`balance-tester`可直接照做的模擬規格（§1–§4）；**(B)** 定義本Power的來源層級與會過期的斷言清單（§5–§6）。

**分工聲明（重要）**：通用模擬方法論——tick粒度、模擬時長、玩家原型、RNG stream分流、種子管理、共同隨機數（CRN）、樣本量推導、收斂判斷、統計量輸出格式、腳本骨架、常見建模錯誤——**全部在`kiro-economy-balancing-expert`的`simulation-methodology.md`**，本指引不重複。本指引只寫RPG專屬的部分：**模擬什麼、看哪個統計量、什麼標準算通過、以及RPG模擬特有的不可信條件。**

寫模擬規格時，請把兩份一起交給`balance-tester`：本指引給「測什麼」，那份給「怎麼測」。

---

## 1. 先分清哪些能驗證、哪些不能

| 問題 | 能否用模擬回答 |
|------|--------------|
| 同等級要打幾下才死 | **能**（確定性計算即可，不需模擬） |
| TTK會不會隨等級漂移 | **能**，而且是必測項（§2.1） |
| 掉落取得時間的分布與尾端 | **能**（也可用封閉式手算，見`loot-and-rarity.md` §2） |
| 哪些技能節點是trap／mandatory | **能**（需要build搜尋，§2.4） |
| 職業之間是否有單一最優 | **能**（需要內容情境矩陣，§2.6） |
| 40小時處玩家會不會過強 | **能**（閉環模擬，§2.7） |
| 8下擊殺打起來爽不爽 | **不能** → `kiro-usability-expert` |
| 玩家會不會跳過支線 | **不能**（是行為，不是數值）→ 遙測或playtest |
| 這個技能有不有趣 | **不能** → playtest |
| 玩家對4小時刷一件裝備的忍受度 | **不能** → 玩家調查 |

**規則：模擬能回答「系統會產生什麼數值後果」，不能回答「玩家會怎麼感受」。** 交付模擬規格時要把這條界線寫給使用者，避免把模擬結果當成品質保證。

---

## 2. 七項RPG專屬模擬情境

每一項給：測什麼、必要輸入、看哪些統計量、通過標準、以及這一項特有的陷阱。

### 2.1 同等級TTK與尺度不變性（必測，優先度最高）

**測什麼**：在多個等級點上算同等級的擊殺次數`N`與擊殺時間，檢查它是否隨等級漂移。

**輸入**：屬性曲線（`atk(L)`、`def(L)`、`HP(L)`）、傷害公式與其參數（含`k(L)`若適用）、攻擊間隔。

**統計量**：`N(L)`與`TTK(L)`，取`L ∈ {1, 10, 25, 40, L_max}`至少5點。

**通過標準**：

```
N(L) 在所有取樣等級落在 [N_target × 0.8, N_target × 1.25]
且 N(L) 沒有單向趨勢
```

**若`N(L)`有單向趨勢，那不是調校問題而是結構問題**——傷害公式的尺度不變性條件被違反了（`damage-formulas.md` §5的對照表：減法要`def/atk`固定、ratio要`k ∝ def`）。這種情況下調係數只會把漂移平移，必須修條件。

**陷阱**：這一項不需要隨機模擬（確定性算式即可），常被誤放進Monte Carlo跑而浪費資源。但**若傷害有隨機範圍或暴擊，就要跑抽樣**並看`N`的分布而非均值——`ceil()`讓均值失去意義（`damage-formulas.md` §0.2）。

### 2.2 跨等級矩陣（碾壓與被碾壓的上下界）

**測什麼**：攻擊方等級`L_a`對防守方等級`L_d`的`N`矩陣，`L_a − L_d ∈ [−10, +10]`。

**統計量**：`N(L_a, L_d)`矩陣；`TTK`比值相對於同等級的基準。

**通過標準**：

```
單調：N 對 (L_a − L_d) 單調遞減
有界：N 不出現 1（一擊必殺）也不出現超過設定上限（打不動）
對稱性檢查：+10級的優勢與 −10級的劣勢幅度是否符合設計意圖
```

**陷阱**：同樣的絕對等級差在低等級的相對威力遠大於高等級（`stat-and-level-curves.md` §3.4），所以矩陣要在**多個基準等級**各跑一次，不能只跑一次L50附近。

同時要驗證進度gating的後果：`quest-and-progression.md` §1.4的「落後5級＝TTK +27%（減法）／+17%（ratio）」要用這個矩陣實測確認。

### 2.3 掉落取得時間分布（並用來驗證模擬本身是否正確）

**測什麼**：目標物品的取得時間分布，**必須真的抽樣**。

**統計量**：以**時間單位**（小時）報告，不是次數：

```
均值、中位數、P90、P99、P99.9
超過3倍均值的玩家比例
超過5倍均值的玩家比例
```

**通過標準**：

```
均值落在目標區間
P90 落在可接受的等待上限內（見 loot-and-rarity.md §4.2：
  內容難度應對著 P90 玩家 authoring）
```

**這一項附帶一個自我驗證機制**：純幾何分布（無保底、iid）下

```
中位數/均值 ≈ 0.693
P90/均值    ≈ 2.303
P99/均值    ≈ 4.605
```

**若模擬輸出的比值明顯偏離這三個值，先懷疑模擬或掉落實作有問題**，而不是先解讀結果。合理的偏離只有三種來源：有保底機制（比值會下降）、有漸增機率、或掉落非獨立（智慧掉落）。**如果三者都沒有卻偏離，那是bug。**

**陷阱（最常見）**：用期望值代入而非抽樣。用期望值等於刪掉整條長尾，而長尾就是要驗證的東西（`loot-and-rarity.md` §7）。

### 2.4 Build搜尋：trap與mandatory判定

**測什麼**：對每個archetype搜尋最優build，統計節點pick rate與邊際貢獻。

**輸入**：技能樹結構與前置條件、點數預算、archetype清單（**必須由設計者提供**，見`skill-trees.md` §7）、每個archetype的目標函數（DPS／EHP／清怪速度）。

**統計量**：

```
pick_rate(節點 i)  跨所有 archetype 的最優 build
v(i, A)            節點對 archetype A 的邊際貢獻
rel(i, A)          = v(i,A) / max_j v(j,A)（同層）
最優build與中位build的輸出比
```

**通過標準**：

```
mandatory：pick_rate(i) ≤ φ（≈0.95）           超過 → 折進基礎能力
trap：     max_A rel(i, A) ≥ θ                  低於 → 加強或改情境型
           θ 由 skill-trees.md §3.2 從可接受落差 D、層數 T、
           每層加成 x 反推，不要用固定的 0.8
健康度：   每一層的 argmax_i v(i, A) 會隨 A 改變
```

**陷阱**：搜尋策略決定結果。窮舉在`C(40,20)`級別不可行，必須用抽樣或啟發式；而**啟發式的偏誤方向會影響pick rate**（貪心搜尋傾向高估直接數值節點、低估需要組合的節點）。搜尋方法與抽樣量的處理見economy Power的`simulation-methodology.md` §6。

### 2.5 狀態效果並發與貢獻占比

**測什麼**：實際並發層數、狀態效果對總輸出的貢獻、控場總時間。

**統計量**：

```
E[並發層數]，並與 status-effects.md §2 的預測值 λ·T 對照
狀態效果貢獻占總輸出的比例
窗內總控場時間的最大值
```

**通過標準**：

```
並發層數：實測值 ≤ λ·T（穩態上界），且在典型戰鬥長度下的實測值
          要記錄下來——設計時用的應該是這個實測值，不是穩態值
上限有效性：若規格寫了疊層上限 C，須確認 λ·T ≥ C，否則 C 從未生效
          （status-effects.md §1.3）
控場上界：實測 ≤ T/(1−q)（status-effects.md §5.2 的等比上界）
```

**若實測並發遠高於`λT`，是疊加規則的實作與規格不符**（例如規格寫「共用計時」但實作成獨立實例）。這是實作bug而非平衡問題。

**陷阱**：Little's law是穩態結果。戰鬥長度小於`2T`時實測值會低於`λT`，這不是bug（`status-effects.md` §8）。所以要按「典型戰鬥長度」分組報告，不要只給總平均。

### 2.6 職業 × 內容情境矩陣

**測什麼**：每個職業在每種內容情境下的表現。

**輸入**：職業清單、內容情境清單（單體boss／群體雜兵／高機動／長時間等）、**內容組成權重**（各情境占總遊戲時間的比例——這是平衡參數，必須由設計者提供，見`class-and-party.md` §3.3）。

**統計量**：

```
v(職業 c, 情境 S) 矩陣
加權後的整體職業價值 = Σ_S w_S · v(c, S)
同職業內不同玩家策略的輸出分位距（用來校準§3.2的容忍度）
```

**通過標準**：

```
argmax_c v(c, S) 會隨 S 改變（沒有全情境最優）
加權整體價值的職業間離散度落在容忍範圍
  PvE：可較寬，但要對照內容難度是對最優還是中位 authoring
  PvP：必須落在「同職業玩家技巧變異」之內（class-and-party.md §3.2）
包含寵物／召喚物的輸出（class-and-party.md §3.4）
```

**陷阱**：內容組成權重改變會翻轉結論（`class-and-party.md` §3.3的17%例子）。所以權重必須是**規格的一部分並版本化**，改內容組成時要重跑。

### 2.7 閉環敏感度分析（RPG獨有，最重要）

**測什麼**：擾動單一參數±10%，量測它對最終輸出的影響。這是驗證`rpg-general.md` §2的誤差放大是否落在預期範圍。

**輸入**：完整閉環模型（屬性→傷害→TTK→掉落→裝備→屬性），以及一個明確的輸出指標（建議：**抵達第k階內容所需的小時數**）。

**統計量**：

```
對每個參數 p：彈性 = [Δ輸出/輸出] / [Δp/p]，取 ±10% 各跑一次
戰力對時間曲線 A(t)，並擬合 rpg-general.md §2.3 的 e^{kt} 取得 k
倍增時間 ln2/k
```

**通過標準**：

```
彈性：|彈性| ≤ 2 對所有單一參數
      （§2.1的彈性鏈預期總彈性 ≈ 1；實測遠大於1表示存在
        非預期的放大路徑，要找出來）
單調性：±10%的效果方向相反且幅度相近（若不是，說明有 clamp 或
        breakpoint 在附近，要確認是刻意的）
戰力曲線：k 與倍增時間落在設計意圖內；若擬合不出指數行為，
        說明阻尼機制生效（rpg-general.md §3.2），這是好事，要記錄是哪個機制在生效
```

**這一項是本Power最推薦優先做的模擬**，因為它是唯一能發現「每個系統單獨看都對、合起來崩壞」的檢查（`rpg-general.md` §2.5）。

**陷阱**：閉環模擬需要玩家策略假設（打什麼怪、什麼時候換裝、要不要刷）。策略假設的偏誤方向必須標明——**最佳化玩家的策略會讓`k`偏高**，所以模擬得到的`k`是上界，而非典型值。多原型的處理見economy Power的`simulation-methodology.md` §4。

---

## 3. 交付給`balance-tester`的規格格式

每一項模擬交付以下欄位。**參數要凍結並版本化**，否則模擬結果無法對應到某一版設計。

```yaml
simulation:
  id: "SIM-RPG-001"
  scenario: "same_level_ttk"        # 對應 §2.1–§2.7
  purpose: "驗證TTK不隨等級漂移"
  frozen_params:                    # 與數值規格表一對一，含版本
    spec_version: "v0.3"
    formula: "ratio"
    atk: "25*L"
    def: "6*L"
    hp: "100*L"
    k: "6*L"
    attack_interval_s: 1.2
  sweep:                            # 要掃的維度
    level: [1, 10, 25, 40, 50]
  outputs:                          # 要回報的統計量（§2 各節指定）
    - "N(L)"
    - "TTK(L)_seconds"
  pass_criteria:                     # 可機械判定，不要寫「合理」
    - "all N(L) in [6.4, 10.0]"
    - "N(L) has no monotonic trend"
  known_bias: "無隨機性，確定性計算"
  methodology_ref: "kiro-economy-balancing-expert/simulation-methodology.md"
```

三條交付規則：

1. **`pass_criteria`必須可機械判定。** 寫「N落在[6.4, 10.0]」而不是「N要合理」。無法機械判定的標準等於沒有標準
2. **`known_bias`必填。** 每個模擬都有策略／建模假設，方向要寫出來（§4）
3. **`frozen_params`要標`spec_version`。** 沒有版本的模擬結果在設計改動後無法判斷是否仍有效

---

## 4. RPG模擬特有的不可信條件

出現以下任一情況，模擬結果不能直接當結論用。**每一條都要標出偏誤方向**，因為知道方向的偏誤仍然可用（當上界或下界）。

| 條件 | 偏誤方向 | 處理 |
|------|---------|------|
| 模擬玩家操作完美（不失誤、無反應時間） | **高估DPS、低估TTK** | 結果視為輸出上界；需要操作的技能／節點會被高估 |
| 沒有位置、走位、視線 | 高估近戰、低估遠程與範圍 | 標明；或加入簡化的移動時間成本 |
| 裝備用期望值代入而非抽樣 | **刪掉整條長尾**（`loot-and-rarity.md` §2.2） | 必須改成抽樣，否則掉落結論無效 |
| 敵人行為固定 | 低估變異、高估通關率 | 至少加入行為隨機性；標明 |
| 只跑一種archetype／策略 | 結論只對該策略成立 | 見economy Power `simulation-methodology.md` §4 |
| 戰鬥長度短於`2T`（狀態效果的持續時間） | 並發層數低於穩態預測（§2.5） | 依戰鬥長度分組報告 |
| build搜尋用貪心啟發式 | 高估直接數值節點、低估組合型節點 | 標明；重要節點另做定向驗證 |
| 閉環模擬假設最佳化的刷取策略 | **`k`偏高**（`rpg-general.md` §2.3） | 視為成長速度上界 |

**通用的模擬品質問題**（收斂不足、種子重用、RNG stream混用、樣本量不足）見economy Power的`simulation-methodology.md` §5–§6與§9，本指引不重複。

---

## 5. 來源層級

本Power的斷言依以下層級排序。**衝突時上層勝。**

| 層級 | 來源 | 為什麼在這個位置 |
|------|------|----------------|
| 1（最高） | **可自行推導的數學** | 使用者可以自己算一遍推翻它。本Power的公式行為、機率分布、期望值、極端值分析都在這一層 |
| 2 | **對實際實作的量測**（模擬輸出、遙測） | 對這個專案有效，但**不可外推到其他專案** |
| 3 | **引擎／平台官方文件** | 型別精度、序列化行為的權威來源；會隨版本變動，要標查核日期 |
| 4 | **公開設計文獻、GDC議程** | 有具名來源與推理，但多數未公開實際係數，且情境未必相同 |
| 5（最低） | **社群推測、wiki逆推的數值** | 逆推的數值常含錯誤且無法驗證。**不可作為斷言依據**，最多當作「有人這樣猜」 |

兩條使用規則：

1. **數學勝過慣例。** 「大家都這樣做」不能推翻「這個公式在這個條件下會歸零」
2. **量測勝過推測，但不能外推。** 你量到的留存率是你的遊戲的，不是通則

---

## 6. 會過期的斷言清單

以下是本Power內**會隨時間或情境變動**的斷言，全部屬`UNVERIFIED`或`MEDIUM`，**不可直接當設計依據**。查核日期：**2026-08-02**。引用其中任何一項時都要照實標明等級與校準方法。

| 斷言 | 位置 | 為什麼會過期 | 怎麼校準 |
|------|------|-------------|---------|
| 坦／補／輸出人口比15/15/70 | `class-and-party.md` §2.2 | 隨遊戲、市場、時期大幅變動 | 自家配對佇列的實際角色分布 |
| 各遊戲類型的典型TTK區間 | 未給具體值（刻意） | 隨品類與世代變動 | 自家playtest |
| 各類型的目標遊玩時長 | `stat-and-level-curves.md` §3.3 | 隨市場期待變動 | 產品決策＋實測 |
| 活動係數（多少時間真的在戰鬥）約60% | `stat-and-level-curves.md` §3.3 | 隨遊戲節奏差異極大 | 實測玩家的戰鬥時間占比 |
| 可接受的職業輸出落差 | `class-and-party.md` §3.2 | 需要同職業技巧變異的遙測 | 自家輸出分位距 |
| DR時間窗`W`的長度 | `status-effects.md` §5.3 | 與戰鬥長度強相關 | 實測典型戰鬥長度 |
| 玩家對掉落等待時間的忍受度 | `loot-and-rarity.md` §8 | 隨玩家群與競品變動 | 玩家調查＋流失分析 |
| 稀有度階比`R = 5` | `loot-and-rarity.md` §3.1 | 只是示例量級 | 由目標取得時間反推（§3.2） |
| 曲線指數`p = 2`／`r ∈ [1.05, 1.15]` | `stat-and-level-curves.md` §3.1 | 設計慣例，非唯一解 | 由目標時長反推（§3.3） |
| trap門檻`θ`／mandatory門檻`φ` | `skill-trees.md` §3.2、§4.1 | `θ`可由D／T／x推導，`φ`是慣例 | 用§3.2的反推式；`φ`看遙測的pick rate分布 |
| 各引擎的型別與序列化精度 | `stat-and-level-curves.md` §5.3 | 隨引擎版本變動 | 對應引擎官方文件 |

**不會過期的部分**：所有標`HIGH`的數學推導（幾何分布性質、三類傷害公式的代數行為與極端值、EHP推導、Little's law、coupon collector、等比與冪次求和、組合數、IEEE-754與整數範圍）。這些是數學，不隨時間變動，且使用者可以自行驗算。

---

## 7. 這份指引做不到什麼

- **不提供模擬腳本。** 本指引產出規格；腳本由`balance-tester`撰寫，骨架見economy Power的`simulation-methodology.md` §8
- **不涵蓋通用模擬方法論**（樣本量、收斂、種子、CRN、統計量格式）。刻意不重複，避免兩份文件漂移
- **無法驗證任何體驗性結論。** §1的下半表列出來了，這條界線要照實轉述給使用者
- **無法在archetype／內容情境清單缺失時執行§2.4與§2.6。** 那兩項的輸入必須由設計者提供，本Power不能替使用者定義archetype
- **通過標準的具體數值多屬設計判斷。** §2各節的區間（例如`[0.8N, 1.25N]`、彈性`≤ 2`）是本Power建議的起始值（`MEDIUM`），使用者應依專案調整；標準的**結構**（測什麼、看哪個量、怎麼機械判定）才是`HIGH`的部分
