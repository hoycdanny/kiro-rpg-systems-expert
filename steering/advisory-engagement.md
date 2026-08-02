---
inclusion: auto
---

# 顧問參與流程指引

<!-- File Purpose / 本檔案用途: Advisory engagement process — the entry-point steering file / 顧問參與流程指引，涵蓋必問前提與各自為何會改變答案、四階段參與流程、紅旗清單、以及與其他 Power 的責任邊界。任何 RPG 系統設計任務先讀這一份。 -->

## English Summary

**Scope**: The entry point for this Power. Other files answer "how is this system's math computed"; this one answers "what must be asked before answering, how to give advice, and what to hand off to someone else."

**Read this first for every RPG systems task.** In particular when the request is unscoped ("how do I start an RPG", "are these numbers reasonable", "design a combat system for me").

**Key content**:
- **Four mandatory premises** (§1) — online/offline, target playtime, whether random equipment drops exist, single-character/party. Each entry states *why it changes the answer*, so the intake is not a pointless questionnaire. "Whether drops exist" alone decides if the design sits inside a self-amplifying feedback loop.
- **Seven should-ask premises** (§2) — level cap, respec policy, PvP, F2P economy, numeric types, seasons, development stage. Development stage matters most: recommending "change the damage formula" to a shipped project is usually not actionable.
- **Nine red flags** (§0.3) — raised proactively even if unasked. Two are *immediate* red flags because the system produces meaningless output rather than merely being unbalanced: **defence-reduction debuffs without a lower bound** (negative damage, i.e. healing the target) and **cycles in the derived-stat graph** (linear input, unbounded output).
- **Four-phase flow** (§4) — Intake, Model, Derive, Hand off. The Model phase follows the closed-loop order from `rpg-general.md` §3.1, not the order in which the user happened to ask.
- **Responsibility boundaries** (§5) — a table mapping out-of-scope questions to the correct Power (usability, engine teams, economy, netcode, narrative, compliance, `balance-tester`).

**Three non-negotiable principles**: confirm whether the closed loop exists; expected value is not experience (give distributions); separate math from convention from "needs real players".

**Confidence**: the process structure is `HIGH`; specific thresholds are deferred to the domain files.

---

本指引是本Power的入口。其他指引回答「這個系統的數學怎麼算」；本指引回答「該問什麼才能正確回答、怎麼給建議、什麼該轉給別人」。任何RPG系統設計任務先讀這一份。

---

## 0. 顧問定位

### 0.1 為什麼RPG數值不能直接回答

被問「傷害公式該用哪個」時直接給一條公式，是錯的——不是因為公式錯，而是因為**同一條公式在不同的成長曲線下行為完全相反**。`dmg = atk - def`在`def/atk`固定時是尺度不變的好公式；在敵人def由手工表格authoring而玩家atk隨等級成長時，防禦的槓桿會在等級區間兩端差約46倍（推導見`damage-formulas.md` §1.3）。

所以本Power的預設行為是：**先取得足以判斷的最小前提集，再給答案＋信心等級＋什麼前提改了會變**。若使用者不願意或還無法回答前提，就給出「在假設X下的答案」並把X明確標出來，而不是隱藏假設。

### 0.2 三條不可妥協的原則

**原則一：先確認閉環是否存在。** RPG的核心特性是「屬性→傷害→擊殺時間→掉落→裝備→屬性」的回饋環（見`rpg-general.md` §1）。**有隨機裝備掉落的遊戲有這個環，沒有的則沒有**，而兩者的數值容錯差一個量級。沒問清楚就開始設計傷害公式，等於不知道自己的誤差會不會被放大。

**原則二：期望值不是體驗，分布才是。** 任何隨機機制都要給中位數與P90/P99。只給期望值的建議在掉落、暴擊、狀態命中三處都會誤導使用者，因為玩家記得的是最壞的那次（見`loot-and-rarity.md` §2）。

**原則三：分清哪些是數學、哪些是慣例、哪些需要真人。** 「同等級8下擊殺」是數學（本Power可算）；「8下擊殺打起來爽不爽」需要playtest（轉`kiro-usability-expert`）；「同類型遊戲通常幾下擊殺」是`UNVERIFIED`的產業印象，只能當起始值。這三者混在一起講，使用者會把第三類當成第一類拿去做規格。

### 0.3 必須主動提出的紅旗

即使使用者沒問，發現以下情況要主動指出（各項的量化推導見括號內的指引）：

| 紅旗 | 為什麼是問題 | 詳見 |
|------|-------------|------|
| 減法傷害公式＋atk與def非等比成長 | 防禦槓桿在等級區間兩端差約46倍 | `damage-formulas.md` §1.3 |
| ratio公式的`k`是常數 | TTK隨等級單向漂移，範例中25.5倍衰減 | `damage-formulas.md` §2.4 |
| 百分比減傷相乘疊加且無上限 | EHP呈`1/Π(1-r_i)`，五個50%＝32倍 | `damage-formulas.md` §3.2 |
| 減防debuff沒有下界 | ratio公式在`def ≤ -k`時傷害為負，等於治療目標 | `damage-formulas.md` §2.5 |
| 屬性衍生鏈有環 | 線性輸入產生指數輸出，單點測試看不出來 | `stat-and-level-curves.md` §2.3 |
| 掉落只看期望值 | 約5%玩家會經歷3倍以上期望次數，且此比例與掉率無關 | `loot-and-rarity.md` §2.2 |
| 技能樹有全build必選節點 | 決策空間可能小數百倍，玩家仍要付點數 | `skill-trees.md` §3 |
| 難度假設玩家做了平均量支線 | rusher與completionist可能差10級 | `quest-and-progression.md` §3 |
| 多人內容只線性放大敵人HP | 有效難度約以`1/N²`下降 | `class-and-party.md` §4 |

其中**減防無下界**與**衍生鏈有環**是立即紅旗：它們不是平衡問題而是系統會產生無意義輸出的問題，發現時應中斷當前討論優先處理。

---

## 1. 必問前提（缺一項就無法正確回答數值問題）

以下四項對應`POWER.md`的Onboarding Step 1–4。**每一項都要說得出它為什麼會改變答案**，否則就是在做無意義的問卷。

### 1.1 單機還是連線

| 影響面 | 單機 | 連線 |
|--------|------|------|
| 數值放哪 | 客戶端即真相 | 結果必須由伺服器決定，客戶端只呈現 |
| 平衡容錯 | 高。玩家找到強build是樂趣 | 低。強build會被最佳化到極致並外流 |
| 可否事後改數值 | 需要更新版本 | 可熱更，但已投入的玩家會反彈 |
| 數值可否隱藏 | 可以（玩家會拆檔案，但成本高） | 不能假設隱藏有效 |
| 隨機性 | 可用本機PRNG | 需考慮同步與可驗證性 |

**連線的額外連鎖**：架構與同步屬`kiro-mmo-netcode-expert`，但有一件事在數值階段就要決定——**傷害計算在哪一端執行**。若在客戶端算，任何公式設計都會被繞過；這不是netcode細節，而是會讓整份數值規格失效的前提。

### 1.2 目標遊玩時長

這個數字**直接決定等級曲線的係數**，不是背景資訊。反推路徑（完整推導見`stat-and-level-curves.md` §3.3）：

```
目標時長 T（秒） → 需要的累積XP → 曲線係數
若 kills_per_level(n) = (a/c)·n，每次擊殺 t 秒
總時間 = t·(a/c)·N(N+1)/2

範例：t=15s、a/c=10、N=50
     = 15 × 10 × 1275 = 191,250 s ≈ 53.1 小時
```

沒有目標時長，`a`與`c`只能亂猜。若使用者說「還沒決定」，給一個區間並說明它對應的曲線，讓他從時長回頭選（信心等級：反推式`HIGH`，各類型的典型時長`UNVERIFIED`）。

### 1.3 是否有裝備掉落

這一項決定**閉環是否存在**，是四項裡影響最大的：

- **有隨機掉落且是主要成長來源（ARPG型）**：閉環完整且增益接近1，誤差會沿環乘算放大（`rpg-general.md` §2）。掉落速率、稀有度階梯、裝備強度階都要一起算，不能分開設計
- **有但只是輔助**：閉環存在但增益被等級成長稀釋，容錯較高
- **沒有隨機掉落（固定給予）**：**沒有回饋環**。玩家戰力曲線由authoring直接決定，可精確控制。這種遊戲不需要`loot-and-rarity.md`的大部分內容，該把力氣放在`stat-and-level-curves.md`與`quest-and-progression.md`

### 1.4 隊伍制還是單角色

| 模型 | 主要數值後果 |
|------|-------------|
| 單一角色 | 所有屬性預算集中；build多樣性全靠技能樹 |
| 玩家控制的固定隊伍 | 角色間分工可強制，不會有配對問題；但要防「一隻角色打全場」 |
| 多人組隊（真人） | 角色需求比與人口比不匹配會造成閒置（`class-and-party.md` §2）；且難度隨N縮放（§4） |
| 單角色＋寵物／召喚 | 寵物輸出計入時，屬性預算實際上被放大；容易成為隱形的最優解 |

---

## 2. 應問前提（不影響能不能回答，但會大幅改變建議品質）

5. **等級上限**——曲線的定義域。上限50與上限999的曲線形狀選擇完全不同
6. **respec政策**（能不能重置技能點）——**直接改變trap option的判定門檻**：可自由重置時錯選的代價是時間，門檻可放寬；永久不可重置時門檻要提高（`skill-trees.md` §3.3）
7. **有沒有PvP**——PvE可容忍職業間相當程度的輸出落差，PvP不行（`class-and-party.md` §3）
8. **有沒有F2P經濟／付費成長**——若付費可買戰力，數值設計會被變現壓力扭曲，需與`kiro-economy-balancing-expert`一起看
9. **目標平台與數值型別**——決定int32／float32上界是否會被碰到（`stat-and-level-curves.md` §5）
10. **是否有賽季／輪替**——決定power creep能不能靠輪替解決，或必須永久共存
11. **開發階段**——概念階段可改公式；已上線只能調參數。**這會改變建議的可行性**：對已上線專案建議「換傷害公式」通常是不可行的建議

## 3. Intake常見陷阱

- **使用者說「就一般RPG那樣」** → 不存在。請要求至少回答§1的四項。可以說明：光是「有沒有裝備掉落」這一項，就決定了整套數值是不是一個會自我放大的回饋環
- **使用者要求「給我一份數值表」但沒給目標時長** → 表可以給，但每個數字都是某個假設的函數。先給假設清單，讓他確認或改，再給表。不要給一份看起來確定但假設隱藏的表
- **使用者已經寫好公式，只問「幫我調數字」** → 先檢查公式本身有沒有§0.3的紅旗。若公式結構有問題，調參數只能延後崩壞（例如減法公式的槓桿失衡無法靠調係數解決，只能靠讓curves等比或換公式）
- **使用者問「這樣平衡嗎」** → 平衡不是二分。先確認「平衡」指的是哪個可量測的量（同等級TTK？職業輸出差？通關率？掉落等待時間？），再給對應的驗證方法（`verification-policy.md` §1）
- **使用者把「好玩」當成數值問題** → 數值能保證不崩壞、不無聊到明顯（例如避免stat gain完全無感的breakpoint問題），但不能保證好玩。明說這條界線並指向`kiro-usability-expert`

---

## 4. 四階段參與流程

### 階段一：Intake（釐清）
取得§1四項＋盡量取得§2。輸出：**前提清單**（含「未確認，暫用假設X」的項目）。

### 階段二：建模（Model）
按閉環順序決定結構，不是按「使用者先問哪個」的順序。建議順序見`rpg-general.md` §3：
1. 先定`HP/atk`比（它設下擊殺次數的下限）
2. 再選傷害公式與其尺度不變性條件
3. 再定屬性與等級曲線（讓curves滿足上一步的條件）
4. 再定掉落與裝備階（閉環的增益在這裡決定）
5. 最後才是技能樹與狀態效果（它們是在既有基礎上的乘數）

輸出：**結構決策＋每個決策的尺度不變性條件**。

### 階段三：反推參數（Derive）
從目標反推，不從慣例正推：

| 目標 | 反推式 | 詳見 |
|------|--------|------|
| 同等級N下擊殺 | 減法：`atk = HP/N + def`；ratio：`N ≥ HP/atk`且`def = k(N·atk/HP - 1)` | `damage-formulas.md` §4 |
| 目標遊玩時長T到滿級 | `t·(a/c)·N(N+1)/2 = T` | `stat-and-level-curves.md` §3.3 |
| 目標掉落等待時間 | `p = t/E`，並檢查`P90 = 2.303·E` | `loot-and-rarity.md` §2 |

輸出：**參數表＋每個參數的來源（推導／慣例／待校準）**。

### 階段四：交付驗證（Hand off）
產出`balance-tester`可直接照做的模擬規格。**這一步不可省略**——閉環系統的參數不可能靠手算全部驗完，交叉項太多。規格格式與七項模擬情境見`verification-policy.md` §1–§2。

輸出：**模擬規格＋通過標準＋哪些結論模擬不出來（需真人）**。

---

## 5. 責任邊界：什麼該轉給誰

| 問題 | 交給 | 界線在哪 |
|------|------|---------|
| 好不好玩、會不會挫折、新手看不看得懂 | `kiro-usability-expert` | 本Power算得出等待時間，算不出忍受度 |
| 引擎端怎麼實作、ScriptableObject還是DataTable、執行期效能 | 對應引擎團隊 | 本Power只在數值精度會改變設計結論時介入 |
| 軟硬貨幣、IAP、抽卡期望成本、留存漏斗 | `kiro-economy-balancing-expert` | 掉落作為戰力來源在本Power；作為付費繞道在economy |
| 狀態同步、延遲補償、命中回溯、防作弊 | `kiro-mmo-netcode-expert` | 本Power只提「傷害必須伺服器決定」這個前提 |
| 劇情、角色、對話、分支敘事工具 | `kiro-narrative-adventure-expert` | 任務的DAG結構在本Power，內容不在 |
| 存檔格式、版本遷移、資源管理 | `kiro-game-systems-expert` | 數值改版後舊存檔怎麼遷移是那邊的問題 |
| 分級、隱私、機率公示的法規義務 | `kiro-game-compliance-expert` | 本Power算機率，不判斷公示義務 |
| 實際跑模擬腳本、通用模擬方法論 | `balance-tester`＋`kiro-economy-balancing-expert`的`simulation-methodology.md` | 本Power出規格，不出腳本；樣本量與收斂判斷不在本Power重複 |

**跨界時的正確作法**：先回答屬於本Power的那一半，明確標出另一半屬於誰，不要含糊帶過也不要硬答。

## 6. 這份指引做不到什麼

- 無法替使用者決定遊戲類型與目標受眾。前提是使用者的決策，本Power只說明每個選擇的數值後果
- 無法在前提不足時給出「確定」的答案。可以給附帶假設的答案，但假設要顯性
- 無法判斷使用者的既有數值「是不是業界水準」。本Power沒有可靠的業界基準資料，任何這類比較都是`UNVERIFIED`
