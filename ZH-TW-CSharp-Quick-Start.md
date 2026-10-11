[Українська](CSharp-Quick-Start) · [Русский](RU-CSharp-Quick-Start) · [English](EN-CSharp-Quick-Start) · [Deutsch](DE-CSharp-Quick-Start) · [Français](FR-CSharp-Quick-Start) · [Italiano](IT-CSharp-Quick-Start) · [Español](ES-CSharp-Quick-Start) · [繁體中文](ZH-TW-CSharp-Quick-Start) · [日本語](JA-CSharp-Quick-Start) · [한국어](KO-CSharp-Quick-Start)

# 第一個C#-腳本

1. 以完整版或在選定的管理器會話中開啟 C# Scripts IDE。
2. 建立一個檔案並以副檔名`.csx`儲存。
3. 透過驗證檢查文件，然後透過運行運行。

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

程式碼是從上到下執行的。無需建立類別`Program`或方法`Main`。管理器清單中的名稱`Main`表示檔案啟動點。

`UO`指的是目前會話的字元。 `WaitAsync` 執行可取消的等待； `Args` 包含啟動參數； `Cancellation` – 停止令牌。

暫停會保留進度狀態。停止會在受控執行點終止腳本。關閉編輯器和停止腳本是不同的操作。

[例](ZH-TW-Examples-and-Recipes) · [AutoLoad](ZH-TW-AutoLoad-and-Macros)
