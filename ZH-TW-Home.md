[Українська](Home) · [English](EN-Home) · [Русский](RU-Home) · [Deutsch](DE-Home) · [Français](FR-Home) · [Italiano](IT-Home) · [Español](ES-Home) · [繁體中文](ZH-TW-Home) · [日本語](JA-Home) · [한국어](KO-Home)

# ClassicUO — BadNewbie & C# Scripts IDE

[V65.0.3 Rev9](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/releases/tag/v65.0.3-rev9) · 完整 API 參考資料位於 Manager 與 Full Client 壓縮檔中的 API Manual 資料夾。

[遊戲工作階段與重新連線](ZH-TW-Sessions-and-Reconnect) · [錯誤編號與解決方式](ZH-TW-Errors)

## Manager UO

Manager UO 管理遊戲設定檔與工作階段。設定檔可指定伺服器、角色及 Full Client 執行檔。Manager 可連線至設定檔、查看地圖與日誌、啟動或停止指令碼，並開啟所選設定檔的遊戲視窗。

[設定檔與設定](ZH-TW-Settings-and-Profiles) · [工作區、地圖與日誌](ZH-TW-Manager-Workspace-and-Journals) · [AutoLoad 與巨集](ZH-TW-AutoLoad-and-Macros)

## Full Client

Full Client 是以 ClassicUO 為基礎、內建 BadNewbie 的圖形版 Ultima Online 客戶端，提供遊戲視窗、地圖、選項、快速鍵及自動化。由 Manager 開啟時，關閉圖形視窗仍會保留遊戲工作階段和執行中的指令碼。Full Client 也可單獨執行。

[BadNewbie 與遊戲介面](ZH-TW-Bad-Newbie-Features) · [安裝與啟動](ZH-TW-Installation)

## C# Scripts IDE

C# Scripts IDE 可建立、編輯、檢查及執行 C# 指令碼，並可從 Manager 或 Full Client 開啟。AutoLoad 依所選設定檔設定。

[使用 C# Scripts IDE](ZH-TW-CSharp-IDE)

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

## Age of Power

- [遊戲伺服器指南](ZH-TW-Age-of-Power)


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
使用 Manager 工作階段
