[Українська](CSharp-Using-System-Security-Cryptography-Xml) · [Русский](RU-CSharp-Using-System-Security-Cryptography-Xml) · [English](EN-CSharp-Using-System-Security-Cryptography-Xml) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-Xml) · [Français](FR-CSharp-Using-System-Security-Cryptography-Xml) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-Xml) · [Español](ES-CSharp-Using-System-Security-Cryptography-Xml) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-Xml) · [日本語](JA-CSharp-Using-System-Security-Cryptography-Xml) · [한국어](KO-CSharp-Using-System-Security-Cryptography-Xml)

# `using System.Security.Cryptography.Xml;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供 XML 文件的簽章與加密格式。

代表型別 `SignedXml`.

## 何時使用

XML 簽章涵蓋文件特定部分時，可使用含元素識別碼的 `Reference`。

## 引擎中的可用性

- 需要額外的組件參考 `using System.Security.Cryptography.Xml;`
- 組件 `System.Security.Cryptography.Xml.dll`
- 組件將型別轉送到另一個 DLL `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.Xml.dll`

## 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Security.Cryptography.Xml;

System.Console.WriteLine(typeof(SignedXml).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Security.Cryptography.Xml;
using System;

var reference = new System.Security.Cryptography.Xml.Reference("#message");
Console.WriteLine(reference.Uri);
```

## 相關主題

- [Microsoft Learn · System.Security.Cryptography.Xml](https://learn.microsoft.com/dotnet/api/system.security.cryptography.xml?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
