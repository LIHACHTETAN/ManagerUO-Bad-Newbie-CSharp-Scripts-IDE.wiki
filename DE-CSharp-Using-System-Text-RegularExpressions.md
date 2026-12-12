[Українська](CSharp-Using-System-Text-RegularExpressions) · [Русский](RU-CSharp-Using-System-Text-RegularExpressions) · [English](EN-CSharp-Using-System-Text-RegularExpressions) · [Deutsch](DE-CSharp-Using-System-Text-RegularExpressions) · [Français](FR-CSharp-Using-System-Text-RegularExpressions) · [Italiano](IT-CSharp-Using-System-Text-RegularExpressions) · [Español](ES-CSharp-Using-System-Text-RegularExpressions) · [繁體中文](ZH-TW-CSharp-Using-System-Text-RegularExpressions) · [日本語](JA-CSharp-Using-System-Text-RegularExpressions) · [한국어](KO-CSharp-Using-System-Text-RegularExpressions)

# `using System.Text.RegularExpressions;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Sucht, validiert und ersetzt Text anhand von Mustern.

Beispieltyp `Regex`.

## Wann verwenden

Extrahieren Sie mit `Regex.Match` den passenden Ausschnitt eines bekannten Formats, etwa die Zahl einer Zählerzeile.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Text.RegularExpressions;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Text.RegularExpressions.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Text.RegularExpressions.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Text.RegularExpressions;

System.Console.WriteLine(typeof(Regex).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Text.RegularExpressions;
using System;

var match = Regex.Match("ore: 42", @"\d+");
Console.WriteLine(match.Value);
```

## Verwandte Themen

- [Microsoft Learn · System.Text.RegularExpressions](https://learn.microsoft.com/dotnet/api/system.text.regularexpressions?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
