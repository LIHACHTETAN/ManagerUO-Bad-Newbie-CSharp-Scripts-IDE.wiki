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

## 範例AutoLoad

```csharp
UO.Print("AutoLoad started");
await WaitAsync(100);
```

腳本在最後一條語句後結束。若要儲存背景執行，請編寫一個具有等待和終止條件的循環。停止設定檔並停止取消其執行。
