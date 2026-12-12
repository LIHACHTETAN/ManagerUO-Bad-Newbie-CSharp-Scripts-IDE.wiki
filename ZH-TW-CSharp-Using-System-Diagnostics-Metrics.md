[Українська](CSharp-Using-System-Diagnostics-Metrics) · [Русский](RU-CSharp-Using-System-Diagnostics-Metrics) · [English](EN-CSharp-Using-System-Diagnostics-Metrics) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Metrics) · [Français](FR-CSharp-Using-System-Diagnostics-Metrics) · [Italiano](IT-CSharp-Using-System-Diagnostics-Metrics) · [Español](ES-CSharp-Using-System-Diagnostics-Metrics) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Metrics) · [日本語](JA-CSharp-Using-System-Diagnostics-Metrics) · [한국어](KO-CSharp-Using-System-Diagnostics-Metrics)

# `using System.Diagnostics.Metrics;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供計數器、長條分布等量測工具。

代表型別 `Meter`.

## 何時使用

把已處理的背包資料列數交給現有量測接收器。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Diagnostics.Metrics;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Diagnostics.DiagnosticSource.dll`

## 簡短範例 · .cs

```csharp
using System.Diagnostics.Metrics;

System.Console.WriteLine(typeof(Meter).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Diagnostics.Metrics;

using var meter = new Meter("Example.Inventory", "1.0");
var counter = meter.CreateCounter<int>("inventory.checked");
counter.Add(1);
Console.WriteLine(counter.Name);
```

## 相關主題

- [Microsoft Learn · System.Diagnostics.Metrics](https://learn.microsoft.com/dotnet/api/system.diagnostics.metrics?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.metrics?view=net-10.0`
