[Українська](CSharp-Using-System-Buffers) · [Русский](RU-CSharp-Using-System-Buffers) · [English](EN-CSharp-Using-System-Buffers) · [Deutsch](DE-CSharp-Using-System-Buffers) · [Français](FR-CSharp-Using-System-Buffers) · [Italiano](IT-CSharp-Using-System-Buffers) · [Español](ES-CSharp-Using-System-Buffers) · [繁體中文](ZH-TW-CSharp-Using-System-Buffers) · [日本語](JA-CSharp-Using-System-Buffers) · [한국어](KO-CSharp-Using-System-Buffers)

# `using System.Buffers;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Pools de tampons et abstractions de mémoire.

Type représentatif `ArrayPool<T>`.

## Quand l’utiliser

Louez un tableau temporaire et rendez-le dans le bloc finally.

## Disponibilité dans le moteur

- Directive explicite `using System.Buffers;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Memory.dll`, `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Exemple court · .cs

```csharp
using System.Buffers;

System.Console.WriteLine(typeof(ArrayPool<int>).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Buffers;

byte[] buffer = ArrayPool<byte>.Shared.Rent(16);
try { buffer[0] = 42; Console.WriteLine(buffer[0]); }
finally { ArrayPool<byte>.Shared.Return(buffer); }
```

## Rubriques associées

- [Microsoft Learn · System.Buffers](https://learn.microsoft.com/dotnet/api/system.buffers?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers?view=net-10.0`
