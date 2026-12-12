[Українська](CSharp-Using-System-Linq) · [Русский](RU-CSharp-Using-System-Linq) · [English](EN-CSharp-Using-System-Linq) · [Deutsch](DE-CSharp-Using-System-Linq) · [Français](FR-CSharp-Using-System-Linq) · [Italiano](IT-CSharp-Using-System-Linq) · [Español](ES-CSharp-Using-System-Linq) · [繁體中文](ZH-TW-CSharp-Using-System-Linq) · [日本語](JA-CSharp-Using-System-Linq) · [한국어](KO-CSharp-Using-System-Linq)

# `using System.Linq;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

篩選、轉換、分組、聯結及彙總序列。

代表型別 `Enumerable`.

## 何時使用

先用 `Where` 篩出超過門檻的值，再以 `Order` 排序。呼叫端需要當下結果的陣列時，可呼叫 `ToArray`。

## 引擎中的可用性

- 在 .csx 中自動匯入 `using System.Linq;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Collections.Immutable.dll`, `System.Linq.AsyncEnumerable.dll`, `System.Linq.Expressions.dll`, `System.Linq.Parallel.dll`, `System.Linq.Queryable.dll`, `System.Linq.dll`
- 組件將型別轉送到另一個 DLL `System.Linq.Expressions.dll`, `System.Linq.Parallel.dll`, `System.Linq.Queryable.dll`, `System.Linq.dll`

## 簡短範例 · .cs

```csharp
using System.Linq;

System.Console.WriteLine(typeof(Enumerable).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Linq;
using System;

int[] hits = [22, 80, 41];
int[] healthy = hits.Where(hp => hp >= 40).Order().ToArray();
Console.WriteLine(string.Join(", ", healthy));
```

## 相關主題

- [Microsoft Learn · System.Linq](https://learn.microsoft.com/dotnet/api/system.linq?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
