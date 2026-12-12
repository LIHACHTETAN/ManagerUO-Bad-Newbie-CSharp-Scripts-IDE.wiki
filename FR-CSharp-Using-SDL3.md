[Українська](CSharp-Using-SDL3) · [Русский](RU-CSharp-Using-SDL3) · [English](EN-CSharp-Using-SDL3) · [Deutsch](DE-CSharp-Using-SDL3) · [Français](FR-CSharp-Using-SDL3) · [Italiano](IT-CSharp-Using-SDL3) · [Español](ES-CSharp-Using-SDL3) · [繁體中文](ZH-TW-CSharp-Using-SDL3) · [日本語](JA-CSharp-Using-SDL3) · [한국어](KO-CSharp-Using-SDL3)

# `using SDL3;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Expose l’interface native de SDL 3 pour un composant pris en charge de rendu et de saisie.

Type représentatif `SDL`.

## Quand l’utiliser

Vérifiez la liaison `SDL` de SDL 3 pour valider la configuration du fournisseur du client et la compatibilité de sa bibliothèque native.

## Disponibilité dans le moteur

- Directive explicite `using SDL3;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `FNA.dll`

## Exemple court · .cs

```csharp
using SDL3;

System.Console.WriteLine(typeof(SDL).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using SDL3;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## Rubriques associées

- [FNA](https://fna-xna.github.io/)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
