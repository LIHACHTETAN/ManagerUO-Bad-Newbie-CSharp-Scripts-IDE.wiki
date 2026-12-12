[Українська](CSharp-Using-System-Formats-Asn1) · [Русский](RU-CSharp-Using-System-Formats-Asn1) · [English](EN-CSharp-Using-System-Formats-Asn1) · [Deutsch](DE-CSharp-Using-System-Formats-Asn1) · [Français](FR-CSharp-Using-System-Formats-Asn1) · [Italiano](IT-CSharp-Using-System-Formats-Asn1) · [Español](ES-CSharp-Using-System-Formats-Asn1) · [繁體中文](ZH-TW-CSharp-Using-System-Formats-Asn1) · [日本語](JA-CSharp-Using-System-Formats-Asn1) · [한국어](KO-CSharp-Using-System-Formats-Asn1)

# `using System.Formats.Asn1;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

用於 BER、CER、DER 的 ASN.1 二進位讀取器與寫入器。

代表型別 `AsnReader`.

## 何時使用

解碼本機憑證或測試資料中的 DER 整數欄位。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Formats.Asn1;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Formats.Asn1.dll`

## 簡短範例 · .cs

```csharp
using System.Formats.Asn1;

System.Console.WriteLine(typeof(AsnReader).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Formats.Asn1;

var reader = new AsnReader(new byte[] { 0x02, 0x01, 0x2A }, AsnEncodingRules.DER);
Console.WriteLine(reader.ReadInteger());
```

## 相關主題

- [Microsoft Learn · System.Formats.Asn1](https://learn.microsoft.com/dotnet/api/system.formats.asn1?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.asn1?view=net-10.0`
