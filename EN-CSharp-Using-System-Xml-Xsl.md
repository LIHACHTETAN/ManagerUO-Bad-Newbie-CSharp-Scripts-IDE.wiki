[Українська](CSharp-Using-System-Xml-Xsl) · [Русский](RU-CSharp-Using-System-Xml-Xsl) · [English](EN-CSharp-Using-System-Xml-Xsl) · [Deutsch](DE-CSharp-Using-System-Xml-Xsl) · [Français](FR-CSharp-Using-System-Xml-Xsl) · [Italiano](IT-CSharp-Using-System-Xml-Xsl) · [Español](ES-CSharp-Using-System-Xml-Xsl) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Xsl) · [日本語](JA-CSharp-Using-System-Xml-Xsl) · [한국어](KO-CSharp-Using-System-Xml-Xsl)

# `using System.Xml.Xsl;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Configures XSLT arguments and runs stylesheet transformations.

Representative type `XsltArgumentList`.

## When to use it

Use `XsltArgumentList` to parameterize a reusable XSLT transform, such as supplying a different item limit for each report.

## Availability in the engine

- Explicit directive `using System.Xml.Xsl;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.Xml.dll`
- Assembly forwards types to another DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## Quick example · .cs

```csharp
using System.Xml.Xsl;

System.Console.WriteLine(typeof(XsltArgumentList).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Xml.Xsl;
using System;

var arguments = new XsltArgumentList();
arguments.AddParam("limit", "", 5);
Console.WriteLine(arguments.GetParam("limit", ""));
```

## Related topics

- [Microsoft Learn · System.Xml.Xsl](https://learn.microsoft.com/dotnet/api/system.xml.xsl?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
