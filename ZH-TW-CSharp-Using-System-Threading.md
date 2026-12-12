[Українська](CSharp-Using-System-Threading) · [Русский](RU-CSharp-Using-System-Threading) · [English](EN-CSharp-Using-System-Threading) · [Deutsch](DE-CSharp-Using-System-Threading) · [Français](FR-CSharp-Using-System-Threading) · [Italiano](IT-CSharp-Using-System-Threading) · [Español](ES-CSharp-Using-System-Threading) · [繁體中文](ZH-TW-CSharp-Using-System-Threading) · [日本語](JA-CSharp-Using-System-Threading) · [한국어](KO-CSharp-Using-System-Threading)

# `using System.Threading;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供取消、同步與執行緒協調的基本操作。

代表型別 `CancellationTokenSource`.

## 何時使用

若關閉視窗或按下取消時需停止長時間作業，請傳入 `CancellationTokenSource.Token`。

## 引擎中的可用性

- 在 .csx 中自動匯入 `using System.Threading;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`, `System.Threading.AccessControl.dll`, `System.Threading.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Threading.Overlapped.dll`, `System.Threading.Thread.dll`, `System.Threading.ThreadPool.dll`, `System.Threading.dll`

## 簡短範例 · .cs

```csharp
using System.Threading;

System.Console.WriteLine(typeof(CancellationTokenSource).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Threading;
using System;

using var request = new CancellationTokenSource();
request.Cancel();
Console.WriteLine(request.Token.IsCancellationRequested);
```

## 相關主題

- [Microsoft Learn · System.Threading](https://learn.microsoft.com/dotnet/api/system.threading?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
