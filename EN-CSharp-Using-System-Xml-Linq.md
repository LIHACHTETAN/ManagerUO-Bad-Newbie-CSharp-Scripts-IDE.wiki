[Українська](CSharp-Using-System-Xml-Linq) · [Русский](RU-CSharp-Using-System-Xml-Linq) · [English](EN-CSharp-Using-System-Xml-Linq) · [Deutsch](DE-CSharp-Using-System-Xml-Linq) · [Français](FR-CSharp-Using-System-Xml-Linq) · [Italiano](IT-CSharp-Using-System-Xml-Linq) · [Español](ES-CSharp-Using-System-Xml-Linq) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Linq) · [日本語](JA-CSharp-Using-System-Xml-Linq) · [한국어](KO-CSharp-Using-System-Xml-Linq)

# `using System.Xml.Linq;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Represents XML trees that can be queried and edited through LINQ.

Representative type `XElement`.

## When to use it

Use `XElement` when a small XML document fits comfortably in memory and callers need direct access to its elements and attributes.

## Availability in the engine

- Explicit directive `using System.Xml.Linq;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.Xml.Linq.dll`
- Assembly forwards types to another DLL `System.Private.Xml.Linq.dll`, `System.Xml.XDocument.dll`

## Quick example · .cs

```csharp
using System.Xml.Linq;

System.Console.WriteLine(typeof(XElement).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Xml.Linq;
using System;

var xml = XElement.Parse("<items><item id='1'/></items>");
Console.WriteLine((int?)xml.Element("item")?.Attribute("id"));
```

## Related topics

- [Microsoft Learn · System.Xml.Linq](https://learn.microsoft.com/dotnet/api/system.xml.linq?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
