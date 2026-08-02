---
inclusion: auto
---

# 語言慣例（繁體中文．台灣）

<!-- File Purpose / 本檔案用途: Language conventions (Traditional Chinese, Taiwan) / 繁體中文（台灣）語言慣例，涵蓋術語對照、排版規則、公式與數字的呈現方式、信心等級的標註措辭、以及規格文件不可使用的模糊詞彙。 -->

## English Summary

**Scope**: The wording and presentation conventions for everything this Power produces. The goal is not stylistic uniformity but **making numeric specs unambiguously citable by three parties at once — the engine team, QA, and the simulation scripts**. Terminology drift causes implementation-spec mismatches, and those failures are silent.

**Language selection** (§1): respond in the language the user writes in; default to Traditional Chinese (Taiwan) when undetectable. Simplified Chinese replies are acceptable, but **terminology still follows the Taiwan mapping** so a single spec never carries two vocabularies. Deliverables are written in Chinese with formulas and variable names in English.

**Terminology tables** (§2): general technical terms (Taiwan vs mainland usage), RPG domain terms, and a list of **proper nouns to leave untranslated** — TTK, DPS, EHP, DoT, CC, DR, pity, archetype, build, respec, trap option, mandatory node, snapshot, Little's law, coupon collector, Monte Carlo, buff/debuff, HIGH/MEDIUM/UNVERIFIED, DAG, and the numeric type names. Translating these would break correspondence with the literature and the implementation.

**Typography** (§3): no space between Chinese and Latin/numerals; half-width parentheses for English and numbers; tables preferred over prose for three or more parallel items; **error messages quoted verbatim, never translated**, because users need to search and match on them.

**Formula and number presentation** (§4):
- **Formulas always go in code blocks**, so the user can copy them out and recompute. This is a core discipline of this Power.
- Variable names use short English forms (`atk`, `def`, `HP`, `k`, `p`, `T`, `λ`) matching implementation field names.
- **Every result carries a verification line.** Numbers that cannot be recomputed from the document (simulation or telemetry output) must cite source and version.
- Thousands separators from four digits; probabilities carried to enough precision (`0.128%`, not `0.1%` — the difference between 1/781 and 1/1000 is 23%); **player-perceptible quantities always converted to time units** ("781 kills" must also say "= 4.34 hours at 20 s each"); expected values always accompanied by quantiles.

**Confidence-level phrasing** (§5): fixed templates for `HIGH` / `MEDIUM` / `UNVERIFIED`. Three rules: do not write `MEDIUM` as if it were `HIGH`; `UNVERIFIED` must come with a calibration method or you have simply handed the problem back; and a given number's level must be consistent within a document — cross-file references point at the original via `` `filename.md` §x.y `` rather than restating.

**Spec-document discipline** (§6): these words **may not appear as acceptance criteria** — 合理 (reasonable), 差不多 (about right), 應該沒問題 (should be fine), 比較平衡 (fairly balanced), 適當 (appropriate), 酌情調整 (adjust as appropriate), 視情況 (depending). They are not mechanically decidable, so they are equivalent to having no criterion at all. The section gives a rewrite table mapping each vague form to a decidable one.

**Out of scope** (§7): code style, player-facing UI copy (`kiro-i18n-expert`), narrative prose (`kiro-narrative-adventure-expert`). The terminology table is not exhaustive — for missing terms, pick the form common in Taiwan's technical community and stay consistent within the document.

---

本指引規範本Power所有產出的用字與呈現方式。目的不是文風統一，而是**讓數值規格可以被引擎團隊、QA、模擬腳本三方無歧義地引用**——術語漂移會造成實作與規格不符，而那類錯誤是靜默的。

---

## 1. 語言選擇

- **回應使用者使用的語言**；無法判斷時預設**繁體中文（台灣）**
- 使用者用簡體中文時可用簡體回應，但**術語仍照§2的台灣用語對照**（避免同一份規格出現兩套術語）
- 交付文件（規格表、模擬規格、Contract）一律用繁體中文，公式與變數名用英文（§4）

---

## 2. 術語對照

### 2.1 通用技術用語（台灣用法）

| 用 | 不用 |
|----|------|
| 貼圖 | 纹理／贴图 |
| 網格 | 网格（简体） |
| 匯出／匯入 | 导出／导入 |
| 效能 | 性能 |
| 記憶體 | 内存 |
| 預設值 | 默认值 |
| 程式 | 程序 |
| 檔案 | 文件 |
| 資料夾 | 文件夹 |
| 資料 | 数据 |
| 機率 | 概率 |
| 變數 | 变量 |
| 函式 | 函数 |
| 陣列 | 数组 |
| 迴圈 | 循环 |
| 快取 | 缓存 |
| 品質 | 质量 |
| 門檻／臨界值 | 阈值 |
| 最佳化／優化 | 优化 |

### 2.2 RPG領域用語

| 用 | 說明 |
|----|------|
| 屬性 | stat；主屬性／衍生屬性 |
| 數值 | 泛指遊戲內的數字設定 |
| 等級曲線 | level curve |
| 經驗值 | XP／experience |
| 傷害公式 | damage formula |
| 減傷 | damage reduction |
| 防禦 | def／armor |
| 穿透 | penetration |
| 暴擊率／暴擊倍率 | crit chance／crit multiplier |
| 掉落／掉率 | drop／drop rate |
| 稀有度 | rarity |
| 詞綴 | affix |
| 技能樹 | skill tree（「天賦樹」亦可，但同一份文件內只用一種） |
| 節點 | node |
| 狀態效果 | status effect |
| 疊層 | stack（動詞用「疊加」） |
| 刷新 | refresh |
| 持續時間 | duration |
| 抗性 | resistance |
| 免疫 | immunity |
| 控場 | crowd control（縮寫CC可直接用） |
| 遞減 | diminishing returns（縮寫DR可直接用） |
| 職業 | class |
| 隊伍 | party |
| 承傷／坦 | tank |
| 治療 | healer |
| 輸出 | damage dealer（數值上的輸出量用「輸出」） |
| 任務 | quest |
| 主線／支線 | main／side |
| 通關 | clear |
| 刷取 | grind（口語「刷」可用，正式規格用「刷取」） |

### 2.3 保留原文的專有名詞

以下**不要翻譯**，因為翻譯後會失去與文獻／實作的對應：

```
TTK、DPS、EHP、DoT、CC、DR、pity、archetype、build、respec、
trap option、mandatory node、snapshot、Little's law、
coupon collector、Monte Carlo、hitscan、AoE、buff、debuff、
HIGH／MEDIUM／UNVERIFIED、DAG、int32／float32／int64／float64
```

`buff`／`debuff`若需中文可用「增益／減益」，但同一份文件只用一種。

---

## 3. 排版

- **中文與英文／數字之間不加空白**：寫「使用ratio公式」「第50級」「掉率0.128%」，不寫「使用 ratio 公式」
- 半形括號用於英文與數字，全形括號用於中文
- 標點用全形（，。；：），程式碼區塊內照原樣
- 表格優先於散文：三項以上的並列比較一律用表格
- **錯誤訊息照原文引用**，不要翻譯（例如`Unknown action`），因為使用者要用它去搜尋與比對

---

## 4. 公式與數字的呈現

### 4.1 公式一律放程式碼區塊

理由：使用者要能複製去驗算。這是本Power的核心紀律（`POWER.md` Core Behaviors）。

```
dmg = atk × k/(k + def)
EHP = HP × (1 + def/k)
```

- **變數名用英文短名**（`atk`／`def`／`HP`／`k`／`p`／`T`／`λ`），讓它能直接對應到實作的欄位名
- 運算子用可複製的形式；`×`與`·`可用，但同一份文件內一致
- 多步推導要逐行寫出，不要跳步

### 4.2 每個結果附驗算行

```
1.12^50 ≈ 289.0
累積 = 100 × (289 − 1)/0.12 = 240,000
```

若某個數字無法在文件內驗算（來自模擬或遙測），要註明來源與版本。

### 4.3 數字格式

- 四位數以上加千分位：`137,846,528,820`
- 機率用百分比並保留足夠位數：`0.128%`不要寫成`0.1%`（差距是`1/781`與`1/1000`，23%的誤差）
- **玩家可感知的量一律換算成時間單位**：「781次擊殺」要同時寫「＝4.34小時（每次20秒）」
- 期望值旁邊一定附分位數：`均值4.34小時、P90 10.0小時、P99 20.0小時`

---

## 5. 信心等級的措辭

每個具體數值都要標等級（`POWER.md` Core Behaviors），措辭固定如下：

| 等級 | 措辭範本 |
|------|---------|
| `HIGH` | 「這是〈某個數學結果〉，可自行驗算」＋附算式 |
| `MEDIUM` | 「這是常見做法，理由是X；若你的Y不同則應調整」 |
| `UNVERIFIED` | 「這個數字屬`UNVERIFIED`，來自訓練資料的產業印象，**必須用你自己的數據校準**」 |

三條規則：

1. **不要把`MEDIUM`寫得像`HIGH`。** 「業界一般用1.15」是`UNVERIFIED`；「1.15讓末級成本是首級的X倍，屬〈某個區間〉」才是有依據的`MEDIUM`
2. **`UNVERIFIED`要一併給校準方法**，否則等於把問題丟回去（校準路徑見`verification-policy.md` §6）
3. **一份文件內同一個數字的等級要一致**。跨檔案引用時用`` `檔名.md` §x.y ``指向原處，不要重述

---

## 6. 規格文件的措辭紀律

交付給引擎團隊、QA或`balance-tester`的文件裡，**以下詞彙一律不可作為驗收標準**：

```
合理、差不多、應該沒問題、比較平衡、適當、酌情調整、視情況
```

它們無法機械判定，等於沒有標準。改寫成可判定的形式：

| 不可接受 | 改寫 |
|---------|------|
| 「TTK要合理」 | 「同等級`N ∈ [6.4, 10.0]`且無單向趨勢」 |
| 「掉率要適當」 | 「期望取得時間4.0–5.0小時，P90 ≤ 12小時」 |
| 「職業要平衡」 | 「加權整體價值的職業間離散度 ≤ X%，且無全情境最優職業」 |
| 「數值要調校」 | 「用`atk = HP/N + def`反推，目標`N = 8`」 |

模擬規格的完整格式見`verification-policy.md` §3。

---

## 7. 這份指引做不到什麼

- **不規範程式碼風格。** 變數命名在規格層用英文短名（§4.1），實際實作的命名規範由對應引擎團隊決定
- **不涵蓋UI文案與遊戲內文字。** 玩家可見文字的語氣、字數限制、多語排版屬`kiro-i18n-expert`
- **不涵蓋敘事文體。** 劇情與對話的文風屬`kiro-narrative-adventure-expert`與敘事設計角色
- **§2的對照表不完整。** 遇到表上沒有的詞，原則是「選台灣技術社群通用的寫法，並在同一份文件內保持一致」
