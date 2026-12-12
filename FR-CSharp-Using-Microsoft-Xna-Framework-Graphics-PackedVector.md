[Українська](CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Graphics-PackedVector)

# `using Microsoft.Xna.Framework.Graphics.PackedVector;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Formes compactes pour les composantes de sommets et de pixels.

Type représentatif `HalfVector2`.

## Quand l’utiliser

Stockez deux valeurs flottantes en demi-précision dans une ressource puis décompressez-les pour les vérifier.

## Disponibilité dans le moteur

- Directive explicite `using Microsoft.Xna.Framework.Graphics.PackedVector;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `FNA.dll`

## Exemple court · .cs

```csharp
using Microsoft.Xna.Framework.Graphics.PackedVector;

System.Console.WriteLine(typeof(HalfVector2).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics.PackedVector;

var packed = new HalfVector2(0.5f, 1f);
Console.WriteLine(packed.ToVector2().X);
```

## Rubriques associées

- [FNA](https://fna-xna.github.io/)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
