[Українська](CSharp-Using-System-Runtime-Intrinsics-Arm) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics-Arm) · [English](EN-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics-Arm) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics-Arm) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics-Arm) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics-Arm)

# `using System.Runtime.Intrinsics.Arm;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Expose les instructions vectorielles et processeur propres à ARM.

Type représentatif `AdvSimd`.

## Quand l’utiliser

Vérifiez `AdvSimd.IsSupported` avant le chemin SIMD ARM et gardez une solution portable pour les autres matériels.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Intrinsics.Arm;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

## Exemple court · .cs

```csharp
using System.Runtime.Intrinsics.Arm;

System.Console.WriteLine(typeof(AdvSimd).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Intrinsics.Arm;
using System;

Console.WriteLine(AdvSimd.IsSupported);
```

## Rubriques associées

- [Microsoft Learn · System.Runtime.Intrinsics.Arm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.arm?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
