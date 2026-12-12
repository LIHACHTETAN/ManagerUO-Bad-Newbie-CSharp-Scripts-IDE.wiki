[Українська](CSharp-Using-ClassicUO-Renderer-Texmaps) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Texmaps) · [English](EN-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Texmaps) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Texmaps) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Texmaps) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Texmaps)

# `using ClassicUO.Renderer.Texmaps;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Textures de surface pour le rendu du terrain.

Type représentatif `Texmap`.

## Quand l’utiliser

Avant le dessin, vérifiez que l’atlas initialisé fournit une texture pour la tuile.

## Disponibilité dans le moteur

- Directive explicite `using ClassicUO.Renderer.Texmaps;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `ClassicUO.Renderer.dll`

## Exemple court · .cs

```csharp
using ClassicUO.Renderer.Texmaps;

System.Console.WriteLine(typeof(Texmap).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using ClassicUO.Renderer.Texmaps;

static bool HasTerrain(Texmap? atlas, uint id) =>
    atlas is not null && atlas.GetTexmap(id).Texture is not null;

Console.WriteLine(HasTerrain(null, 42));
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
