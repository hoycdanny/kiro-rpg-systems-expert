# Kiro RPG系統設計專家

[English](README.md) | [繁體中文](README_ZH.md) | [简体中文](README_CN.md) | [日本語](README_JP.md) | [한국어](README_KR.md)

> **語言可用性說明**：README提供5種語言。steering（領域知識）以繁體中文撰寫，但**每一份的開頭都有English Summary區段**，所以不讀中文正文也能判斷該讀哪一份並取得關鍵結論。Power本身會以你使用的語言回應。若遇到語言障礙請開issue。

把你的IDE變成**RPG/ARPG系統數值顧問**。涵蓋屬性與等級曲線、傷害公式、技能樹、掉落與稀有度、狀態效果疊加、職業與隊伍分工、任務gating，以及最關鍵的——**把這些系統交給模擬驗證的量化規格**。

內含**11份領域知識檔（3,300餘行）**、**21份JSON數值範本**、**9個顧問工作流程**。每個數字都附上產生它的公式、可在前提改變時自行重算的反推路徑，以及顯性的信心等級。

## 這是顧問，不是加速器

這個差別會實際改變你得到的答案：

| 你問 | 加速器回答 | 本Power回答 |
|---|---|---|
| 「傷害公式該用哪個？」 | `dmg = atk - def` | 先問：等級上限多少？`atk`與`def`怎麼成長？減法公式只有在`def/atk`固定時才是尺度不變的，否則防禦的槓桿會在等級區間兩端差約46倍——前期防禦是唯一有用的屬性，後期近乎廢屬性。 |
| 「傳說裝掉率設多少？」 | 0.1% | 給期望值**與P90/P99**。不管`p`選多少，約10%玩家要花2.3倍期望時間、約5%要花3倍。難度要對著P90玩家authoring，不是對著平均。 |
| 「這棵技能樹好不好？」 | 看起來很豐富！ | 扣掉必選節點後的實際決策空間：40選20、其中8個必選時，從1,378億種降到2.26億種——**小610倍**——而玩家仍要為它付8點。 |
| 成功標準 | 數值表填滿了 | 你知道這組數值在什麼假設下成立、哪個參數是知識邊界、哪裡會崩 |

**三條不可妥協的原則：**

1. **任何數值都要附上它在閉環裡的位置與反推路徑。** 正確性不來自「某款遊戲也這樣設」，而來自「這組值能不能反推回目標遊玩時長與目標擊殺次數」。
2. **期望值不是玩家體驗，分布才是。** 掉落、暴擊、狀態命中都是隨機過程，而玩家抱怨的是尾端。
3. **信心等級顯性標明。** `HIGH`（可推導的數學，你可以自己算一遍推翻它）、`MEDIUM`（設計慣例，附理由）、`UNVERIFIED`（來自訓練資料的產業印象——**必須**用自家遙測校準）。

## 核心概念

全文使用的術語，不需要一開始就全部理解。

- **閉環**——`屬性 → 傷害 → 擊殺時間 → 掉落速率 → 裝備成長 → 屬性`。這是正回饋環。沒有隨機裝備掉落的遊戲沒有這個環，數值容錯高一個量級。
- **TTK**（Time To Kill）——擊殺目標要多久。它的下限`N ≥ HP/atk`與公式無關：防禦只能把它往上推。
- **EHP**（Effective HP）——經減傷折算後的等效HP。它的**形狀**因公式而異：減法是超線性、ratio是**線性**、乘算是**指數**。
- **尺度不變性**——TTK不隨等級漂移的條件。三類公式各有一個。
- **trap option／mandatory node**——沒人該選的節點／所有人都必選的節點。兩者都可量化，而且兩者都是bug。
- **pity（保底）**——失敗K次後保證取得。它的期望值代價恰好等於它切掉的尾端機率，所以幾乎是免費的。
- **coupon collector**——收集`m`件不同物品要`(m/p)·H_m`次擊殺，不是`m/p`。20件時低估3.6倍。
- **Little's law**——狀態效果的並發層數是`λ·T`（施加速率×持續時間）。這是**推導量**，不是你設定的值。
- **`HIGH`／`MEDIUM`／`UNVERIFIED`**——本Power為每個數字標註的信心等級。

## 功能

- **閉環誤差分析**——量化10%的authoring誤差如何在10個裝備階後變成2.59倍，以及為什麼每一段看起來都線性、合起來卻是指數
- **三類傷害公式**——完整代數行為、極端值與崩壞條件、尺度不變性條件、反推目標擊殺次數
- **屬性與曲線設計**——衍生圖必須是DAG、等級與XP曲線的封閉式、目標時長反推、暴擊定價、數值型別精度上界
- **技能樹健康度**——可推導的trap門檻`θ`、mandatory node偵測、決策空間實際計算、respec政策的影響
- **掉落與稀有度**——期望取得時間、長尾與掉率無關、巢狀表的除法陷阱、保底代價、套裝收集低估
- **狀態效果**——六種疊加規則與各自的數值後果、Little's law並發推導、DoT階梯函數、snapshot漏洞、CC遞減上界
- **職業與隊伍**——可計算的配對閒置率、單一最優職業偵測、為什麼內容組成**就是**平衡權重、多人`1/N²`難度衰減
- **任務與進度**——rusher與completionist落差推導、五類gating失效模式、進度DAG可達性檢查、夾制手段
- **驗證交接**——8項模擬情境與可機械判定的通過標準、來源層級、標了日期的會過期斷言清單
- **21份JSON範本**——上述每個系統的起始點，每個欄位都帶`steering_ref`指向推導處與`calibration_required`清單

## 架構

本Power是**Knowledge Base型態**：純知識，無MCP server，無外部依賴。

```
使用者（自然語言）
    → AI層：理解意圖、檢查前提、選擇要讀哪份steering
        → 本Power＝領域知識層
             POWER.md · 11份steering · 21份數值範本
            → balance-tester：實際執行模擬
```

| 層 | 負責 | 不負責 |
|---|---|---|
| AI層 | 意圖理解、前提釐清、把知識套用到你的具體數字上 | 記住領域知識（會過時，所以放在這裡） |
| 本Power | 公式、極端值、反推路徑、判定門檻、模擬規格、信心等級 | 執行模擬、引擎實作、體驗判斷 |
| `balance-tester` | 撰寫與執行模擬腳本、回報統計量 | 決定測什麼、通過標準（那在`verification-policy.md`） |

**為什麼知識不放在agent prompt**：手抄在prompt裡的領域知識會過時且無法獨立更新。上游專案的`unity-team`曾在prompt裡累積**7處實際不存在的API**。所以不要把本Power的內容複製回agent prompt——agent需要時會來讀。

## 前置需求

- [Kiro IDE](https://kiro.dev/docs/getting-started/installation)

就這樣。不需要MCP server、不需要Node.js、不需要遊戲引擎。產出是可攜的公式與參數表，不是綁引擎的資產。

## 安裝

Kiro → 左側Powers面板 → `+` → **Add Custom Power** → 選擇本專案根目錄（或填入repo URL）。

安裝後確認`~/.kiro/powers/installed/kiro-rpg-systems-expert/`底下有`POWER.md`、`steering/`、`templates/`。

### 安裝Steering-First hook（建議）

本Power的正確性依賴「回答前先讀對應的steering」。Hook把這件事從自律變成強制：

```bash
mkdir -p .kiro/hooks
cp hooks/rpg-steering-first.json .kiro/hooks/
```

Hook的觸發時機是`UserPromptSubmit`，動作是`agent`（附加靜態prompt到context）。它**不執行指令、不讀寫檔案、不發網路請求**。詳見[`hooks/README.md`](hooks/README.md)。

> ⚠️ **Hook在subagent不生效。** 若你透過subagent呼叫本Power（上游多agent管線就是這樣），Steering-First只靠`POWER.md`的行為規範。這也是為什麼同一條規則寫在兩個地方——不要因為裝了hook就把行為規範拿掉。

### 語言

本Power以你使用的語言回應，無法判斷時預設繁體中文。要固定語言，在專案建立`.kiro/steering/language-override.md`：

```markdown
---
inclusion: auto
---
# Language Override
- Respond in English for all interactions.
```

### 驗證是否生效

問一個應該觸發前提檢查、而不是立刻給數字的問題：

```
我在做一個ARPG，傷害公式該用哪個？
```

**預期結果**：它會**先**問等級上限與減傷來源有幾個，再推薦公式，並說明每個答案為什麼會改變推薦。如果它直接丟給你`dmg = atk - def`，那就是Power沒載入。

## 使用方式

描述你在做什麼，本Power會選對應的工作流程與steering。

### 範例提問

```
「幫我設計一款40小時ARPG的數值」
「我要同等級敵人8下死，atk該設多少？」
「什麼XP曲線能讓玩家40小時到50級？」
「想讓期望取得時間4小時，傳說裝掉率設多少？」
「這棵技能樹健康嗎？我有40個節點、20點。」
「三個玩家同時施加這個流血debuff該怎麼疊？」
「我的遊戲沒人玩坦克，這件事的實際代價是多少？」
「我的30級玩家在碾壓為30級設計的內容，為什麼？」
「上線前幫我看一遍這組數值」
「幫我寫給balance-tester的模擬規格」
```

### 顧問工作流程

九個工作流程共用同一個外框——**Intake**（釐清前提）→ **Model**（決定結構）→ **Derive**（反推參數）→ **Hand off**（交付驗證）。

| # | 工作流程 | 觸發語句 |
|---|---|---|
| 1 | 新專案數值架構建立 | 「該怎麼開始」「給我一份數值表」 |
| 2 | 傷害公式選型與參數反推 | 「用哪個公式」「幾下擊殺怎麼調」 |
| 3 | 等級與XP曲線從目標時長反推 | 「升級要多少XP」「多久滿級」 |
| 4 | 掉落表與稀有度階梯設計 | 「掉率設多少」「玩家刷不到」 |
| 5 | 技能樹健康度診斷 | 「這棵樹好不好」「這節點有人選嗎」 |
| 6 | 狀態效果疊加規格化 | 「buff怎麼疊」「控場鏈上限」 |
| 7 | 職業與隊伍平衡診斷 | 「避免單一最優職業」「沒人玩坦克」 |
| 8 | 既有數值健檢（紅旗掃描） | 「這樣合理嗎」「改一處整體卻崩了」 |
| 9 | 模擬規格交付 | 「怎麼驗證」「什麼算平衡」 |

### 示範：40小時ARPG的數值

這是[`workshop/arpg-numbers-from-scratch.md`](workshop/arpg-numbers-from-scratch.md)的精簡版。順序不可換——每一步都為下一步設下約束。

**階段一：前提與閉環。** 先定`HP/atk`比會設下擊殺次數的**下限**。防禦只能把它往上推，所以在定這個比之前就選公式，常見結果是目標根本不可達。

```
我在做單機ARPG。目標遊玩時長40小時到滿級，等級上限50，
隨機裝備掉落是主要成長來源，單一角色，沒有PvP。技能點可付費重置。

先從閉環開始：定出 HP/atk 比，並告訴我它對同等級擊殺次數設下什麼下限。
```

**階段二：公式，然後是滿足它的曲線。** 曲線服從公式的尺度不變性條件，不是反過來。

```
我要同等級敵人8下死。等級上限50、約有4個減傷來源，
幫我選傷害公式、寫下它的尺度不變性條件、反推參數，
然後定義極端值行為與 def 下界。
```

```
接著是屬性與等級曲線，要滿足上一步的尺度不變性條件。
從40小時反推係數，並明確標出活動係數。確認衍生圖是 DAG。
```

**階段三：掉落，閉環增益實際上在這裡決定。**

```
五個稀有度階、最高階有20件物品、每次擊殺20秒，
我想讓最高階的期望取得時間是4小時。給我階梯、特定物品的機率、
P90與P99，以及一個保底門檻與它的期望值代價。
```

**階段四：驗證手算不到的部分。**

```
幫我寫給 balance-tester 的模擬規格。優先做同等級TTK與閉環敏感度。
通過標準必須可機械判定，並告訴我我的哪些問題模擬回答不了。
```

## 本Power做不到什麼

明講，因為上游agent會把這些限制照實轉述給使用者。

- **不判斷你的遊戲好不好玩。** 它算得出TTK是8下、期望掉落時間4.34小時、決策空間2.26億種build；8下擊殺**打起來**爽不爽需要playtest → `kiro-usability-expert`。
- **不寫引擎程式。** 公式與表格是可攜的。ScriptableObject、DataTable、浮點與定點的取捨、執行期效能屬引擎團隊。只在數值精度會改變設計結論時介入。
- **不設計經濟與變現。** 掉落機率的數學在這裡；軟硬貨幣分層、IAP階梯、抽卡期望成本、留存漏斗屬`kiro-economy-balancing-expert`。交界是掉落：**作為戰力來源在這裡，作為付費繞道在economy**。
- **不做連線架構。** 「傷害必須由伺服器決定」是它會提醒的前提；狀態同步、延遲補償、防作弊屬`kiro-mmo-netcode-expert`。
- **不寫敘事內容。** 任務的**結構**（DAG、gating、可達性）在這裡；劇情、角色、對話屬`kiro-narrative-adventure-expert`。
- **不執行模擬。** 它產出規格——模擬什麼、看哪些統計量、什麼算通過。腳本由`balance-tester`負責；通用模擬方法論在`kiro-economy-balancing-expert`的`simulation-methodology.md`，本Power刻意不重複。
- **不知道任何商業遊戲的實際數值。** 本repo裡所有具體數字，要嘛是為說明數學行為而構造的，要嘛標了`UNVERIFIED`。

## 專案結構

```
kiro-rpg-systems-expert/
├── POWER.md                          # 主文件：架構、setup、9個工作流程、錯誤處理
├── steering/                         # 11份領域知識檔（3,300餘行）
│   ├── advisory-engagement.md         #   ← 入口，任何任務先讀這份
│   ├── rpg-general.md                 #   閉環、誤差放大、設計順序、阻尼
│   ├── stat-and-level-curves.md       #   屬性、DAG、XP曲線、時長反推、精度
│   ├── damage-formulas.md             #   三類傷害公式（技術核心）
│   ├── skill-trees.md                 #   trap／mandatory量化、決策空間
│   ├── loot-and-rarity.md             #   幾何長尾、巢狀表、保底、coupon collector
│   ├── status-effects.md              #   六種疊加規則、Little's law、snapshot、CC上界
│   ├── class-and-party.md             #   閒置率、內容權重、1/N²縮放
│   ├── quest-and-progression.md       #   rusher／completionist落差、gating、夾制
│   ├── verification-policy.md         #   模擬交接、來源層級、會過期的斷言
│   └── language-zh-tw.md              #   術語、排版、信心等級措辭
├── templates/                        # 21份JSON數值範本
│   ├── damage-formulas/               #   3：減法、ratio、乘算減傷
│   ├── level-curves/                  #   3：冪次、等比、章節夾制
│   ├── loot-tables/                   #   3：稀有度階梯、保底、套裝收集
│   ├── skill-trees/                   #   2：分支門檻、純點數清單
│   ├── status-effects/                #   2：疊加規則、CC遞減
│   └── simulation-specs/              #   8：每個驗證情境各一份
├── hooks/
│   └── rpg-steering-first.json       # Steering-First強制（UserPromptSubmit）
├── workshop/                         # 複製貼上式實作教學
│   ├── arpg-numbers-from-scratch.md   #   閉環完整（ARPG）
│   └── jrpg-party-balance.md          #   閉環不存在（JRPG，無掉落）
├── LICENSE
└── README.md
```

## 疑難排解

| 問題 | 原因與處理 |
|---|---|
| 它沒問任何前提就給公式 | Power沒載入，或hook沒安裝。確認Powers面板裡有它；跑上面的「驗證是否生效」 |
| 它只給期望值，沒有P90/P99 | 它沒讀`loot-and-rarity.md`。要它讀那份並重新給出分布 |
| 它引用的節號你找不到 | 交叉引用格式是`` `檔名.md` §x.y ``。要它重讀該檔並引用實際節號——**不要接受找不到推導的數字** |
| 它拒絕判斷你的技能樹 | 這是預期行為。`rel(i, A)`需要archetype清單，而本Power不會替你定義。請提供你的archetype |
| 它拒絕判斷職業平衡 | 這是預期行為。它需要內容組成權重，因為內容組成**就是**平衡權重 |
| 它說目標擊殺次數「不可達」 | 這是正確的，不是bug。`N ≥ HP/atk`與公式無關。提高`atk`或降低`HP` |
| 你的數值用了`UNVERIFIED`的值 | 那些是量測的起始點，不是設計依據。各項的校準路徑見`verification-policy.md` §6 |
| 模擬比值偏離0.693／2.303／4.605 | 若沒有保底、漸增機率或智慧掉落，那是模擬或掉落實作的bug。先修它再解讀結果 |
| subagent裡沒載入steering | 已知限制——hook在subagent不生效。明確要求subagent去讀 |

## 接進multi-agent studio

1. **安裝** Power（見上）
2. **`.kiro/steering/global/powers-registry.md`**——在Agent ↔ Power對照表加一列
3. **`rpg-systems-expert.md`**——加「領域知識來源」章節與「任務領域 → steering檔案」對照表，並寫明規範衝突優先順序：**實際錯誤訊息 > Power > 本專案規範**
4. **刪掉agent prompt裡被本Power取代的手抄知識。** 這步最容易被跳過，但不刪就等於留了第二份會過時的副本，整個整合的意義就沒了

**驗證方式**：用subagent委派該agent做一次診斷任務，要它回報讀了哪些steering並引用其中一句具體內容。**答不出具體內容就是沒真的讀到。**

## 相關

- 上游專案：[kiro-multi-agent-game-studio](https://github.com/hoycdanny/kiro-multi-agent-game-studio)
- 參考範本：[`kiro-slot-game-expert`](https://github.com/hoycdanny/kiro-slot-game-expert)
- 品質標準參照：[`kiro-unity-accelerator`](https://github.com/hoycdanny/kiro-unity-accelerator)
- 受益agent：`rpg-systems-expert`

## 貢獻

見[CONTRIBUTING.md](CONTRIBUTING.md)。摘要：**數字必須可手算驗證、信心等級必填、術語必須一致**——錯的交叉引用會讓讀者失去驗算你的能力。

## License

MIT。見[LICENSE](LICENSE)。
