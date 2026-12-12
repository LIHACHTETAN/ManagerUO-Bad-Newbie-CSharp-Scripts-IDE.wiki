[Українська](CSharp-Runtime) · [Русский](RU-CSharp-Runtime) · [English](EN-CSharp-Runtime) · [Deutsch](DE-CSharp-Runtime) · [Français](FR-CSharp-Runtime) · [Italiano](IT-CSharp-Runtime) · [Español](ES-CSharp-Runtime) · [繁體中文](ZH-TW-CSharp-Runtime) · [日本語](JA-CSharp-Runtime) · [한국어](KO-CSharp-Runtime)

# C#-腳本引擎

原始碼編譯Roslyn。編譯後的腳本執行通常的.NET10/CoreCLR。

<!-- CSharp-CACHE-START -->
靜態欄位屬於型別，在一次執行中由該型別的執行個體共用。每次執行 `.csx`、`.cs` 或 `.csproj` 都會隔離使用者型別及其靜態欄位；快取編譯結果不會讓這些欄位跨次保留。共用 .NET 與主程式程式庫的靜態資料仍為共用，請勿在其中儲存特定角色的資料。
<!-- CSharp-CACHE-END -->

撤銷點被加入到受控語句和循環中。 `finally`節省資源釋放。不支援取消的阻塞第三方呼叫不會自動變成可取消。對於長時間等待，請使用`WaitAsync`，對於本機非同步操作，請傳遞`Cancellation`。

動態編譯的腳本具有常規 .NET 程式碼的功能。檔案和遊戲API權限由本地進程和所選會話決定。

取消請求是合作的。 `Task.Delay`無`Cancellation`傳輸，等待第三方任務及函式庫呼叫無取消支援可按`Stop`後繼續。一旦提出取消請求，該執行的進一步遊戲活動將被禁止；這不會強制任何 .NET 代碼立即終止。
<!-- EXECUTION-OWNERSHIP -->

## 執行狀態與遊戲設定

此設定屬於目前這次指令碼執行。新執行只複製一次獨立的引擎／聊天預設值，不會讀取圖形介面的 Profile。指令碼的設定方法不會修改 GUI 或其他已在執行的指令碼。具名物件、型別、裝備組、Ignore 清單及全域值刻意保留各自已記載的共用範圍。

單獨的聊天指令會修改持續存在的引擎環境。後續指令可讀取此值，新執行也會複製；已執行的指令碼維持原值。聊天自動化有自己的控制器，在指令返回後繼續運作；GUI 自動化使用另一份設定。

GUI 的 C# IDE 核取方塊只控制編輯器，不控制引擎執行。Manager 中明確的工作階段模組權限為另一項控制。

[執行狀態與遊戲設定](ZH-TW-Script-Gameplay-Settings)

<!-- MANAGER-WORKFLOW-REV10 -->

## 自動擴充執行緒堆疊

Windows x64 上的專用腳本執行緒起初會保留 32 MiB 的堆疊空間，記憶體頁面會按需配置。檢查點發現堆疊空間不足時，引擎可以用 64 MiB、再用 128 MiB 重新啟動仍然有效的執行。腳本從頭開始，可能會重複已執行的外部動作。

按下 `Stop`、連線中斷或切換工作階段都會取消等待中的重新啟動。到達 128 MiB 時，請檢查遞迴深度和堆疊上的大型配置。此機制會在專用執行緒的檢查點偵測堆疊空間，避免越過堆疊上限。
