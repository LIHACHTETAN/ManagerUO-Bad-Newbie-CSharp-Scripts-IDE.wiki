[Українська](CSharp-Using-StbRectPackSharp) · [Русский](RU-CSharp-Using-StbRectPackSharp) · [English](EN-CSharp-Using-StbRectPackSharp) · [Deutsch](DE-CSharp-Using-StbRectPackSharp) · [Français](FR-CSharp-Using-StbRectPackSharp) · [Italiano](IT-CSharp-Using-StbRectPackSharp) · [Español](ES-CSharp-Using-StbRectPackSharp) · [繁體中文](ZH-TW-CSharp-Using-StbRectPackSharp) · [日本語](JA-CSharp-Using-StbRectPackSharp) · [한국어](KO-CSharp-Using-StbRectPackSharp)

# `using StbRectPackSharp;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Fournit des composants d’agencement de rectangles pour les atlas de textures.

Type représentatif `Packer`.

## Quand l’utiliser

Utilisez `Packer` dans le rendu pour réserver des rectangles à plusieurs petits sprites dans un atlas de textures.

## Disponibilité dans le moteur

- Directive explicite `using StbRectPackSharp;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `ClassicUO.Utility.dll`

## Exemple court · .cs

```csharp
using StbRectPackSharp;

System.Console.WriteLine(typeof(Packer).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using StbRectPackSharp;
using System;

Console.WriteLine(typeof(Packer).Assembly.GetName().Name);
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
