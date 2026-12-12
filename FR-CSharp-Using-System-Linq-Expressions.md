[Українська](CSharp-Using-System-Linq-Expressions) · [Русский](RU-CSharp-Using-System-Linq-Expressions) · [English](EN-CSharp-Using-System-Linq-Expressions) · [Deutsch](DE-CSharp-Using-System-Linq-Expressions) · [Français](FR-CSharp-Using-System-Linq-Expressions) · [Italiano](IT-CSharp-Using-System-Linq-Expressions) · [Español](ES-CSharp-Using-System-Linq-Expressions) · [繁體中文](ZH-TW-CSharp-Using-System-Linq-Expressions) · [日本語](JA-CSharp-Using-System-Linq-Expressions) · [한국어](KO-CSharp-Using-System-Linq-Expressions)

# `using System.Linq.Expressions;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Construit des arbres d’expressions inspectables pour des requêtes ou des règles dynamiques.

Type représentatif `Expression`.

## Quand l’utiliser

Utilisez `Expression<Func<…>>` pour une condition que le générateur de requêtes doit inspecter ou que vous construisez avant de la compiler en délégué.

## Disponibilité dans le moteur

- Directive explicite `using System.Linq.Expressions;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Linq.Expressions.dll`
- L’assemblage transfère les types à une autre DLL `System.Linq.Expressions.dll`

## Exemple court · .cs

```csharp
using System.Linq.Expressions;

System.Console.WriteLine(typeof(Expression).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Linq.Expressions;
using System;

Expression<Func<int, bool>> isHealthy = hp => hp >= 40;
Console.WriteLine(isHealthy.Compile()(55));
```

## Rubriques associées

- [Microsoft Learn · System.Linq.Expressions](https://learn.microsoft.com/dotnet/api/system.linq.expressions?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
