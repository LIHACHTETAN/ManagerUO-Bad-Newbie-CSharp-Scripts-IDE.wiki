[Українська](CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [English](EN-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Français](FR-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Español](ES-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-MultiMaps)

# `using ClassicUO.Renderer.MultiMaps;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Ressources graphiques pour l’affichage étendu de la carte.

Type représentatif `MultiMap`.

## Quand l’utiliser

Avec une carte et un périphérique initialisés, créez un aperçu et libérez sa texture ensuite.

## Disponibilité dans le moteur

- Directive explicite `using ClassicUO.Renderer.MultiMaps;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `ClassicUO.Renderer.dll`

## Exemple court · .cs

```csharp
using ClassicUO.Renderer.MultiMaps;

System.Console.WriteLine(typeof(MultiMap).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using ClassicUO.Renderer.MultiMaps;

static int PreviewWidth(MultiMap? atlas)
{
    if (atlas is null) return 0;
    var image = atlas.GetMap(0, 128, 128, 0, 0, 128, 128);
    using var texture = image.Texture;
    return texture?.Width ?? 0;
}

Console.WriteLine(PreviewWidth(null));
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
