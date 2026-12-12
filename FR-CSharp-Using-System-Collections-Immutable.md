[Українська](CSharp-Using-System-Collections-Immutable) · [Русский](RU-CSharp-Using-System-Collections-Immutable) · [English](EN-CSharp-Using-System-Collections-Immutable) · [Deutsch](DE-CSharp-Using-System-Collections-Immutable) · [Français](FR-CSharp-Using-System-Collections-Immutable) · [Italiano](IT-CSharp-Using-System-Collections-Immutable) · [Español](ES-CSharp-Using-System-Collections-Immutable) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Immutable) · [日本語](JA-CSharp-Using-System-Collections-Immutable) · [한국어](KO-CSharp-Using-System-Collections-Immutable)

# `using System.Collections.Immutable;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Collections immuables dont les modifications produisent une nouvelle version.

Type représentatif `ImmutableArray<T>`.

## Quand l’utiliser

Conservez l’ancien inventaire instantané pendant la préparation du suivant.

## Disponibilité dans le moteur

- Directive explicite `using System.Collections.Immutable;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Collections.Immutable.dll`

## Exemple court · .cs

```csharp
using System.Collections.Immutable;

System.Console.WriteLine(typeof(ImmutableArray<int>).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Collections.Immutable;

var before = ImmutableArray.Create(12, 18);
var after = before.Add(25);
Console.WriteLine($"{before.Length} -> {after.Length}");
```

## Rubriques associées

- [Microsoft Learn · System.Collections.Immutable](https://learn.microsoft.com/dotnet/api/system.collections.immutable?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable?view=net-10.0`
