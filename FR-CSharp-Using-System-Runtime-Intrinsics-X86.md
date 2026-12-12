[Українська](CSharp-Using-System-Runtime-Intrinsics-X86) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics-X86) · [English](EN-CSharp-Using-System-Runtime-Intrinsics-X86) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics-X86) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics-X86) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics-X86) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics-X86) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics-X86) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics-X86) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics-X86)

# `using System.Runtime.Intrinsics.X86;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Expose les instructions vectorielles et processeur pour x86 et x64.

Type représentatif `Avx2`.

## Quand l’utiliser

Utilisez `Avx2.IsSupported` pour sélectionner une boucle AVX2 mesurée et conservez sa variante portable.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Intrinsics.X86;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

## Exemple court · .cs

```csharp
using System.Runtime.Intrinsics.X86;

System.Console.WriteLine(typeof(Avx2).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Intrinsics.X86;
using System;

Console.WriteLine(Avx2.IsSupported);
```

## Rubriques associées

- [Microsoft Learn · System.Runtime.Intrinsics.X86](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.x86?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
