[Українська](CSharp-Using-System-Xml-Xsl) · [Русский](RU-CSharp-Using-System-Xml-Xsl) · [English](EN-CSharp-Using-System-Xml-Xsl) · [Deutsch](DE-CSharp-Using-System-Xml-Xsl) · [Français](FR-CSharp-Using-System-Xml-Xsl) · [Italiano](IT-CSharp-Using-System-Xml-Xsl) · [Español](ES-CSharp-Using-System-Xml-Xsl) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Xsl) · [日本語](JA-CSharp-Using-System-Xml-Xsl) · [한국어](KO-CSharp-Using-System-Xml-Xsl)

# `using System.Xml.Xsl;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Configure les arguments XSLT et exécute les transformations des feuilles de style.

Type représentatif `XsltArgumentList`.

## Quand l’utiliser

Paramétrez une transformation XSLT réutilisable avec `XsltArgumentList`, par exemple pour une limite d’éléments par rapport.

## Disponibilité dans le moteur

- Directive explicite `using System.Xml.Xsl;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.Xml.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## Exemple court · .cs

```csharp
using System.Xml.Xsl;

System.Console.WriteLine(typeof(XsltArgumentList).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Xml.Xsl;
using System;

var arguments = new XsltArgumentList();
arguments.AddParam("limit", "", 5);
Console.WriteLine(arguments.GetParam("limit", ""));
```

## Rubriques associées

- [Microsoft Learn · System.Xml.Xsl](https://learn.microsoft.com/dotnet/api/system.xml.xsl?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
