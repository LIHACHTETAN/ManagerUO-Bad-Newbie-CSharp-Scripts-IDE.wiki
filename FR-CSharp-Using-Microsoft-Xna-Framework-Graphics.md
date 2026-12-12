[Українська](CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Graphics)

# `using Microsoft.Xna.Framework.Graphics;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Périphériques graphiques, textures, effets, projection et dessin.

Type représentatif `Viewport`.

## Quand l’utiliser

Décrivez la zone visible d’une surcouche et calculez son rapport largeur-hauteur.

## Disponibilité dans le moteur

- Directive explicite `using Microsoft.Xna.Framework.Graphics;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `ClassicUO.Renderer.dll`, `FNA.dll`

## Exemple court · .cs

```csharp
using Microsoft.Xna.Framework.Graphics;

System.Console.WriteLine(typeof(Viewport).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics;

var viewport = new Viewport(0, 0, 1920, 1080);
Console.WriteLine(viewport.AspectRatio);
```

## Rubriques associées

- [FNA](https://fna-xna.github.io/)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
