[Українська](CSharp-Using-ClassicUO-Renderer-Batching) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Batching) · [English](EN-CSharp-Using-ClassicUO-Renderer-Batching) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Batching) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Batching) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Batching) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Batching) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Batching) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Batching) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Batching)

# `using ClassicUO.Renderer.Batching;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Commandes graphiques regroupées en lots.

Type représentatif `BatchCommand`.

## Quand l’utiliser

Vérifiez la taille d’une commande lors de l’analyse d’un lot graphique.

## Disponibilité dans le moteur

- Directive explicite `using ClassicUO.Renderer.Batching;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `ClassicUO.Renderer.dll`

## Exemple court · .cs

```csharp
using ClassicUO.Renderer.Batching;

System.Console.WriteLine(typeof(BatchCommand).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using ClassicUO.Renderer.Batching;

Console.WriteLine($"One batch command: {BatchCommand.SIZE} bytes");
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
