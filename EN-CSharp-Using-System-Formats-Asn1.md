[Українська](CSharp-Using-System-Formats-Asn1) · [Русский](RU-CSharp-Using-System-Formats-Asn1) · [English](EN-CSharp-Using-System-Formats-Asn1) · [Deutsch](DE-CSharp-Using-System-Formats-Asn1) · [Français](FR-CSharp-Using-System-Formats-Asn1) · [Italiano](IT-CSharp-Using-System-Formats-Asn1) · [Español](ES-CSharp-Using-System-Formats-Asn1) · [繁體中文](ZH-TW-CSharp-Using-System-Formats-Asn1) · [日本語](JA-CSharp-Using-System-Formats-Asn1) · [한국어](KO-CSharp-Using-System-Formats-Asn1)

# `using System.Formats.Asn1;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

ASN.1 binary readers and writers for BER, CER and DER data.

Representative type `AsnReader`.

## When to use it

Decode a DER integer field in a locally supplied certificate or test payload.

## Availability in the engine

- Explicit directive `using System.Formats.Asn1;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Formats.Asn1.dll`

## Quick example · .cs

```csharp
using System.Formats.Asn1;

System.Console.WriteLine(typeof(AsnReader).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Formats.Asn1;

var reader = new AsnReader(new byte[] { 0x02, 0x01, 0x2A }, AsnEncodingRules.DER);
Console.WriteLine(reader.ReadInteger());
```

## Related topics

- [Microsoft Learn · System.Formats.Asn1](https://learn.microsoft.com/dotnet/api/system.formats.asn1?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.asn1?view=net-10.0`
