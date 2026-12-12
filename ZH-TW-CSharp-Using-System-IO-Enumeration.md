[Українська](CSharp-Using-System-IO-Enumeration) · [Русский](RU-CSharp-Using-System-IO-Enumeration) · [English](EN-CSharp-Using-System-IO-Enumeration) · [Deutsch](DE-CSharp-Using-System-IO-Enumeration) · [Français](FR-CSharp-Using-System-IO-Enumeration) · [Italiano](IT-CSharp-Using-System-IO-Enumeration) · [Español](ES-CSharp-Using-System-IO-Enumeration) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Enumeration) · [日本語](JA-CSharp-Using-System-IO-Enumeration) · [한국어](KO-CSharp-Using-System-IO-Enumeration)

# `using System.IO.Enumeration;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

比對檔名模式，並支援自訂目錄列舉。

代表型別 `FileSystemName`.

## 何時使用

掃描目錄時，以 `FileSystemName.MatchesSimpleExpression` 選出 `.csx` 檔名，再依專案規則決定是否區分大小寫。

## 引擎中的可用性

- 明確匯入指示詞 `using System.IO.Enumeration;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 簡短範例 · .cs

```csharp
using System.IO.Enumeration;

System.Console.WriteLine(typeof(FileSystemName).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.IO.Enumeration;
using System;

Console.WriteLine(FileSystemName.MatchesSimpleExpression("*.csx", "demo.csx"));
```

## 相關主題

- [Microsoft Learn · System.IO.Enumeration](https://learn.microsoft.com/dotnet/api/system.io.enumeration?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
