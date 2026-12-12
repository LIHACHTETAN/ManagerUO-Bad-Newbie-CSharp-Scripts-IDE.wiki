[Українська](CSharp-Using-System-Linq-Expressions-Interpreter) · [Русский](RU-CSharp-Using-System-Linq-Expressions-Interpreter) · [English](EN-CSharp-Using-System-Linq-Expressions-Interpreter) · [Deutsch](DE-CSharp-Using-System-Linq-Expressions-Interpreter) · [Français](FR-CSharp-Using-System-Linq-Expressions-Interpreter) · [Italiano](IT-CSharp-Using-System-Linq-Expressions-Interpreter) · [Español](ES-CSharp-Using-System-Linq-Expressions-Interpreter) · [繁體中文](ZH-TW-CSharp-Using-System-Linq-Expressions-Interpreter) · [日本語](JA-CSharp-Using-System-Linq-Expressions-Interpreter) · [한국어](KO-CSharp-Using-System-Linq-Expressions-Interpreter)

# `using System.Linq.Expressions.Interpreter;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含運算式樹狀結構直譯器的基礎設施。

代表型別 `LightLambda`.

## 何時使用

程式碼產生受限時，可對相容的運算式樹狀結構使用 `Compile(preferInterpretation: true)`，並在目標執行階段驗證行為。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Linq.Expressions.Interpreter;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Linq.Expressions.dll`

## 簡短範例 · .cs

```csharp
using System.Linq.Expressions.Interpreter;

System.Console.WriteLine(typeof(LightLambda).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Linq.Expressions.Interpreter;
using System;

System.Linq.Expressions.Expression<Func<int>> expr = () => 6 * 7;
Console.WriteLine(expr.Compile(preferInterpretation: true)());
```

## 相關主題

- [Microsoft Learn · System.Linq.Expressions.Interpreter](https://learn.microsoft.com/dotnet/api/system.linq.expressions.interpreter?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
