[Українська](CSharp-Using-System-Collections-Frozen) · [Русский](RU-CSharp-Using-System-Collections-Frozen) · [English](EN-CSharp-Using-System-Collections-Frozen) · [Deutsch](DE-CSharp-Using-System-Collections-Frozen) · [Français](FR-CSharp-Using-System-Collections-Frozen) · [Italiano](IT-CSharp-Using-System-Collections-Frozen) · [Español](ES-CSharp-Using-System-Collections-Frozen) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Frozen) · [日本語](JA-CSharp-Using-System-Collections-Frozen) · [한국어](KO-CSharp-Using-System-Collections-Frozen)

# `using System.Collections.Frozen;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Collections en lecture seule optimisées pour la recherche après construction.

Type représentatif `FrozenDictionary<TKey,TValue>`.

## Quand l’utiliser

Créez une fois un catalogue destiné à de nombreuses consultations.

## Disponibilité dans le moteur

- Directive explicite `using System.Collections.Frozen;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Collections.Immutable.dll`

## Exemple court · .cs

```csharp
using System.Collections.Frozen;

System.Console.WriteLine(typeof(FrozenDictionary<string,int>).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Collections.Frozen;
using System.Collections.Generic;

var items = new Dictionary<int, string> { [42] = "iron" }.ToFrozenDictionary();
Console.WriteLine(items[42]);
```

## Rubriques associées

- [Microsoft Learn · System.Collections.Frozen](https://learn.microsoft.com/dotnet/api/system.collections.frozen?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.frozen?view=net-10.0`
