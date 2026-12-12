[Українська](CSharp-Using-ClassicUO-Renderer-Arts) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Arts) · [English](EN-CSharp-Using-ClassicUO-Renderer-Arts) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Arts) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Arts) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Arts) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Arts) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Arts) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Arts) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Arts)

# `using ClassicUO.Renderer.Arts;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Graphismes des objets du monde et du terrain pour le rendu.

Type représentatif `Art`.

## Quand l’utiliser

Interrogez un atlas déjà initialisé pour obtenir le sprite d’un objet. L’exemple hors ligne passe null.

## Disponibilité dans le moteur

- Directive explicite `using ClassicUO.Renderer.Arts;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `ClassicUO.Renderer.dll`

## Exemple court · .cs

```csharp
using ClassicUO.Renderer.Arts;

System.Console.WriteLine(typeof(Art).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using ClassicUO.Renderer.Arts;

static bool HasArt(Art? atlas, uint id) =>
    atlas is not null && atlas.GetArt(id).Texture is not null;

Console.WriteLine(HasArt(null, 42));
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
