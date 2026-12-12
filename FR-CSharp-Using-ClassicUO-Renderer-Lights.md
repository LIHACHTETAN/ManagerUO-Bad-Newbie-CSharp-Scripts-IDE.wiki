[Українська](CSharp-Using-ClassicUO-Renderer-Lights) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Lights) · [English](EN-CSharp-Using-ClassicUO-Renderer-Lights) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Lights) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Lights) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Lights) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Lights) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Lights) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Lights) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Lights)

# `using ClassicUO.Renderer.Lights;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Textures d’éclairage de l’univers du jeu.

Type représentatif `Light`.

## Quand l’utiliser

Vérifiez la disponibilité d’un effet lumineux dans l’atlas initialisé avant le dessin.

## Disponibilité dans le moteur

- Directive explicite `using ClassicUO.Renderer.Lights;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `ClassicUO.Renderer.dll`

## Exemple court · .cs

```csharp
using ClassicUO.Renderer.Lights;

System.Console.WriteLine(typeof(Light).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using ClassicUO.Renderer.Lights;

static bool HasLightTexture(Light? atlas, uint id) =>
    atlas is not null && atlas.GetLight(id).Texture is not null;

Console.WriteLine(HasLightTexture(null, 42));
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
