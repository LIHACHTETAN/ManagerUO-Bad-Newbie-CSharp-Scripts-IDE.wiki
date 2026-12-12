[Українська](CSharp-Using-System-Runtime-Intrinsics) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics) · [English](EN-CSharp-Using-System-Runtime-Intrinsics) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics)

# `using System.Runtime.Intrinsics;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Crée des vecteurs de largeur fixe pour les opérations parallèles sur les données.

Type représentatif `Vector128`.

## Quand l’utiliser

Utilisez `Vector128` lorsqu’une boucle mesurée gagne à traiter plusieurs éléments de même largeur à la fois.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Intrinsics;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

## Exemple court · .cs

```csharp
using System.Runtime.Intrinsics;

System.Console.WriteLine(typeof(Vector128).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Intrinsics;
using System;

var vector = Vector128.Create(4);
Console.WriteLine(vector.GetElement(0));
```

## Rubriques associées

- [Microsoft Learn · System.Runtime.Intrinsics](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
