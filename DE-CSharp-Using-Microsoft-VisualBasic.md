[Українська](CSharp-Using-Microsoft-VisualBasic) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic) · [English](EN-CSharp-Using-Microsoft-VisualBasic) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic) · [Français](FR-CSharp-Using-Microsoft-VisualBasic) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic) · [Español](ES-CSharp-Using-Microsoft-VisualBasic) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic)

# `using Microsoft.VisualBasic;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Wiederverwendbare Zeichenfolgen- und Konvertierungsfunktionen aus Visual Basic.

Beispieltyp `Strings`.

## Wann verwenden

Übernimm die Semantik einer portierten VB-Routine, die die letzten Zeichen einer Kennung extrahiert.

## Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.VisualBasic;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `Microsoft.VisualBasic.Core.dll`
- Assembly leitet Typen an eine andere DLL weiter `Microsoft.VisualBasic.Core.dll`, `System.CodeDom.dll`

## Kurzes Beispiel · .cs

```csharp
using Microsoft.VisualBasic;

System.Console.WriteLine(typeof(Strings).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.VisualBasic;

Console.WriteLine(Strings.Right("ore-0042", 4));
```

## Verwandte Themen

- [Microsoft Learn · Microsoft.VisualBasic](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic?view=net-10.0`
