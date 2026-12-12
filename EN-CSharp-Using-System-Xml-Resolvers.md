[Українська](CSharp-Using-System-Xml-Resolvers) · [Русский](RU-CSharp-Using-System-Xml-Resolvers) · [English](EN-CSharp-Using-System-Xml-Resolvers) · [Deutsch](DE-CSharp-Using-System-Xml-Resolvers) · [Français](FR-CSharp-Using-System-Xml-Resolvers) · [Italiano](IT-CSharp-Using-System-Xml-Resolvers) · [Español](ES-CSharp-Using-System-Xml-Resolvers) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Resolvers) · [日本語](JA-CSharp-Using-System-Xml-Resolvers) · [한국어](KO-CSharp-Using-System-Xml-Resolvers)

# `using System.Xml.Resolvers;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Resolves XML entities from preloaded data for explicit offline processing.

Representative type `XmlPreloadedResolver`.

## When to use it

Use `XmlPreloadedResolver` when known XML resources should be resolved from preloaded copies, including during offline processing.

## Availability in the engine

- Explicit directive `using System.Xml.Resolvers;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.Xml.dll`
- Assembly forwards types to another DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## Quick example · .cs

```csharp
using System.Xml.Resolvers;

System.Console.WriteLine(typeof(XmlPreloadedResolver).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Xml.Resolvers;
using System;

var resolver = new XmlPreloadedResolver(null, XmlKnownDtds.None);
Console.WriteLine(resolver.GetType().Name);
```

## Related topics

- [Microsoft Learn · System.Xml.Resolvers](https://learn.microsoft.com/dotnet/api/system.xml.resolvers?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
