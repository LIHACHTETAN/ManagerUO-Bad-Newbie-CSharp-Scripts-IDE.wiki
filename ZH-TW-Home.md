[Українська](Home) · [Русский](RU-Home) · [English](EN-Home) · [Deutsch](DE-Home) · [Français](FR-Home) · [Italiano](IT-Home) · [Español](ES-Home) · [繁體中文](ZH-TW-Home) · [日本語](JA-Home) · [한국어](KO-Home)

# ManagerUO — Bad Newbie & C# Scripts IDE

[ManagerUO V70.0.2 Rev 14](ZH-TW-Rev14-Guide)


## 入門

- [安裝與組成](ZH-TW-Installation)
- [第一個C#-腳本](ZH-TW-CSharp-Quick-Start)
- [編輯及提示](ZH-TW-CSharp-IDE)
- [C#語言與標準函式庫](ZH-TW-CSharp-Language-Manual)
- [AutoLoad和經理](ZH-TW-AutoLoad-and-Macros)
<!-- UO-HOME-NAV -->
- [依任務查閱 UO 指令](ZH-TW-UO-API-by-Topic) — 移動、選取目標、遊戲紀錄及其他任務。
- [依字母順序查閱 UO 指令](ZH-TW-Runtime-API-Alphabetical-Index) — 依指令的確切名稱查找。
- [範例](ZH-TW-Examples-and-Recipes)

## 客戶端和遊戲世界

- [BadNewbie](ZH-TW-Bad-Newbie-Features)
- [個人資料與設定](ZH-TW-Settings-and-Profiles)
- [目錄與目錄](ZH-TW-Reference-Catalogs)
- [多國語言遊戲指南](ZH-TW-Languages)

## 完整的設計參考書

[C#](ZH-TW-CSharp-Complete-Reference) 建構的完整參考 - 關鍵字、運算子和指令以及單獨的完整範例。

- [EnhancedMap：伺服器、參與者與共用地圖](ZH-TW-Settings-Enhanced-Map)






[Info / Hide / Mount / Global](ZH-TW-Information-and-Shared-Globals)

[指令模式與離線 IDE](ZH-TW-Command-Modes-and-Offline-IDE)
<!-- EXECUTION-OWNERSHIP -->

## 執行狀態與遊戲設定

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

GUI 的 C# IDE 核取方塊只控制編輯器，不控制引擎執行。Manager 中明確的工作階段模組權限為另一項控制。

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)

[Manager：視窗、日誌與地圖](ZH-TW-Manager-Workspace-and-Journals)

[Manager、客戶端與指令碼錯誤](ZH-TW-Errors)
[使用 Manager 工作階段](ZH-TW-Session-Workflow)
