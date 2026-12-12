[Українська](CSharp-Using-System-Xml-XPath) · [Русский](RU-CSharp-Using-System-Xml-XPath) · [English](EN-CSharp-Using-System-Xml-XPath) · [Deutsch](DE-CSharp-Using-System-Xml-XPath) · [Français](FR-CSharp-Using-System-Xml-XPath) · [Italiano](IT-CSharp-Using-System-Xml-XPath) · [Español](ES-CSharp-Using-System-Xml-XPath) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-XPath) · [日本語](JA-CSharp-Using-System-Xml-XPath) · [한국어](KO-CSharp-Using-System-Xml-XPath)

# `using System.Xml.XPath;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Évalue des expressions de chemin sur du XML et fournit des navigateurs.

Type représentatif `XPathDocument`.

## Quand l’utiliser

Utilisez `XPathDocument` et `CreateNavigator` pour appliquer la même requête XPath à des documents de structure similaire.

## Disponibilité dans le moteur

- Directive explicite `using System.Xml.XPath;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.XPath.XDocument.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XPath.XDocument.dll`, `System.Xml.XPath.dll`

## Exemple court · .cs

```csharp
using System.Xml.XPath;

System.Console.WriteLine(typeof(XPathDocument).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Xml.XPath;
using System;

var doc = new XPathDocument(new System.IO.StringReader("<x><n>42</n></x>"));
Console.WriteLine(doc.CreateNavigator().Evaluate("string(/x/n)"));
```

## Rubriques associées

- [Microsoft Learn · System.Xml.XPath](https://learn.microsoft.com/dotnet/api/system.xml.xpath?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
