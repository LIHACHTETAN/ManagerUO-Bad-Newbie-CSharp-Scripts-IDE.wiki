[Українська](CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [English](EN-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics-Wasm)

# `using System.Runtime.Intrinsics.Wasm;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Expose les instructions SIMD compactées pour les cibles WebAssembly.

Type représentatif `PackedSimd`.

## Quand l’utiliser

Vérifiez `PackedSimd.IsSupported` avant d’utiliser les vecteurs compactés dans une compilation WebAssembly.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Intrinsics.Wasm;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

## Exemple court · .cs

```csharp
using System.Runtime.Intrinsics.Wasm;

System.Console.WriteLine(typeof(PackedSimd).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Intrinsics.Wasm;
using System;

Console.WriteLine(PackedSimd.IsSupported);
```

## Rubriques associées

- [Microsoft Learn · System.Runtime.Intrinsics.Wasm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.wasm?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
