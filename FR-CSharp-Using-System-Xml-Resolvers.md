[Українська](CSharp-Using-System-Xml-Resolvers) · [Русский](RU-CSharp-Using-System-Xml-Resolvers) · [English](EN-CSharp-Using-System-Xml-Resolvers) · [Deutsch](DE-CSharp-Using-System-Xml-Resolvers) · [Français](FR-CSharp-Using-System-Xml-Resolvers) · [Italiano](IT-CSharp-Using-System-Xml-Resolvers) · [Español](ES-CSharp-Using-System-Xml-Resolvers) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Resolvers) · [日本語](JA-CSharp-Using-System-Xml-Resolvers) · [한국어](KO-CSharp-Using-System-Xml-Resolvers)

# `using System.Xml.Resolvers;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Résout les entités XML à partir de données préchargées pour un traitement explicitement hors ligne.

Type représentatif `XmlPreloadedResolver`.

## Quand l’utiliser

Utilisez `XmlPreloadedResolver` pour résoudre des ressources XML connues depuis des copies préchargées, y compris hors ligne.

## Disponibilité dans le moteur

- Directive explicite `using System.Xml.Resolvers;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.Xml.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## Exemple court · .cs

```csharp
using System.Xml.Resolvers;

System.Console.WriteLine(typeof(XmlPreloadedResolver).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Xml.Resolvers;
using System;

var resolver = new XmlPreloadedResolver(null, XmlKnownDtds.None);
Console.WriteLine(resolver.GetType().Name);
```

## Rubriques associées

- [Microsoft Learn · System.Xml.Resolvers](https://learn.microsoft.com/dotnet/api/system.xml.resolvers?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
