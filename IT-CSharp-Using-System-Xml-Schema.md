[Українська](CSharp-Using-System-Xml-Schema) · [Русский](RU-CSharp-Using-System-Xml-Schema) · [English](EN-CSharp-Using-System-Xml-Schema) · [Deutsch](DE-CSharp-Using-System-Xml-Schema) · [Français](FR-CSharp-Using-System-Xml-Schema) · [Italiano](IT-CSharp-Using-System-Xml-Schema) · [Español](ES-CSharp-Using-System-Xml-Schema) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Schema) · [日本語](JA-CSharp-Using-System-Xml-Schema) · [한국어](KO-CSharp-Using-System-Xml-Schema)

# `using System.Xml.Schema;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Carica schemi XSD e convalida la struttura dei documenti XML.

Tipo rappresentativo `XmlSchemaSet`.

## Quando usarlo

Riunisci i file XSD in un `XmlSchemaSet` se un’importazione deve convalidare la struttura XML contro schemi preparati.

## Disponibilità nel motore

- Direttiva esplicita `using System.Xml.Schema;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XDocument.dll`

## Esempio breve · .cs

```csharp
using System.Xml.Schema;

System.Console.WriteLine(typeof(XmlSchemaSet).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Xml.Schema;
using System;

var schemas = new XmlSchemaSet();
Console.WriteLine(schemas.Count);
```

## Argomenti correlati

- [Microsoft Learn · System.Xml.Schema](https://learn.microsoft.com/dotnet/api/system.xml.schema?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
