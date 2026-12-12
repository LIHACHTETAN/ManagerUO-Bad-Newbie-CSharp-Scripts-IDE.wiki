[Українська](CSharp-Using-System-Xml-Resolvers) · [Русский](RU-CSharp-Using-System-Xml-Resolvers) · [English](EN-CSharp-Using-System-Xml-Resolvers) · [Deutsch](DE-CSharp-Using-System-Xml-Resolvers) · [Français](FR-CSharp-Using-System-Xml-Resolvers) · [Italiano](IT-CSharp-Using-System-Xml-Resolvers) · [Español](ES-CSharp-Using-System-Xml-Resolvers) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Resolvers) · [日本語](JA-CSharp-Using-System-Xml-Resolvers) · [한국어](KO-CSharp-Using-System-Xml-Resolvers)

# `using System.Xml.Resolvers;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Löst XML-Entitäten aus vorab geladenen Daten für die gezielte Offlineverarbeitung auf.

Beispieltyp `XmlPreloadedResolver`.

## Wann verwenden

Lösen Sie bekannte XML-Ressourcen mit `XmlPreloadedResolver` aus lokalen, vorab geladenen Kopien auf, auch bei Offline-Verarbeitung.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Xml.Resolvers;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.Xml.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Xml.Resolvers;

System.Console.WriteLine(typeof(XmlPreloadedResolver).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Xml.Resolvers;
using System;

var resolver = new XmlPreloadedResolver(null, XmlKnownDtds.None);
Console.WriteLine(resolver.GetType().Name);
```

## Verwandte Themen

- [Microsoft Learn · System.Xml.Resolvers](https://learn.microsoft.com/dotnet/api/system.xml.resolvers?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
