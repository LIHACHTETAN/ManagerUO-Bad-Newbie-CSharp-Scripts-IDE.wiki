[Українська](CSharp-Using-System-Globalization) · [Русский](RU-CSharp-Using-System-Globalization) · [English](EN-CSharp-Using-System-Globalization) · [Deutsch](DE-CSharp-Using-System-Globalization) · [Français](FR-CSharp-Using-System-Globalization) · [Italiano](IT-CSharp-Using-System-Globalization) · [Español](ES-CSharp-Using-System-Globalization) · [繁體中文](ZH-TW-CSharp-Using-System-Globalization) · [日本語](JA-CSharp-Using-System-Globalization) · [한국어](KO-CSharp-Using-System-Globalization)

# `using System.Globalization;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Kulturen und Regeln für Zahlen, Datumswerte und Kalender.

Beispieltyp `CultureInfo`.

## Wann verwenden

Verwende InvariantCulture für gespeicherte Daten und die gewünschte Anzeigekultur für die Oberfläche.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Globalization;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Globalization;

System.Console.WriteLine(typeof(CultureInfo).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Globalization;

decimal amount = decimal.Parse("42.5", CultureInfo.InvariantCulture);
Console.WriteLine(amount.ToString("0.00", CultureInfo.InvariantCulture));
```

## Verwandte Themen

- [Microsoft Learn · System.Globalization](https://learn.microsoft.com/dotnet/api/system.globalization?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.globalization?view=net-10.0`
