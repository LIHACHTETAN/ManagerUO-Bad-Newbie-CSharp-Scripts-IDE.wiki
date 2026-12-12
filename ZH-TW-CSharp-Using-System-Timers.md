[Українська](CSharp-Using-System-Timers) · [Русский](RU-CSharp-Using-System-Timers) · [English](EN-CSharp-Using-System-Timers) · [Deutsch](DE-CSharp-Using-System-Timers) · [Français](FR-CSharp-Using-System-Timers) · [Italiano](IT-CSharp-Using-System-Timers) · [Español](ES-CSharp-Using-System-Timers) · [繁體中文](ZH-TW-CSharp-Using-System-Timers) · [日本語](JA-CSharp-Using-System-Timers) · [한국어](KO-CSharp-Using-System-Timers)

# `using System.Timers;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

排程計時器在間隔結束時觸發單次或重複事件。

代表型別 `Timer`.

## 何時使用

診斷作業需要在指定間隔後只觸發一次回呼時，請將 `System.Timers.Timer` 設為 `AutoReset = false`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Timers;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.ComponentModel.TypeConverter.dll`
- 組件將型別轉送到另一個 DLL `System.ComponentModel.TypeConverter.dll`

## 簡短範例 · .cs

```csharp
using System.Timers;

System.Console.WriteLine(typeof(Timer).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Timers;
using System;

using var timer = new System.Timers.Timer(250) { AutoReset = false };
Console.WriteLine(timer.Interval);
```

## 相關主題

- [Microsoft Learn · System.Timers](https://learn.microsoft.com/dotnet/api/system.timers?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
