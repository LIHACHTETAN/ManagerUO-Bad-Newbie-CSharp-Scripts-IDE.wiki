[Українська](CSharp-Using-System-Dynamic) · [Русский](RU-CSharp-Using-System-Dynamic) · [English](EN-CSharp-Using-System-Dynamic) · [Deutsch](DE-CSharp-Using-System-Dynamic) · [Français](FR-CSharp-Using-System-Dynamic) · [Italiano](IT-CSharp-Using-System-Dynamic) · [Español](ES-CSharp-Using-System-Dynamic) · [繁體中文](ZH-TW-CSharp-Using-System-Dynamic) · [日本語](JA-CSharp-Using-System-Dynamic) · [한국어](KO-CSharp-Using-System-Dynamic)

# `using System.Dynamic;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Abstractions de liaison dynamique et structures d’objet extensibles.

Type représentatif `ExpandoObject`.

## Quand l’utiliser

Créez un objet temporaire dont un adaptateur de compatibilité renseigne les membres à l’exécution.

## Disponibilité dans le moteur

- Directive explicite `using System.Dynamic;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Linq.Expressions.dll`
- L’assemblage transfère les types à une autre DLL `System.Linq.Expressions.dll`

## Exemple court · .cs

```csharp
using System.Dynamic;

System.Console.WriteLine(typeof(ExpandoObject).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Dynamic;

dynamic row = new ExpandoObject();
row.Quantity = 42;
Console.WriteLine(row.Quantity);
```

## Rubriques associées

- [Microsoft Learn · System.Dynamic](https://learn.microsoft.com/dotnet/api/system.dynamic?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.dynamic?view=net-10.0`
