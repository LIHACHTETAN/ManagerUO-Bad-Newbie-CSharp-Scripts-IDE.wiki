[Українська](CSharp-Using-System-Formats-Asn1) · [Русский](RU-CSharp-Using-System-Formats-Asn1) · [English](EN-CSharp-Using-System-Formats-Asn1) · [Deutsch](DE-CSharp-Using-System-Formats-Asn1) · [Français](FR-CSharp-Using-System-Formats-Asn1) · [Italiano](IT-CSharp-Using-System-Formats-Asn1) · [Español](ES-CSharp-Using-System-Formats-Asn1) · [繁體中文](ZH-TW-CSharp-Using-System-Formats-Asn1) · [日本語](JA-CSharp-Using-System-Formats-Asn1) · [한국어](KO-CSharp-Using-System-Formats-Asn1)

# `using System.Formats.Asn1;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Binäre ASN.1-Leser und -Schreiber für BER, CER und DER.

Beispieltyp `AsnReader`.

## Wann verwenden

Dekodiere ein DER-Ganzzahlfeld aus einem lokal vorhandenen Zertifikat oder Testdatensatz.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Formats.Asn1;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Formats.Asn1.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Formats.Asn1;

System.Console.WriteLine(typeof(AsnReader).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Formats.Asn1;

var reader = new AsnReader(new byte[] { 0x02, 0x01, 0x2A }, AsnEncodingRules.DER);
Console.WriteLine(reader.ReadInteger());
```

## Verwandte Themen

- [Microsoft Learn · System.Formats.Asn1](https://learn.microsoft.com/dotnet/api/system.formats.asn1?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.asn1?view=net-10.0`
