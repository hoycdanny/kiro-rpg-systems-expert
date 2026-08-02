# 數值範本（Templates）

21份JSON範本，涵蓋傷害公式、等級曲線、掉落表、技能樹、狀態效果與模擬規格。

**這些範本是填空起點，不是可直接上線的數值。** 每份的`_meta.calibration_required`列出了必須用自家數據覆蓋的參數；`_meta.confidence`標明哪些欄位是可驗算的數學（`HIGH`）、哪些是設計慣例（`MEDIUM`）、哪些是必須校準的產業印象值（`UNVERIFIED`）。

---

## 怎麼用

1. **先讀對應的steering**，不要直接改JSON。範本裡的每個欄位都有`steering_ref`指向推導處——不知道某個值為什麼是那樣就去讀它
2. **複製到自己的專案**（建議`.kiro/rpg-specs/`），不要改本Power的內建範本
3. **逐項處理`calibration_required`**。沒處理完的欄位，任何從它算出來的結論都不可信
4. **檢查`red_flags_to_check`**（設計範本）或`trap`（模擬規格）。這是該領域最常見的錯誤清單
5. **把`handoff_simulation`指向的模擬規格交給`balance-tester`**

**載入優先序**：使用者專案內的客製範本優先於本Power的內建範本。

---

## 共通欄位

範本分兩類，`_meta`是兩類共通的，其餘欄位依類別而異。

**全部21份都有：**

| 欄位 | 用途 |
|------|------|
| `_meta.template_id` / `template_version` | 識別與版本 |
| `_meta.steering_ref` | 推導出處（`檔名.md §節號`） |
| `_meta.used_by_workflow` | 對應`POWER.md`的哪個Advisory Workflow |
| `_meta.confidence` | 各部分的信心等級 |
| `_meta.calibration_required` | **必須用自家數據覆蓋的參數** |
| `_meta.checked_date` | 查核日期（`UNVERIFIED`項目的時效基準） |

**設計範本（前13份：damage-formulas／level-curves／loot-tables／skill-trees／status-effects）另有：**

| 欄位 | 用途 |
|------|------|
| `red_flags_to_check` | 該領域最常見的錯誤 |
| `handoff_simulation` | 對應的模擬規格路徑 |
| `parameters` | 你要覆蓋的實際數值 |

**模擬規格（`simulation-specs/`的8份）另有：**

| 欄位 | 用途 |
|------|------|
| `simulation.*` | 與`verification-policy.md` §3的YAML欄位一對一 |
| `simulation.pass_criteria` | **可機械判定的通過標準** |
| `simulation.known_bias` | 該模擬的偏誤方向（必填） |
| `interpretation` | 怎麼解讀輸出、什麼結果代表結構問題 |
| `trap` / `most_common_trap` | 該情境特有的陷阱（取代`red_flags_to_check`的角色） |

模擬規格**刻意沒有**`red_flags_to_check`：它們驗證的是別人的設計，該報告的偏誤在`known_bias`、該注意的陷阱在`trap`。

---

## `damage-formulas/`（3份） → Workflow 2

三類公式的代數行為完全不同，而**選錯公式無法靠調參數補救**。

| 檔案 | 何時用 | 主要風險 |
|------|--------|---------|
| `subtractive.json` | 等級區間窄（≤30）、減傷來源少、數字要可讀、刻意要壓迫感 | 槓桿隨等級漂移（兩端差約46倍） |
| `ratio.json` | 等級區間寬（>30）、減傷來源多、要可審計 | 忘了讓`k`隨等級成長；負def造成負傷害 |
| `multiplicative-reduction.json` | 少量來源且需要明確%語意 | 相乘疊加指數失控（五個50%＝EHP 32倍） |

三者共用的第一步：算`N_min = ceil(HP/atk)`確認目標可達。減傷只能把N往上推。

## `level-curves/`（3份） → Workflow 3

| 檔案 | 何時用 | 特性 |
|------|--------|------|
| `polynomial-p2.json` | 等級上限 ≤60 | 落差是比例式，會隨等級放大 |
| `geometric-r112.json` | 上限高或要明顯後期變慢 | 落差是固定絕對級數，不隨等級放大 |
| `chapter-capped.json` | 有大量選配內容時的夾制層 | 唯一提供保證上界的手段 |

三份都要求：`t`（每次擊殺秒數）必須來自傷害公式，不是獨立猜的。

## `loot-tables/`（3份） → Workflow 4

| 檔案 | 處理什麼 | 最重要的一件事 |
|------|---------|--------------|
| `geometric-rarity-r5.json` | 稀有度階梯與分位數 | 巢狀表必須算到「特定物品」層（`P(稀有度)/M`） |
| `pity-protected.json` | 硬保底／漸增保底／重複轉換 | 保底的代價恰等於它切掉的尾端機率——幾乎是免費的 |
| `set-collection.json` | 套裝收集 | 期望次數是`(m/p)·H_m`，不是`m/p` |

分位數比值`0.693 / 2.303 / 4.605`**與掉率無關**。調掉率只會平移尾端，不會改變形狀。

## `skill-trees/`（2份） → Workflow 5

| 檔案 | 樹型 | 可否手工平衡 |
|------|------|-------------|
| `branch-gated.json` | 分層＋分支門檻 | 可以（但需算過） |
| `flat-point-pool.json` | 純點數清單（無前置） | 需抽樣 |

兩份都有一個**阻斷式前提**：archetype清單必須由設計者提供。缺了就停止判定，不要用推測的archetype產出看似量化的結論。

`θ`不要用固定的0.8——用`θ = [(1−D)^{1/T}·(1+x) − 1]/x`反推。

## `status-effects/`（2份） → Workflow 6

| 檔案 | 處理什麼 |
|------|---------|
| `stacking-rules.json` | 六種疊加規則、並發層數`λT`、DoT tick、snapshot vs dynamic、抗性模型 |
| `cc-diminishing-returns.json` | CC遞減的上界`T/(1−q)`、類別、時間窗、計數器範圍 |

並發層數是**推導量不是設定值**。設計者想的是`m`，玩家承受的是`λT·m`。

## `simulation-specs/`（8份） → Workflow 9

欄位名與`verification-policy.md` §3的YAML格式一對一對應，可直接轉成YAML交付。

| 檔案 | 對應 | 優先度 |
|------|------|-------|
| `same-level-ttk.json` | §2.1 | **必測，最高** |
| `cross-level-matrix.json` | §2.2 | 高 |
| `drop-time-distribution.json` | §2.3 | 高（附自我驗證機制） |
| `build-search.json` | §2.4 | 有技能樹時必測 |
| `status-concurrency.json` | §2.5 | 有狀態效果時必測 |
| `class-content-matrix.json` | §2.6 | 有多職業時必測 |
| `closed-loop-sensitivity.json` | §2.7 | **最推薦優先做** |
| `multiplayer-scaling.json` | §2.7（`class-and-party.md` §4.3） | 有多人內容時必測 |

三條交付規則：

1. `pass_criteria`必須可機械判定。寫「N落在[6.4, 10.0]」而不是「N要合理」
2. `known_bias`必填。每個模擬都有策略假設，方向要寫出來
3. `frozen_params`要標`spec_version`。沒有版本的模擬結果在設計改動後無法判斷是否仍有效

通用模擬方法論（tick粒度、樣本量、RNG stream、種子管理、收斂判斷）在`kiro-economy-balancing-expert`的`simulation-methodology.md`，本Power刻意不重複。交付時兩份一起給。

---

## 交叉依賴

範本之間不是獨立的。改動的傳播路徑：

```
damage-formulas/*  ──┬─→ level-curves/*        （t 來自傷害公式的 N × 攻擊間隔）
                     ├─→ loot-tables/*         （擊殺時間決定掉落速率）
                     └─→ skill-trees/*         （節點步長要 ≥ 1/(N−1)）

level-curves/*     ──┬─→ chapter-capped.json   （曲線形狀決定 rusher/completionist 落差）
                     └─→ skill-trees/*         （B = L_max，點數預算來自等級上限）

status-effects/*   ────→ damage-formulas/*      （減防 debuff 必須套用 def 下界）

全部            ────→ simulation-specs/closed-loop-sensitivity.json
```

**改任一環的數值，要同時檢查下游兩環**（傷害→TTK→掉落速率）。單獨最佳化一環是RPG數值最常見的失敗模式。

---

## 這些範本做不到什麼

- **不提供任何商業遊戲的實際數值。** 所有具體數字都是為說明數學行為而構造的範例
- **不判斷好不好玩。** 範本能算出TTK是8下、掉落期望4.34小時；「打起來爽不爽」需要playtest
- **不是引擎實作。** 在Unity寫成ScriptableObject、在Unreal寫成DataTable由對應引擎團隊處理
- **`UNVERIFIED`的欄位不要直接用。** 它們的價值只在提供一個起始值好讓你開始量測
