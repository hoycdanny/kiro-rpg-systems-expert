---
inclusion: auto
---

# 任務與進度

<!-- File Purpose / 本檔案用途: Quest structure and progression gating / 任務與進度指引，涵蓋 rusher 與 completionist 的等級落差推導、四類 gating 的失效模式、進度 DAG 的三項可達性檢查、夾制手段與 XP 獎勵率一致性。 -->

## English Summary

**Scope**: The **numeric side** of quest structure and progression control — the rusher/completionist level gap (§1, the most important derivation here), gating failure modes (§2), clamping (§3), and reward-rate consistency (§4).

**Division of labour**: quest **structure** (DAG, gating, reachability) is here; plot, characters, dialogue and branching-narrative tooling belong to `kiro-narrative-adventure-expert`.

**Key results** (all `HIGH`, hand-verifiable):
- **The rusher/completionist gap is computable, and the conversion rate is entirely determined by the curve shape** (§1). With a 20 h main path and 30 h of side content at similar XP efficiency, the XP ratio is 2.5.
  - **Polynomial curves convert it into a proportional gap** (§1.2): `level_ratio = 2.5^{1/(p+1)}`. At `p=1` that is +17.4 levels; `p=2` gives **+10.7 levels**; `p=3` gives +7.7. The gap *grows* with level.
  - **Geometric curves convert it into a fixed absolute gap** (§1.3): `N_c − N_r = ln(2.5)/ln(r)`, **independent of the level you are at**. `r=1.05` gives +18.8, `r=1.12` gives **+8.1**, `r=1.20` gives +5.0. This is an easily overlooked advantage of geometric curves.
- **What a level gap means in combat** (§1.4): falling 5 levels behind costs only 14% attack, but under a subtractive formula TTK lengthens **27%** (the 1.48 attack elasticity), and 17% under ratio — while incoming damage also rises. A 10-level gap has usually crossed the "cannot damage it" threshold. **So the gap is not a statistical curiosity; it makes the same content a different game for the two player types.**
- **Three design decisions follow** (§1.5): choose explicitly whether difficulty is authored for the rusher (completionist steamrolls, wasting their 30 h investment) or the completionist (the rusher hits a wall having done nothing wrong); factor the gap in when choosing the curve; and if the gap is unacceptable, **clamp it — do not rely on "players will probably do an average amount of side content"**.
- **Five gating types with distinct failure modes** (§2): level gates decay in effectiveness and can be ground around; item gates soft-lock; flag gates dead-end; ability gates trap players in areas; resource gates soft-lock when the resource is spent elsewhere. **Do not rely on level gates late-game** (§2.1) — `+10 levels` is +100% attack at L10 but only +20% at L50.
- **Three reachability checks on the progress DAG** (§2.2): all required nodes reachable; no dead ends; and **every gate's key has at least one permanently available source, or is non-consumable**. The third is the main source of soft-locks and the most commonly missed.
- **Gates must be legible** (§2.3). When the condition is invisible, players cannot tell "not yet" from "bug", so they invest time in the wrong place — and misspent time feeds back into widening the §1 gap.
- **Only chapter level caps provide a guaranteed upper bound** (§3.1). Over-level XP decay and difficulty options do not; enemy level scaling does but **conflicts with the closed loop** (§3.2) — if enemies fully track the player, the only reward for getting stronger disappears, and the result is not "balance" but "no sense of growth". Recommended combination (`MEDIUM`, §3.3): pick a steeper curve to compress the gap to ~8 levels, add chapter caps to clamp the remainder, and switch optional content to non-XP rewards once capped.
- **Reward rates must be consistent or content gets skipped** (§4.1): 100 XP/5 min (20/min) versus 300 XP/20 min (15/min) means optimising players only ever do the first. The same applies to every reward axis — drops, currency, materials. **Repeatable content's reward rate must not exceed authored content's** (§4.2), or the game degenerates into farming one thing while all one-off content is skipped.
- **Side-content volume directly determines authoring difficulty** (§4.3): main:side of 20:10 gives +4.4 levels, 20:30 gives +10.7, 20:60 gives +17.6. So "how much side content" is not only a scope decision.

**Measurable pacing metrics** (§5): unlock rate, level rate, effective choice count, gate wait time. These detect *structural* voids (a stretch with zero unlocks) but **cannot judge whether content is fun** — that needs playtesting.

**Honest limits**: §1 assumes main and side content have similar XP efficiency; if not, measure actual efficiency first via §4.1. How much side content players actually do is `UNVERIFIED` — §1 uses the extremes (0% and 100%) deliberately, and design should treat them as bounds rather than targeting the average.

---

本指引處理任務結構與進度控制的**數值面**：rusher與completionist的等級落差（§1，本指引最重要的推導）、四類gating的失效模式（§2）、夾制手段（§3）、任務獎勵率的一致性（§4）。

**分工聲明**：任務的**結構**（DAG、gating、可達性）在本指引；劇情、角色、對話內容與分支敘事工具屬`kiro-narrative-adventure-expert`，本指引不涉入。

---

## 1. Rusher與completionist的等級落差是可算的

### 1.1 問題陳述

主線20小時、支線30小時，兩者XP效率相近時：

```
completionist的累積XP / rusher的累積XP = 50/20 = 2.5
```

這個XP比會被等級曲線轉換成等級差，而**轉換率完全由曲線形狀決定**。

### 1.2 冪次曲線把XP比轉成「比例落差」

`xp(n) = a·n^p`時累積`≈ a·n^{p+1}/(p+1)`，所以`n ∝ X^{1/(p+1)}`：

```
等級比 = 2.5^{1/(p+1)}
```

| 曲線 | 等級比 | rusher在L30時，completionist在 | 落差 |
|------|--------|------------------------------|------|
| `p=1` | `2.5^{1/2} = 1.581` | L47.4 | **+17.4級** |
| `p=2` | `2.5^{1/3} = 1.357` | L40.7 | **+10.7級** |
| `p=3` | `2.5^{1/4} = 1.257` | L37.7 | **+7.7級** |

### 1.3 等比曲線把XP比轉成「固定的絕對落差」

`xp(n) = a·r^{n−1}`時累積`≈ a·r^N/(r−1)`，所以`X_c/X_r = r^{N_c − N_r}`：

```
N_c − N_r = ln(2.5) / ln(r)        ← 與所在等級無關！
```

| `r` | 落差 |
|-----|------|
| 1.05 | +18.8級 |
| 1.12 | **+8.1級** |
| 1.20 | +5.0級 |

**這是等比曲線一個容易被忽略的優點：它把XP比壓成固定的絕對級數落差，不隨等級放大。** 冪次曲線在L60時的落差比在L30時更大（比例式），等比曲線在任何等級都是同樣的+8級。

信心等級：`HIGH`（兩個累積式的漸近解，可自行驗算）。

### 1.4 落差10級在戰鬥上意味著什麼

用`damage-formulas.md`的校準範例（敵人`HP = 100L`、`def = 6L`），玩家落後5級：

| 傷害公式 | 玩家L30 vs 敵人L35 | 同級L35 | TTK變化 |
|---------|------------------|---------|---------|
| 減法（`atk = 18.5L`） | `555 − 210 = 345` → N = 10.1 | `647.5 − 210 = 437.5` → N = 8.0 | **+27%** |
| ratio（`atk = 25L, k = 210`） | `750 × 0.5 = 375` → N = 9.3 | `875 × 0.5 = 437.5` → N = 8.0 | **+17%** |

**落後5級只讓攻擊力少14%，但減法公式下TTK長27%**（`damage-formulas.md` §1.5的1.48倍攻擊彈性），同時玩家承受的傷害也更高。落後10級的複合效果通常已跨過「打不動」的門檻。

**所以§1.1的落差不是統計花絮，它決定了同一段內容對兩種玩家是不同的遊戲。**

### 1.5 三個直接的設計決定

1. **內容難度要對著哪一種玩家authoring？** 對著rusher → completionist碾壓（浪費了他投入的30小時感受）；對著completionist → rusher撞牆（而他沒做錯任何事，只是沒做選配內容）。**這是必須明確選擇並寫進規格的決定**，不能兩者都不選
2. **選曲線時把§1.2/§1.3的落差算進去。** 想壓縮落差就選較陡的冪次或等比曲線
3. **若落差無法接受，用§3的夾制手段**，不要靠「玩家應該會平均地做支線」這個假設

---

## 2. 四類gating與各自的失效模式

| 類型 | 機制 | 主要失效模式 |
|------|------|-------------|
| **等級gate** | 需達等級L | 效力隨等級衰減（見§2.1）；且可用grind繞過 |
| **物品gate** | 需持有鑰匙／裝備 | 物品變成不可取得 → **soft-lock** |
| **旗標gate** | 需完成某任務 | 旗標順序錯亂 → **死路** |
| **能力gate**（metroidvania） | 需習得某能力 | 玩家能進入但無法離開的區域 → **卡死** |
| **資源gate** | 需消耗N個材料 | 材料被花在別處且不可再取得 → **soft-lock** |

### 2.1 等級gate的效力會衰減

由`stat-and-level-curves.md` §3.4：線性成長下`+10級`在L10是`+100%`攻擊、在L50只有`+20%`。所以「等級≥X」在前期是強力的門檻，在後期幾乎不構成阻礙。

推論：**不要在後期依賴等級gate控制進度**，改用物品／旗標／能力gate。或者在等級gate之外附加「內容階gate」（必須通關前一階，見`rpg-general.md` §3.2）。

### 2.2 進度圖的三項可達性檢查

把任務與gate表示為有向圖（節點＝任務／區域，邊＝gate條件），必須檢查：

1. **可達性**：從起點出發，所有必要節點都可達
2. **無死路**：從任何可達節點出發，至少存在一條通往進度的路徑
3. **鑰匙可得性**：每個gate的鑰匙至少有一個**永久可用**的來源，或鑰匙不可消耗

第3項是soft-lock的主要來源，也最容易漏。**若鑰匙是可消耗資源，必須有補充來源；若鑰匙來自一次性任務，該任務不能被其他選擇排除。**

分支結構的驗證工具與方法屬`kiro-narrative-adventure-expert`（它處理分支敘事的可達性與旗標一致性檢查）；本指引只指出RPG進度圖必須做這三項檢查。

### 2.3 玩家必須知道自己為什麼被擋住

gate的條件不可見時，玩家無法區分「我還不能進」與「這裡是bug」。這不只是UI問題——**它會讓玩家在錯誤的地方投入時間**，而錯誤投入的時間會回頭放大§1的落差（玩家為了「試試看能不能過」而反覆grind）。

---

## 3. 夾制（clamp）而不是假設

### 3.1 四種手段的比較

| 手段 | 做法 | 是否有保證上界 | 代價 |
|------|------|--------------|------|
| **章節等級上限** | 第k章的等級上限為`L_k` | **有**（硬保證） | 觸頂後選配內容的XP獎勵歸零 → 需改給非等級獎勵 |
| **超帶XP遞減** | `xp_gain × g(L − L_intended)`，`g`遞減 | 無（取決於`g`的形狀） | 需調校與驗證；玩家會感覺被懲罰 |
| **敵人隨玩家等級縮放** | 敵人等級跟隨玩家 | 有（落差恆為0） | **削弱成長感**，且與閉環衝突（見§3.2） |
| **難度選項** | 讓玩家自選 | 無 | 把決定推給玩家，但玩家常選錯（無資訊） |

### 3.2 敵人隨等級縮放與閉環衝突

若敵人完全跟隨玩家等級，玩家變強的唯一回報消失——`rpg-general.md` §1的閉環被切斷。後果不是「平衡」而是「沒有成長感」：玩家花30小時取得的裝備讓他打同樣的怪花同樣的時間。

實務折衷：**部分縮放**（敵人等級在玩家等級的某個帶狀範圍內跟隨，但不完全跟上），或**只縮放HP不縮放輸出**（玩家仍會感受到自己更耐打）。任何縮放方案都必須明確算出「玩家的戰力成長還剩多少可感知的回報」。

### 3.3 建議組合

```
選較陡的曲線（§1.2/§1.3把落差壓到約 8 級）
  ＋ 章節等級上限（把剩餘落差夾到可接受範圍）
  ＋ 選配內容改給非等級獎勵（避免觸頂後失去意義）
```

理由：只有章節上限提供**保證的上界**，其他手段都需要調校與驗證。而曲線選擇是免費的（設計階段就決定），先用它把落差壓小，章節上限就不必訂得太緊。

信心等級：§1的落差計算`HIGH`；「這個組合最好」是設計判斷，`MEDIUM`。

---

## 4. 任務獎勵率必須一致，否則玩家只做最優的

### 4.1 XP效率不一致會讓內容被跳過

```
任務A：100 XP / 5 分鐘  = 20 XP/分
任務B：300 XP / 20 分鐘 = 15 XP/分

⟹ 最佳化的玩家只做A，B的內容等於沒做
```

**所以各類任務的XP／分鐘要大致一致**，除非差異是刻意的（例如刻意讓劇情任務效率較低但給獨特獎勵）——刻意的話要在規格寫明預期玩家行為。

同一條原則適用於掉落率、貨幣、材料等所有獎勵軸。任何一軸的效率不一致，玩家就會沿那一軸最佳化。

### 4.2 可重複內容的效率必須低於一次性內容

若可重複的刷取效率高於authored內容，遊戲會退化成「只刷那個」，而所有一次性內容被跳過。

```
規則：repeatable 的獎勵率 ≤ authored 內容的獎勵率
```

若可重複內容是刻意的主要成長來源（部分ARPG如此），那就要接受「玩家會跳過劇情」並據此設計（例如讓劇情很短、或把劇情獎勵改成不可刷取的獨特物品）。

### 4.3 主線與支線的比重要與§1一起決定

支線占比越高，§1的XP比越大，落差越大：

| 主線:支線 | XP比 | `p=2`曲線的落差（L30基準） |
|----------|------|--------------------------|
| 20h : 10h | 1.5 | ×1.145 → +4.4級 |
| 20h : 30h | 2.5 | ×1.357 → +10.7級 |
| 20h : 60h | 4.0 | ×1.587 → +17.6級 |

（`1.5^{1/3} = 1.1447`、`4^{1/3} = 1.5874`。）

**所以「要放多少支線」不只是內容量的決定，它直接決定了難度authoring的難度。** 大量選配內容必須配合§3的夾制手段。

信心等級：`HIGH`（同§1.2）。

---

## 5. 進度節奏的可量測指標

「中期空轉」這類問題可以量測而不必靠感覺：

| 指標 | 定義 | 健康訊號 |
|------|------|---------|
| 解鎖率 | 每小時取得的新能力／新區域／新機制數 | 不應出現長時間的低谷 |
| 等級率 | 每小時升級數 | 應平滑遞減，不應斷崖 |
| 有效選擇數 | 玩家當下可做的不同活動數 | 不應降到1（唯一路徑＝被迫grind） |
| gate等待 | 從「知道要什麼」到「取得」的時間 | 過長＝grind牆 |

這些是模擬與遙測都能產出的量，交`balance-tester`時一併列入（`verification-policy.md` §2.2）。

**但要誠實聲明**：這些指標能偵測「結構性的空洞」（解鎖率為零的時段），不能判斷「這段內容好不好玩」。後者要playtest（`kiro-usability-expert`）。

---

## 6. 這份指引做不到什麼

- **無法決定主線與支線的內容量。** 那是產品範圍決定。本指引提供的是「選了之後落差會是多少」的換算
- **無法決定該對著rusher還是completionist authoring。** §1.5是要使用者做的選擇，本指引只算出兩種選擇各自的後果
- **不涉及劇情與敘事內容。** 屬`kiro-narrative-adventure-expert`（分支結構）與該Power／`narrative-designer`（內容）
- **不涉及分支敘事的驗證工具實作。** §2.2列出必須做的三項檢查，工具與旗標一致性檢查方法屬`kiro-narrative-adventure-expert`
- **§1假設主線與支線的XP效率相近。** 若兩者效率差異大，要先用§4.1的方法量出實際效率再套§1的換算
- **「玩家實際會做多少支線」屬`UNVERIFIED`。** §1用的是極端值（0%與100%），實際分布要靠遙測。設計時建議以極端值為邊界而非以平均值為目標
