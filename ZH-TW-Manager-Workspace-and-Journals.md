[Українська](Manager-Workspace-and-Journals) · [Русский](RU-Manager-Workspace-and-Journals) · [English](EN-Manager-Workspace-and-Journals) · [Deutsch](DE-Manager-Workspace-and-Journals) · [Français](FR-Manager-Workspace-and-Journals) · [Italiano](IT-Manager-Workspace-and-Journals) · [Español](ES-Manager-Workspace-and-Journals) · [繁體中文](ZH-TW-Manager-Workspace-and-Journals) · [日本語](JA-Manager-Workspace-and-Journals) · [한국어](KO-Manager-Workspace-and-Journals)

# Manager：視窗、日誌與地圖

Manager 與 Full_Client 共用遊戲工作階段。關閉遊戲視窗不會結束工作階段。視窗、選取的面板、篩選條件與草稿儲存在 Game Manager。還原草稿不會自動傳送。

遊戲聊天顯示伺服器訊息、一般發言、大喊、隊伍、公會、聯盟、低語、表情、法術、GM 聊天與全域聊天。可用核取方塊選擇要顯示的分類。全域聊天會顯示頻道和發送者。

指令碼日誌整合輸出、偵錯與執行錯誤，包括 `UO.Print`、`UO.AddToSystemJournal` 和 `UO.AddToSystemJournalEx`。即使角色離線，仍可查看執行中的指令碼工作階段輸出。未完成程式碼的診斷會顯示在 IDE Problems。

在 Manager 訊息欄輸入 `/`、`\` 或 `|`，可分別將文字傳送到隊伍、公會或聯盟。例如，`/2 你好` 會私訊第二位隊伍成員。所選角色在遊戲中時才能傳送訊息。

可分別設定各日誌保留的最新行數，例如 50 或 100。新行會取代最舊的行。0 停用額外裁切；保護性上限為每個角色 2000 行。所有角色檢視也只顯示最新 N 行，但各角色歷史分開保存。設定在重新啟動後仍有效，不會傳送清除遊戲日誌的命令。

Manager 地圖只顯示各角色最新的死亡位置。下一次死亡會取代前一個位置。切換設定檔、圖層或重新啟動不會還原舊標記。

```csharp
UO.Print("Script started");
UO.AddToSystemJournal("Script journal message");
```

[Home](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [UO API](ZH-TW-UO-API-by-Topic)

<a name="manager-bad-newbie-defaults"></a>
## BadNewbie 面板：獨立設定

BadNewbie 面板可從 Manager 側邊欄與工作區開啟，也可移至獨立視窗。所選設定檔有 22 項獨立設定，包括 ViewRange、AutoCloseDoors 和 IgnoreStaminaCheck。離線或模組停用時仍可編輯與儲存。

這些是後續執行使用的引擎預設值，與客戶端圖形 Profile 分開。已執行中的腳本保留自己的值。狀態會顯示可立即套用或留待下次啟動。版本修訂與跨視窗更新可避免舊視窗覆寫新資料或其他設定檔的資料。

可攜式檔案：`Game Manager/BadNewbie/<profileGuidN>.json`。啟動時只有現存的儲存檔會覆寫預設值；沒有檔案時保留引擎本身的預設值。參閱[執行設定](ZH-TW-Script-Gameplay-Settings)。
