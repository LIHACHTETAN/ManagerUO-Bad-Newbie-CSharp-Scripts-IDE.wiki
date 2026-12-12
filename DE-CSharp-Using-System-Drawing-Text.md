[Українська](CSharp-Using-System-Drawing-Text) · [Русский](RU-CSharp-Using-System-Drawing-Text) · [English](EN-CSharp-Using-System-Drawing-Text) · [Deutsch](DE-CSharp-Using-System-Drawing-Text) · [Français](FR-CSharp-Using-System-Drawing-Text) · [Italiano](IT-CSharp-Using-System-Drawing-Text) · [Español](ES-CSharp-Using-System-Drawing-Text) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Text) · [日本語](JA-CSharp-Using-System-Drawing-Text) · [한국어](KO-CSharp-Using-System-Drawing-Text)

# `using System.Drawing.Text;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

GDI+-Textrenderinghinweise und Schriftartensammlungen.

Beispieltyp `TextRenderingHint`.

## Wann verwenden

Wähle die Kantenglättung für eine Beschriftung in einer Windows-Zeichenanwendung.

## Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Drawing.Text;`
- Assemblys `System.Drawing.Common.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Drawing.Common.dll`

## Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Drawing.Text;

System.Console.WriteLine(typeof(TextRenderingHint).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Drawing.Text;

TextRenderingHint style = TextRenderingHint.AntiAliasGridFit;
Console.WriteLine(style);
```

## Verwandte Themen

- [Microsoft Learn · System.Drawing.Text](https://learn.microsoft.com/dotnet/api/system.drawing.text?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.text?view=dotnet-plat-ext-10.0`
