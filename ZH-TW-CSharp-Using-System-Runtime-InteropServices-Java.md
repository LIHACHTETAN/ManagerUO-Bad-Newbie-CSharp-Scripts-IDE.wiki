[Українська](CSharp-Using-System-Runtime-InteropServices-Java) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-Java) · [English](EN-CSharp-Using-System-Runtime-InteropServices-Java) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-Java) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-Java) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-Java) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-Java) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-Java) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-Java) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-Java)

# `using System.Runtime.InteropServices.Java;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供跨越 Java 執行階段邊界的 CLR 基礎設施。

代表型別 `JavaMarshal`.

## 何時使用

執行階段有提供橋接，且配接器需要在 .NET 與 Java 之間傳遞值時，可查閱 `JavaMarshal`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.InteropServices.Java;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`

## 簡短範例 · .cs

```csharp
using System.Runtime.InteropServices.Java;

System.Console.WriteLine(typeof(JavaMarshal).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.InteropServices.Java;
using System;

Console.WriteLine(typeof(JavaMarshal).Assembly.GetName().Name);
```

## 相關主題

- [Microsoft Learn · System.Runtime.InteropServices.Java](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.java?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
