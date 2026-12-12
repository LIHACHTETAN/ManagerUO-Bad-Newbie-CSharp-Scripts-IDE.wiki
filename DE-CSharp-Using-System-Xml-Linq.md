[Українська](CSharp-Using-System-Xml-Linq) · [Русский](RU-CSharp-Using-System-Xml-Linq) · [English](EN-CSharp-Using-System-Xml-Linq) · [Deutsch](DE-CSharp-Using-System-Xml-Linq) · [Français](FR-CSharp-Using-System-Xml-Linq) · [Italiano](IT-CSharp-Using-System-Xml-Linq) · [Español](ES-CSharp-Using-System-Xml-Linq) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Linq) · [日本語](JA-CSharp-Using-System-Xml-Linq) · [한국어](KO-CSharp-Using-System-Xml-Linq)

# `using System.Xml.Linq;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Stellt XML-Bäume dar, die mit LINQ abgefragt und bearbeitet werden können.

Beispieltyp `XElement`.

## Wann verwenden

Verwenden Sie `XElement`, wenn ein kleines XML-Dokument in den Speicher passt und direkter Zugriff auf Elemente und Attribute nötig ist.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Xml.Linq;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.Xml.Linq.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.Xml.Linq.dll`, `System.Xml.XDocument.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Xml.Linq;

System.Console.WriteLine(typeof(XElement).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Xml.Linq;
using System;

var xml = XElement.Parse("<items><item id='1'/></items>");
Console.WriteLine((int?)xml.Element("item")?.Attribute("id"));
```

## Verwandte Themen

- [Microsoft Learn · System.Xml.Linq](https://learn.microsoft.com/dotnet/api/system.xml.linq?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
