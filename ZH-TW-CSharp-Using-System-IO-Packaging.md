[Українська](CSharp-Using-System-IO-Packaging) · [Русский](RU-CSharp-Using-System-IO-Packaging) · [English](EN-CSharp-Using-System-IO-Packaging) · [Deutsch](DE-CSharp-Using-System-IO-Packaging) · [Français](FR-CSharp-Using-System-IO-Packaging) · [Italiano](IT-CSharp-Using-System-IO-Packaging) · [Español](ES-CSharp-Using-System-IO-Packaging) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Packaging) · [日本語](JA-CSharp-Using-System-IO-Packaging) · [한국어](KO-CSharp-Using-System-IO-Packaging)

# `using System.IO.Packaging;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

讀寫由組件部分和關聯性組成的套件，例如 Open XML 容器。

代表型別 `Package`.

## 何時使用

需要尋找或建立 Open XML 文件各部分之間的關聯時，可使用 `Package`。

## 引擎中的可用性

- 需要額外的組件參考 `using System.IO.Packaging;`
- 組件 `System.IO.Packaging.dll`
- 組件將型別轉送到另一個 DLL `System.IO.Packaging.dll`

## 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.IO.Packaging;

System.Console.WriteLine(typeof(Package).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.IO.Packaging;
using System;
using System.Linq;

using var contents = new System.IO.MemoryStream();
using var package = Package.Open(contents, System.IO.FileMode.Create);
Console.WriteLine(package.GetParts().Count());
```

## 相關主題

- [Microsoft Learn · System.IO.Packaging](https://learn.microsoft.com/dotnet/api/system.io.packaging?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
