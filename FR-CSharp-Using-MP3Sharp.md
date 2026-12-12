[Українська](CSharp-Using-MP3Sharp) · [Русский](RU-CSharp-Using-MP3Sharp) · [English](EN-CSharp-Using-MP3Sharp) · [Deutsch](DE-CSharp-Using-MP3Sharp) · [Français](FR-CSharp-Using-MP3Sharp) · [Italiano](IT-CSharp-Using-MP3Sharp) · [Español](ES-CSharp-Using-MP3Sharp) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp) · [日本語](JA-CSharp-Using-MP3Sharp) · [한국어](KO-CSharp-Using-MP3Sharp)

# `using MP3Sharp;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Fournit un flux qui décode les trames MP3 en données PCM.

Type représentatif `MP3Stream`.

## Quand l’utiliser

Utilisez `MP3Stream` quand un composant audio doit lire, via `Stream`, des données PCM provenant de trames MP3 compressées.

## Disponibilité dans le moteur

- Directive explicite `using MP3Sharp;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `MP3Sharp.dll`

## Exemple court · .cs

```csharp
using MP3Sharp;

System.Console.WriteLine(typeof(MP3Stream).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using MP3Sharp;
using System;

Console.WriteLine(typeof(System.IO.Stream).IsAssignableFrom(typeof(MP3Stream)));
```

## Rubriques associées

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
