[Українська](CSharp-Using-ClassicUO-Utility-Logging) · [Русский](RU-CSharp-Using-ClassicUO-Utility-Logging) · [English](EN-CSharp-Using-ClassicUO-Utility-Logging) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility-Logging) · [Français](FR-CSharp-Using-ClassicUO-Utility-Logging) · [Italiano](IT-CSharp-Using-ClassicUO-Utility-Logging) · [Español](ES-CSharp-Using-ClassicUO-Utility-Logging) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility-Logging) · [日本語](JA-CSharp-Using-ClassicUO-Utility-Logging) · [한국어](KO-CSharp-Using-ClassicUO-Utility-Logging)

# `using ClassicUO.Utility.Logging;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Clientprotokoll mit Flags für Meldungsstufen.

Beispieltyp `LogTypes`.

## Wann verwenden

Setze mit LogTypes die gewünschte Maske für einen vorhandenen Logger.

## Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.Utility.Logging;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.Utility.dll`

## Kurzes Beispiel · .cs

```csharp
using ClassicUO.Utility.Logging;

System.Console.WriteLine(typeof(LogTypes).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.Utility.Logging;

LogTypes severity = LogTypes.Warning | LogTypes.Error;
Console.WriteLine(severity.HasFlag(LogTypes.Error));
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
