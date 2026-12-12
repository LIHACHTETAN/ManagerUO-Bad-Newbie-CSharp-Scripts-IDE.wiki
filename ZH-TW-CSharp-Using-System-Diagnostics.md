[Українська](CSharp-Using-System-Diagnostics) · [Русский](RU-CSharp-Using-System-Diagnostics) · [English](EN-CSharp-Using-System-Diagnostics) · [Deutsch](DE-CSharp-Using-System-Diagnostics) · [Français](FR-CSharp-Using-System-Diagnostics) · [Italiano](IT-CSharp-Using-System-Diagnostics) · [Español](ES-CSharp-Using-System-Diagnostics) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics) · [日本語](JA-CSharp-Using-System-Diagnostics) · [한국어](KO-CSharp-Using-System-Diagnostics)

# `using System.Diagnostics;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供耗時量測、追蹤與處理程序診斷。

代表型別 `Stopwatch`.

## 何時使用

用 Stopwatch 量測一段作業的時間。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Diagnostics;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Diagnostics.DiagnosticSource.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Diagnostics.EventLog.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.PerformanceCounter.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.StackTrace.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## 簡短範例 · .cs

```csharp
using System.Diagnostics;

System.Console.WriteLine(typeof(Stopwatch).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Diagnostics;

var stopwatch = Stopwatch.StartNew();
int squared = 42 * 42;
stopwatch.Stop();
Console.WriteLine($"{squared}: {stopwatch.Elapsed.TotalMilliseconds:F3} ms");
```

## 相關主題

- [Microsoft Learn · System.Diagnostics](https://learn.microsoft.com/dotnet/api/system.diagnostics?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics?view=net-10.0`
