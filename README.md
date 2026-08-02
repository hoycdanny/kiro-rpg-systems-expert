# RPG 系統設計專家

`kiro-rpg-systems-expert` · Kiro Power · **Knowledge Base** 型態 · 優先度 **P2**

> ⚠️ **這個 repo 目前只有骨架，內容尚未撰寫。** 這份 README 就是它的建置規格——照著填就對了。

服務於 [kiro-multi-agent-game-studio](https://github.com/hoycdanny/kiro-multi-agent-game-studio) 的 `rpg-systems-expert`。

---

## 這個 Power 要解決什麼

純數學、可驗證，而且 `balance-tester` 能直接接手模擬。RPG 的系統之間高度相依（屬性→傷害→掉落→進度是一個閉環），一處數值錯會沿著閉環放大。

## 為什麼知識要放在 Power 而不是 agent prompt

上游專案採兩層架構：**agent 是組織層**（誰做、何時做、用什麼 Contract 交付給誰），**Power 是領域知識層**（這個領域實際上要怎麼正確做）。

原因是實證的：該專案的 `unity-team` 曾在 prompt 裡累積 **7 處實際不存在的 API**（`manage_asset(list)`、`manage_editor(action:"build")`、`manage_graphics(get_rendering_stats)` 等），其中「連線自檢先讀 `project_info`」還是基於一個不該假設存在的 resource。手抄在 prompt 裡的工具與領域知識會過時；放在 Power 裡才能獨立於專案持續更新。

所以這個 repo 的內容**不要複製回 agent prompt**，agent 需要時會來讀。

## 規格

| 項目 | 內容 |
|------|------|
| Power 名稱 | `kiro-rpg-systems-expert` |
| 型態 | **Knowledge Base Power**（純知識，無 MCP） |
| MCP server | 無（`mcpServers` 留空或不放 `mcp.json`） |
| 受益 agent | `rpg-systems-expert` |
| 參考範本 | [`kiro-slot-game-expert`](https://github.com/hoycdanny/kiro-slot-game-expert) — 結構直接照抄，維護才不會分裂 |
| 建議 keywords | `rpg, arpg, stats, damage formula, skill tree, loot, rarity, progression` |

## 要寫的 steering 檔案（11 份）

Kiro 只會在需要時載入對應的 steering，所以**檔案要切得夠細、職責單一**，不要寫成一份大檔。

| 檔名 | 該寫什麼 | 完成 |
|------|---------|------|
| `advisory-engagement.md` | 該問：單機還是連線、目標遊玩時長、是否有裝備掉落、隊伍制還是單角色 | ☐ |
| `rpg-general.md` | 基準原則、系統之間的相依（屬性→傷害→掉落→進度是一個閉環） | ☐ |
| `stat-and-level-curves.md` | 屬性設計、等級曲線公式、經驗需求曲線與目標時長的換算 | ☐ |
| `damage-formulas.md` | 傷害公式類型（減法/除法/乘算）與各自的數值行為、極端值問題 | ☐ |
| `skill-trees.md` | 技能樹結構、解鎖節奏、避免必選節點 | ☐ |
| `loot-and-rarity.md` | 掉落表機率、稀有度階梯、期望掉落時間計算 | ☐ |
| `status-effects.md` | 狀態效果疊加規則、持續時間、免疫與抗性 | ☐ |
| `class-and-party.md` | 職業/隊伍角色分工、避免單一最優解 | ☐ |
| `quest-and-progression.md` | 任務結構、主線支線比重、進度 gating | ☐ |
| `verification-policy.md` | 怎麼把系統交給 balance-tester 模擬、什麼數據算平衡 | ☐ |
| `language-zh-tw.md` | 語言慣例 | ☐ |

### 三份必備

1. **入口檔**（`advisory-engagement.md`）——`POWER.md` 要明確指示「任何任務先讀這份」
2. **`verification-policy.md`**——來源層級（官方文件 > 產業指引 > 社群）與「會過期的斷言清單」
3. **`language-zh-tw.md`**——語言慣例，沿用既有 Power

## 驗證來源

公開的 RPG 數值設計文獻；各引擎的數值型別精度限制（整數溢位、浮點誤差在長期累積的影響）。

> **每條可能過期的斷言都要標查核日期。** 這是既有 Power（`kiro-slot-game-expert`、`kiro-comfyui-accelerator`）最有價值的設計之一。

## `POWER.md` 該有什麼

```markdown
---
name: kiro-rpg-systems-expert
displayName: RPG 系統設計專家
description: RPG/ARPG 系統數值的 Kiro Power，涵蓋屬性與等級曲線、傷害公式、技能樹、掉落稀有度與狀態效果
keywords: [rpg, arpg, stats, damage formula, skill tree, loot, rarity, progression]
---

# RPG 系統設計專家

## Overview
（這個 Power 提供什麼、AI 層與知識層怎麼分工）

## 能力邊界（Knowledge Base 型態必須有）
（這個 Power 做不到什麼——上游 agent 會照實轉述給使用者）

## Core Behaviors
- 語言：回應使用者使用的語言
- **Steering-First：動手前先讀對應的 steering**


## Steering 索引
（任務領域 → steering 檔名的對照表）

## Error Handling
（常見失敗情境與處理方式）
```



## 完成後怎麼接進 multi-agent studio

1. **安裝** Power：Kiro → Powers 面板 → 來源 `https://github.com/hoycdanny/kiro-rpg-systems-expert`
2. **`.kiro/steering/global/powers-registry.md`**：在「Agent ↔ Power 對照表」加一列
3. **`rpg-systems-expert` 的 `.md`**：加「領域知識來源」章節 + 「任務領域 → steering 檔案」對照表（照 `unity-team.md` 的格式抄），並寫明規範衝突優先順序：**實際錯誤訊息 > Power > 本專案規範**
4. **刪掉 agent prompt 裡被本 Power 取代的手抄知識** — 這步最容易被跳過，但不刪就等於留了第二份會過時的副本，整個整合的意義就沒了


**驗證方式**：用 subagent 委派該 agent 做一次診斷任務，要它回報「讀了哪些 steering、引用其中一句具體內容」。**答不出具體內容就是沒真的讀到。**

## 完成度檢查清單

- [ ] `POWER.md` 有 frontmatter（`name` / `displayName` / `description` / `keywords`）
- [ ] 有入口 steering，且 `POWER.md` 明確指示先讀它
- [ ] 有 `verification-policy.md`
- [ ] 每條可能過期的斷言都標了查核日期
- [ ] 明確寫出**能力邊界**（這個 Power 做不到什麼）

- [ ] 安裝後 `~/.kiro/powers/installed/kiro-rpg-systems-expert/` 有 `POWER.md` + `steering/`
- [ ] `powers-registry.md` 已加列
- [ ] 對應 agent 已加「領域知識來源」+ 對照表
- [ ] **agent prompt 裡被取代的手抄知識已刪除**
- [ ] subagent 診斷測試能引用 steering 裡的具體內容

## 相關

- 上游專案：[kiro-multi-agent-game-studio](https://github.com/hoycdanny/kiro-multi-agent-game-studio)
- 完整建置規格（含全部 18 個尚缺 Power）：[`docs/missing-powers.md`](https://github.com/hoycdanny/kiro-multi-agent-game-studio/blob/main/docs/missing-powers.md)
- 參考範本：[`kiro-slot-game-expert`](https://github.com/hoycdanny/kiro-slot-game-expert)

## License

MIT
