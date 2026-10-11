[Українська](CSharp-Runtime) · [Русский](RU-CSharp-Runtime) · [English](EN-CSharp-Runtime) · [Deutsch](DE-CSharp-Runtime) · [Français](FR-CSharp-Runtime) · [Italiano](IT-CSharp-Runtime) · [Español](ES-CSharp-Runtime) · [繁體中文](ZH-TW-CSharp-Runtime) · [日本語](JA-CSharp-Runtime) · [한국어](KO-CSharp-Runtime)

# C#-腳本引擎

原始碼編譯Roslyn。編譯後的腳本執行通常的.NET10/CoreCLR。


準備好的程式碼可以在多個會話中使用，但遊戲物件和參數在每次運行時單獨傳遞。編譯快取不合併字元。

撤銷點被加入到受控語句和循環中。 `finally`節省資源釋放。不支援取消的阻塞第三方呼叫不會自動變成可取消。對於長時間等待，請使用`WaitAsync`，對於本機非同步操作，請傳遞`Cancellation`。

動態編譯的腳本具有常規 .NET 程式碼的功能。檔案和遊戲API權限由本地進程和所選會話決定。

取消請求是合作的。 `Task.Delay`無`Cancellation`傳輸，等待第三方任務及函式庫呼叫無取消支援可按`Stop`後繼續。一旦提出取消請求，該執行的進一步遊戲活動將被禁止；這不會強制任何 .NET 代碼立即終止。
