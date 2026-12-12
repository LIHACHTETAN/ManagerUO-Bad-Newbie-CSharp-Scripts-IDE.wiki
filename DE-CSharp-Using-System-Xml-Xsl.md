[Українська](CSharp-Using-System-Xml-Xsl) · [Русский](RU-CSharp-Using-System-Xml-Xsl) · [English](EN-CSharp-Using-System-Xml-Xsl) · [Deutsch](DE-CSharp-Using-System-Xml-Xsl) · [Français](FR-CSharp-Using-System-Xml-Xsl) · [Italiano](IT-CSharp-Using-System-Xml-Xsl) · [Español](ES-CSharp-Using-System-Xml-Xsl) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Xsl) · [日本語](JA-CSharp-Using-System-Xml-Xsl) · [한국어](KO-CSharp-Using-System-Xml-Xsl)

# `using System.Xml.Xsl;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Konfiguriert XSLT-Argumente und führt Stylesheet-Transformationen aus.

Beispieltyp `XsltArgumentList`.

## Wann verwenden

Parametrisieren Sie eine wiederverwendbare XSLT-Transformation mit `XsltArgumentList`, etwa mit einer eigenen Elementgrenze pro Bericht.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Xml.Xsl;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.Xml.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Xml.Xsl;

System.Console.WriteLine(typeof(XsltArgumentList).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Xml.Xsl;
using System;

var arguments = new XsltArgumentList();
arguments.AddParam("limit", "", 5);
Console.WriteLine(arguments.GetParam("limit", ""));
```

## Verwandte Themen

- [Microsoft Learn · System.Xml.Xsl](https://learn.microsoft.com/dotnet/api/system.xml.xsl?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
