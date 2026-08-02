# Hooks

## `rpg-steering-first.json`

**做什麼**：每次送出訊息時，若內容涉及RPG系統數值，提醒agent必須先activate本Power、讀`advisory-engagement.md`、再讀對應領域的steering，然後才回答。同時把本Power的四項不可妥協原則（公式而非數字／分布而非期望值／信心等級／主動指出紅旗）注入context。

**為什麼需要**：本Power的正確性依賴「動手前先讀對應的steering」。Hook把這件事從自律變成強制。

**安裝**：

```bash
mkdir -p .kiro/hooks
cp hooks/rpg-steering-first.json .kiro/hooks/
```

安裝後自動生效，不需要其他設定。要停用就刪掉或改名`.kiro/hooks/rpg-steering-first.json`。

**格式**：Kiro IDE 1.0引入的**v1 JSON格式**（檔案內`"version": "v1"`），位置統一在`.kiro/hooks/`（工作區）或`~/.kiro/hooks/`（使用者層）。本hook用`trigger: "UserPromptSubmit"`、`action.type: "agent"`——agent action會把靜態prompt附加到model context，**不執行任何指令、不讀寫檔案、不發網路請求**。

> **注意：舊的`.kiro.hook`格式（`when`／`then`／`askAgent`）已棄用。** 0.x時代建立的hook在IDE 1.0不會被載入，必須在Agent Hooks面板點升級徽章轉換。若你參考其他Power的hook寫法，先確認它不是舊格式——**部分公開的Power仍在散佈`.kiro.hook`檔，那些在IDE 1.0是不會生效的**。
>
> 查核日期：2026-08-02。來源：Kiro官方文件「What's new in IDE 1.0」與Hooks章節。

---

## ⚠️ Hook在subagent不生效

呼叫端的多agent管線走subagent委派，而**subagent不觸發Hooks**。所以：

- 這個hook只在使用者直接對話時生效
- 透過`rpg-systems-expert` agent或其他subagent呼叫本Power時，Steering-First**只靠`POWER.md`的Core Behaviors自律**

因此`POWER.md`把Steering-First同時寫成行為規範。**不要因為裝了hook就把行為規範拿掉**——那會讓subagent路徑失去約束。

---

## 為什麼只有一個hook

本Power是Knowledge Base型態，沒有MCP server、沒有工具呼叫、沒有建置流程，所以沒有`PreToolUse`／`PostToolUse`／`PostFileSave`可以掛的東西。唯一有價值的介入點就是「回答前先讀對」。

如果你的專案要驗證自己客製的數值範本，可以自行加一個`PostFileSave`的command hook去跑JSON schema檢查，但那屬於專案端的規範，不是本Power的一部分。
