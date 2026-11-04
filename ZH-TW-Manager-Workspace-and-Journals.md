[Українська](Manager-Workspace-and-Journals) · [Русский](RU-Manager-Workspace-and-Journals) · [English](EN-Manager-Workspace-and-Journals) · [Deutsch](DE-Manager-Workspace-and-Journals) · [Français](FR-Manager-Workspace-and-Journals) · [Italiano](IT-Manager-Workspace-and-Journals) · [Español](ES-Manager-Workspace-and-Journals) · [繁體中文](ZH-TW-Manager-Workspace-and-Journals) · [日本語](JA-Manager-Workspace-and-Journals) · [한국어](KO-Manager-Workspace-and-Journals)

# Manager：視窗、日誌與地圖

Manager、Full_Client 與 Client 共用遊戲工作階段。關閉遊戲視窗不會結束工作階段。視窗、選取的面板、篩選條件與草稿儲存在 Game Manager。還原草稿不會自動傳送。

遊戲聊天包含伺服器訊息、一般發言、大喊、隊伍、公會與聯盟，並提供分類勾選方塊。指令碼日誌整合輸出、偵錯與執行錯誤，包括 UO.Print、UO.AddToSystemJournal 及 UO.AddToSystemJournalEx。編輯中未完成程式碼的診斷仍保留於 IDE Problems。

可分別設定各日誌保留的最新行數，例如 50 或 100。新行會取代最舊的行。0 停用額外裁切；保護性上限為每個角色 2000 行。所有角色檢視也只顯示最新 N 行，但各角色歷史分開保存。設定在重新啟動後仍有效，不會傳送清除遊戲日誌的命令。

Manager 地圖只顯示各角色最新的死亡位置。下一次死亡會取代前一個位置。切換設定檔、圖層或重新啟動不會還原舊標記。

```csharp
UO.Print("Script started");
UO.AddToSystemJournal("Script journal message");
```

[Home](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [UO API](ZH-TW-UO-API-by-Topic)
