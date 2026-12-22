[Українська](AutoLoad-and-Macros) · [Русский](RU-AutoLoad-and-Macros) · [English](EN-AutoLoad-and-Macros) · [Deutsch](DE-AutoLoad-and-Macros) · [Français](FR-AutoLoad-and-Macros) · [Italiano](IT-AutoLoad-and-Macros) · [Español](ES-AutoLoad-and-Macros) · [繁體中文](ZH-TW-AutoLoad-and-Macros) · [日本語](JA-AutoLoad-and-Macros) · [한국어](KO-AutoLoad-and-Macros)

# AutoLoad和經理

工作腳本的副檔名是`.csx`。

```text
Full_Client/
  Autoload/
    Autoload.csx
    Scripts/
      Hello.csx
      Position.csx
```

在獨立的完整客戶端中，所選的AutoLoad保存在角色設定檔中。在管理器中，腳本清單儲存在特定的設定檔中。將檔案新增至編輯器本身並不會將其寫入下一個運行集中。

該腳本在設定檔所屬的會話中執行。關閉遊戲視圖或IDE不應混淆不同角色的狀態。

<a name="autoload-launch-rules"></a>
## AutoLoad 啟動規則

程式碼與相依項目未變更時，一般執行與 AutoLoad 可重複使用已驗證的編譯結果。編輯後請儲存檔案，讓下一次從磁碟啟動時使用新程式碼。

Manager 設定檔與 Full 客戶端的 C# Scripts IDE 選項中的三個核取方塊，控制所選角色的 AutoLoad 啟動。從腳本面板或編輯器的 Run 按鈕一般啟動時，會使用各自的執行設定。

- **一次只執行一個 AutoLoad 程序。** 當角色的 AutoLoad 程序正在準備、執行、暫停或停止時，會略過新的 AutoLoad 啟動。
- **每個檔案只執行一個具名 AutoLoad 程序。** 當檔案中的具名程序正在準備、執行、暫停或停止時，會略過同一檔案中另一個具名 AutoLoad 啟動。關閉第一個核取方塊時，可同時執行不同檔案的程序。
- **略過同一程序的重複啟動。** 此選項預設開啟。同一檔案與程序正在準備時，會略過重複請求。無論此選項的狀態如何，正在執行、暫停或停止的程序都會略過同時重複啟動。

關閉前兩個核取方塊時，可同時執行同一檔案中不同的具名程序。略過的請求會立即捨棄。請在程序或檔案可用後再按快捷鍵或按鈕。若要明確停止程序，請使用 Stop 或 [`UO.Terminate`](ZH-TW-UO-Commands-22#entry-api-uo-terminate)。

## 範例AutoLoad

```csharp
UO.Print("AutoLoad started");
await WaitAsync(100);
```

腳本在最後一條語句後結束。若要儲存背景執行，請編寫一個具有等待和終止條件的循環。停止設定檔並停止取消其執行。

## 儲存與重新載入

儲存不會重新啟動正在執行的腳本。下次從 Manager 啟動檔案，以及呼叫所選 AutoLoad 的命令時，會讀取磁碟上的已儲存程式碼。編輯器的 Run 使用目前文件內容。

Reload 只停止所選 AutoLoad 的先前執行，並等待清理完成；遊戲視窗與 Manager 仍可回應。重新載入期間再次按下會提示操作尚在進行。其他檔案與設定檔會繼續執行。

若舊程式碼在 15 秒後仍未結束，會顯示錯誤，而不會一直停在 Loading。請將 Cancellation 傳入非同步等待，待清理完成後重試 Reload。新執行不會與舊執行重疊。編譯錯誤會提供診斷；修正並儲存後可再次 Reload。

```csharp
await Task.Delay(100, Cancellation);
```
