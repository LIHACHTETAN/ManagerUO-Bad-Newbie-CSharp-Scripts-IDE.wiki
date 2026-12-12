[Українська](CSharp-Using-System-ServiceModel-Syndication) · [Русский](RU-CSharp-Using-System-ServiceModel-Syndication) · [English](EN-CSharp-Using-System-ServiceModel-Syndication) · [Deutsch](DE-CSharp-Using-System-ServiceModel-Syndication) · [Français](FR-CSharp-Using-System-ServiceModel-Syndication) · [Italiano](IT-CSharp-Using-System-ServiceModel-Syndication) · [Español](ES-CSharp-Using-System-ServiceModel-Syndication) · [繁體中文](ZH-TW-CSharp-Using-System-ServiceModel-Syndication) · [日本語](JA-CSharp-Using-System-ServiceModel-Syndication) · [한국어](KO-CSharp-Using-System-ServiceModel-Syndication)

# `using System.ServiceModel.Syndication;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Représente les flux RSS et Atom ainsi que leurs éléments.

Type représentatif `SyndicationFeed`.

## Quand l’utiliser

Créez un `SyndicationFeed` pour publier des annonces ou mises à jour de version en RSS ou Atom.

## Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.ServiceModel.Syndication;`
- Assemblages `System.ServiceModel.Syndication.dll`
- L’assemblage transfère les types à une autre DLL `System.ServiceModel.Syndication.dll`

## Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.ServiceModel.Syndication;

System.Console.WriteLine(typeof(SyndicationFeed).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.ServiceModel.Syndication;
using System;

var feed = new SyndicationFeed("Updates", "Example feed", new Uri("https://example.invalid/"));
Console.WriteLine(feed.Title.Text);
```

## Rubriques associées

- [Microsoft Learn · System.ServiceModel.Syndication](https://learn.microsoft.com/dotnet/api/system.servicemodel.syndication?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
