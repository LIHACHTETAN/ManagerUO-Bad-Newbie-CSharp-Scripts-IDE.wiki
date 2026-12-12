[Українська](CSharp-Using-Microsoft-Xna-Framework) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework) · [English](EN-CSharp-Using-Microsoft-Xna-Framework) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework)

# `using Microsoft.Xna.Framework;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Géométrie, couleurs et types mathématiques compatibles XNA dans FNA.

Type représentatif `Vector2`.

## Quand l’utiliser

Calculez une distance en deux dimensions avec Vector2 pour une carte ou une disposition.

## Disponibilité dans le moteur

- Directive explicite `using Microsoft.Xna.Framework;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `FNA.dll`

## Exemple court · .cs

```csharp
using Microsoft.Xna.Framework;

System.Console.WriteLine(typeof(Vector2).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using Microsoft.Xna.Framework;

Console.WriteLine(Vector2.Distance(new Vector2(0, 0), new Vector2(3, 4)));
```

## Rubriques associées

- [FNA](https://fna-xna.github.io/)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
