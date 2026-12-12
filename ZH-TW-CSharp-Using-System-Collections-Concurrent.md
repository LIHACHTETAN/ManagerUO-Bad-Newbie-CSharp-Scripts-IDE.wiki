[Українська](CSharp-Using-System-Collections-Concurrent) · [Русский](RU-CSharp-Using-System-Collections-Concurrent) · [English](EN-CSharp-Using-System-Collections-Concurrent) · [Deutsch](DE-CSharp-Using-System-Collections-Concurrent) · [Français](FR-CSharp-Using-System-Collections-Concurrent) · [Italiano](IT-CSharp-Using-System-Collections-Concurrent) · [Español](ES-CSharp-Using-System-Collections-Concurrent) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Concurrent) · [日本語](JA-CSharp-Using-System-Collections-Concurrent) · [한국어](KO-CSharp-Using-System-Collections-Concurrent)

# `using System.Collections.Concurrent;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供可安全並行存取的集合。

代表型別 `ConcurrentQueue<T>`.

## 何時使用

透過 ConcurrentQueue 在並行工作間傳送訊息。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Collections.Concurrent;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`

## 簡短範例 · .cs

```csharp
using System.Collections.Concurrent;

System.Console.WriteLine(typeof(ConcurrentQueue<int>).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Collections.Concurrent;

var queue = new ConcurrentQueue<string>();
queue.Enqueue("Inventory refreshed");
if (queue.TryDequeue(out var message)) Console.WriteLine(message);
```

## 相關主題

- [Microsoft Learn · System.Collections.Concurrent](https://learn.microsoft.com/dotnet/api/system.collections.concurrent?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent?view=net-10.0`
