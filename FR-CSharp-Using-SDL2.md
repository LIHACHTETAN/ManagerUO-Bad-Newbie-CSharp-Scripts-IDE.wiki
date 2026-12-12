[Українська](CSharp-Using-SDL2) · [Русский](RU-CSharp-Using-SDL2) · [English](EN-CSharp-Using-SDL2) · [Deutsch](DE-CSharp-Using-SDL2) · [Français](FR-CSharp-Using-SDL2) · [Italiano](IT-CSharp-Using-SDL2) · [Español](ES-CSharp-Using-SDL2) · [繁體中文](ZH-TW-CSharp-Using-SDL2) · [日本語](JA-CSharp-Using-SDL2) · [한국어](KO-CSharp-Using-SDL2)

# `using SDL2;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Expose l’interface native de SDL 2 utilisée par le composant de rendu et de saisie.

Type représentatif `SDL`.

## Quand l’utiliser

Vérifiez la liaison `SDL` de SDL 2 pour identifier, dans un test graphique, le fournisseur natif des fenêtres et des entrées.

## Disponibilité dans le moteur

- Directive explicite `using SDL2;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `FNA.dll`

## Exemple court · .cs

```csharp
using SDL2;

System.Console.WriteLine(typeof(SDL).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using SDL2;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## Rubriques associées

- [FNA](https://fna-xna.github.io/)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
