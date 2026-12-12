[Українська](CSharp-Using-System-Xml) · [Русский](RU-CSharp-Using-System-Xml) · [English](EN-CSharp-Using-System-Xml) · [Deutsch](DE-CSharp-Using-System-Xml) · [Français](FR-CSharp-Using-System-Xml) · [Italiano](IT-CSharp-Using-System-Xml) · [Español](ES-CSharp-Using-System-Xml) · [繁體中文](ZH-TW-CSharp-Using-System-Xml) · [日本語](JA-CSharp-Using-System-Xml) · [한국어](KO-CSharp-Using-System-Xml)

# `using System.Xml;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Reads and writes XML using streaming readers, writers and the DOM.

Representative type `XmlReader`.

## When to use it

Use `XmlReader` to stream through an XML document and extract individual elements without loading a full tree.

## Availability in the engine

- Explicit directive `using System.Xml;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`
- Assembly forwards types to another DLL `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Xml.ReaderWriter.dll`

## Quick example · .cs

```csharp
using System.Xml;

System.Console.WriteLine(typeof(XmlReader).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Xml;
using System;

using var xml = XmlReader.Create(new System.IO.StringReader("<count>42</count>"));
xml.MoveToContent();
Console.WriteLine(xml.ReadElementContentAsInt());
```

## Related topics

- [Microsoft Learn · System.Xml](https://learn.microsoft.com/dotnet/api/system.xml?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
