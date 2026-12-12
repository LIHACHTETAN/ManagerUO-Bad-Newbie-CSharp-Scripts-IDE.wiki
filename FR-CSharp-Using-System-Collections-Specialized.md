[Українська](CSharp-Using-System-Collections-Specialized) · [Русский](RU-CSharp-Using-System-Collections-Specialized) · [English](EN-CSharp-Using-System-Collections-Specialized) · [Deutsch](DE-CSharp-Using-System-Collections-Specialized) · [Français](FR-CSharp-Using-System-Collections-Specialized) · [Italiano](IT-CSharp-Using-System-Collections-Specialized) · [Español](ES-CSharp-Using-System-Collections-Specialized) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Specialized) · [日本語](JA-CSharp-Using-System-Collections-Specialized) · [한국어](KO-CSharp-Using-System-Collections-Specialized)

# `using System.Collections.Specialized;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Listes spécialisées et collections clé-valeur.

Type représentatif `NameValueCollection`.

## Quand l’utiliser

Lisez plusieurs valeurs d’une même clé héritée avec NameValueCollection.

## Disponibilité dans le moteur

- Directive explicite `using System.Collections.Specialized;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`
- L’assemblage transfère les types à une autre DLL `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`

## Exemple court · .cs

```csharp
using System.Collections.Specialized;

System.Console.WriteLine(typeof(NameValueCollection).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Collections.Specialized;

var options = new NameValueCollection();
options.Add("filter", "ore");
options.Add("filter", "wood");
Console.WriteLine(string.Join(", ", options.GetValues("filter")!));
```

## Rubriques associées

- [Microsoft Learn · System.Collections.Specialized](https://learn.microsoft.com/dotnet/api/system.collections.specialized?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.specialized?view=net-10.0`
