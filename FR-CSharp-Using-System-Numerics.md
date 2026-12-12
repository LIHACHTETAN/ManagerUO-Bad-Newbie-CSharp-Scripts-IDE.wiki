[Українська](CSharp-Using-System-Numerics) · [Русский](RU-CSharp-Using-System-Numerics) · [English](EN-CSharp-Using-System-Numerics) · [Deutsch](DE-CSharp-Using-System-Numerics) · [Français](FR-CSharp-Using-System-Numerics) · [Italiano](IT-CSharp-Using-System-Numerics) · [Español](ES-CSharp-Using-System-Numerics) · [繁體中文](ZH-TW-CSharp-Using-System-Numerics) · [日本語](JA-CSharp-Using-System-Numerics) · [한국어](KO-CSharp-Using-System-Numerics)

# `using System.Numerics;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Fournit des entiers de taille arbitraire, des nombres complexes et des vecteurs numériques.

Type représentatif `BigInteger`.

## Quand l’utiliser

Utilisez `BigInteger` au-delà de la capacité de `long` et vérifiez la plage avant de revenir à un entier de taille fixe.

## Disponibilité dans le moteur

- Directive explicite `using System.Numerics;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`
- L’assemblage transfère les types à une autre DLL `System.Numerics.Vectors.dll`, `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`, `System.Runtime.dll`

## Exemple court · .cs

```csharp
using System.Numerics;

System.Console.WriteLine(typeof(BigInteger).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Numerics;
using System;

BigInteger total = BigInteger.Pow(2, 80);
Console.WriteLine(total > long.MaxValue);
```

## Rubriques associées

- [Microsoft Learn · System.Numerics](https://learn.microsoft.com/dotnet/api/system.numerics?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
