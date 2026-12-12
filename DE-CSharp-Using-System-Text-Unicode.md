[Українська](CSharp-Using-System-Text-Unicode) · [Русский](RU-CSharp-Using-System-Text-Unicode) · [English](EN-CSharp-Using-System-Text-Unicode) · [Deutsch](DE-CSharp-Using-System-Text-Unicode) · [Français](FR-CSharp-Using-System-Text-Unicode) · [Italiano](IT-CSharp-Using-System-Text-Unicode) · [Español](ES-CSharp-Using-System-Text-Unicode) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Unicode) · [日本語](JA-CSharp-Using-System-Text-Unicode) · [한국어](KO-CSharp-Using-System-Text-Unicode)

# `using System.Text.Unicode;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Definiert Unicode-Blöcke und Hilfsfunktionen für die direkte Verarbeitung von UTF-8-Text.

Beispieltyp `UnicodeRanges`.

## Wann verwenden

Verwenden Sie `UnicodeRanges` für einen ausdrücklich zulässigen Zeichenbereich im Encoder, beispielsweise Basic Latin.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Text.Unicode;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Text.Encodings.Web.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Text.Unicode;

System.Console.WriteLine(typeof(UnicodeRanges).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Text.Unicode;
using System;

Console.WriteLine(UnicodeRanges.BasicLatin.Length);
```

## Verwandte Themen

- [Microsoft Learn · System.Text.Unicode](https://learn.microsoft.com/dotnet/api/system.text.unicode?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
