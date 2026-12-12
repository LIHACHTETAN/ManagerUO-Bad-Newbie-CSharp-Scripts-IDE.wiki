[Українська](CSharp-Using-System-CodeDom-Compiler) · [Русский](RU-CSharp-Using-System-CodeDom-Compiler) · [English](EN-CSharp-Using-System-CodeDom-Compiler) · [Deutsch](DE-CSharp-Using-System-CodeDom-Compiler) · [Français](FR-CSharp-Using-System-CodeDom-Compiler) · [Italiano](IT-CSharp-Using-System-CodeDom-Compiler) · [Español](ES-CSharp-Using-System-CodeDom-Compiler) · [繁體中文](ZH-TW-CSharp-Using-System-CodeDom-Compiler) · [日本語](JA-CSharp-Using-System-CodeDom-Compiler) · [한국어](KO-CSharp-Using-System-CodeDom-Compiler)

# `using System.CodeDom.Compiler;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

原始碼產生器使用的中繼資料及工具型別。GeneratedCodeAttribute 位於核心執行階段。

代表型別 `GeneratedCodeAttribute`.

## 何時使用

在產生的宣告上標記產生工具的名稱與版本。

## 引擎中的可用性

- 明確匯入指示詞 `using System.CodeDom.Compiler;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.CodeDom.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 簡短範例 · .cs

```csharp
using System.CodeDom.Compiler;

System.Console.WriteLine(typeof(GeneratedCodeAttribute).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.CodeDom.Compiler;

var origin = new GeneratedCodeAttribute("ExampleGenerator", "1.0");
Console.WriteLine(origin.Tool);
```

## 相關主題

- [Microsoft Learn · System.CodeDom.Compiler](https://learn.microsoft.com/dotnet/api/system.codedom.compiler?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom.compiler?view=net-10.0`
