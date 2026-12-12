[Українська](CSharp-Using-System-Drawing) · [Русский](RU-CSharp-Using-System-Drawing) · [English](EN-CSharp-Using-System-Drawing) · [Deutsch](DE-CSharp-Using-System-Drawing) · [Français](FR-CSharp-Using-System-Drawing) · [Italiano](IT-CSharp-Using-System-Drawing) · [Español](ES-CSharp-Using-System-Drawing) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing) · [日本語](JA-CSharp-Using-System-Drawing) · [한국어](KO-CSharp-Using-System-Drawing)

# `using System.Drawing;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

2D-Geometrie und Farben. Das Beispiel nutzt plattformübergreifende Grundtypen.

Beispieltyp `Rectangle`.

## Wann verwenden

Prüfe vor dem Zeichnen oder Weiterleiten einer Eingabe, ob ein Punkt im Rechteck liegt.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Drawing;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Primitives.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Common.dll`, `System.Drawing.Primitives.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Drawing;

System.Console.WriteLine(typeof(Rectangle).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Drawing;

var journal = new Rectangle(10, 20, 180, 60);
Console.WriteLine(journal.Contains(new Point(30, 35)));
```

## Verwandte Themen

- [Microsoft Learn · System.Drawing](https://learn.microsoft.com/dotnet/api/system.drawing?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing?view=net-10.0`
