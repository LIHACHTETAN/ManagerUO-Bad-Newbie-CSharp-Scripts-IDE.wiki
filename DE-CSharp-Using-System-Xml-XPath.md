[Українська](CSharp-Using-System-Xml-XPath) · [Русский](RU-CSharp-Using-System-Xml-XPath) · [English](EN-CSharp-Using-System-Xml-XPath) · [Deutsch](DE-CSharp-Using-System-Xml-XPath) · [Français](FR-CSharp-Using-System-Xml-XPath) · [Italiano](IT-CSharp-Using-System-Xml-XPath) · [Español](ES-CSharp-Using-System-Xml-XPath) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-XPath) · [日本語](JA-CSharp-Using-System-Xml-XPath) · [한국어](KO-CSharp-Using-System-Xml-XPath)

# `using System.Xml.XPath;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Wertet Pfadausdrücke für XML aus und stellt Navigatoren bereit.

Beispieltyp `XPathDocument`.

## Wann verwenden

Verwenden Sie `XPathDocument` und `CreateNavigator`, wenn dieselbe XPath-Abfrage auf ähnlich strukturierte Dokumente angewendet wird.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Xml.XPath;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.XPath.XDocument.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XPath.XDocument.dll`, `System.Xml.XPath.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Xml.XPath;

System.Console.WriteLine(typeof(XPathDocument).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Xml.XPath;
using System;

var doc = new XPathDocument(new System.IO.StringReader("<x><n>42</n></x>"));
Console.WriteLine(doc.CreateNavigator().Evaluate("string(/x/n)"));
```

## Verwandte Themen

- [Microsoft Learn · System.Xml.XPath](https://learn.microsoft.com/dotnet/api/system.xml.xpath?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
