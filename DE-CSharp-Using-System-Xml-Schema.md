[Українська](CSharp-Using-System-Xml-Schema) · [Русский](RU-CSharp-Using-System-Xml-Schema) · [English](EN-CSharp-Using-System-Xml-Schema) · [Deutsch](DE-CSharp-Using-System-Xml-Schema) · [Français](FR-CSharp-Using-System-Xml-Schema) · [Italiano](IT-CSharp-Using-System-Xml-Schema) · [Español](ES-CSharp-Using-System-Xml-Schema) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Schema) · [日本語](JA-CSharp-Using-System-Xml-Schema) · [한국어](KO-CSharp-Using-System-Xml-Schema)

# `using System.Xml.Schema;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Lädt XSD-Schemas und prüft die Struktur von XML-Dokumenten.

Beispieltyp `XmlSchemaSet`.

## Wann verwenden

Sammeln Sie XSD-Dateien in einem `XmlSchemaSet`, wenn ein Import XML gegen vorbereitete Schemata validieren soll.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Xml.Schema;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XDocument.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Xml.Schema;

System.Console.WriteLine(typeof(XmlSchemaSet).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Xml.Schema;
using System;

var schemas = new XmlSchemaSet();
Console.WriteLine(schemas.Count);
```

## Verwandte Themen

- [Microsoft Learn · System.Xml.Schema](https://learn.microsoft.com/dotnet/api/system.xml.schema?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
