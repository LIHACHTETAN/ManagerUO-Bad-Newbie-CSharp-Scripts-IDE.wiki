[Українська](CSharp-Using-System-Linq-Expressions) · [Русский](RU-CSharp-Using-System-Linq-Expressions) · [English](EN-CSharp-Using-System-Linq-Expressions) · [Deutsch](DE-CSharp-Using-System-Linq-Expressions) · [Français](FR-CSharp-Using-System-Linq-Expressions) · [Italiano](IT-CSharp-Using-System-Linq-Expressions) · [Español](ES-CSharp-Using-System-Linq-Expressions) · [繁體中文](ZH-TW-CSharp-Using-System-Linq-Expressions) · [日本語](JA-CSharp-Using-System-Linq-Expressions) · [한국어](KO-CSharp-Using-System-Linq-Expressions)

# `using System.Linq.Expressions;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

建立可供檢查的運算式樹狀結構，用於查詢或動態規則。

代表型別 `Expression`.

## 何時使用

查詢產生器需要檢查條件結構，或程式碼要先組合條件再編譯成委派時，可使用 `Expression<Func<…>>`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Linq.Expressions;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Linq.Expressions.dll`
- 組件將型別轉送到另一個 DLL `System.Linq.Expressions.dll`

## 簡短範例 · .cs

```csharp
using System.Linq.Expressions;

System.Console.WriteLine(typeof(Expression).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Linq.Expressions;
using System;

Expression<Func<int, bool>> isHealthy = hp => hp >= 40;
Console.WriteLine(isHealthy.Compile()(55));
```

## 相關主題

- [Microsoft Learn · System.Linq.Expressions](https://learn.microsoft.com/dotnet/api/system.linq.expressions?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
