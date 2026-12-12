[Українська](CSharp-Using-MP3Sharp-IO) · [Русский](RU-CSharp-Using-MP3Sharp-IO) · [English](EN-CSharp-Using-MP3Sharp-IO) · [Deutsch](DE-CSharp-Using-MP3Sharp-IO) · [Français](FR-CSharp-Using-MP3Sharp-IO) · [Italiano](IT-CSharp-Using-MP3Sharp-IO) · [Español](ES-CSharp-Using-MP3Sharp-IO) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-IO) · [日本語](JA-CSharp-Using-MP3Sharp-IO) · [한국어](KO-CSharp-Using-MP3Sharp-IO)

# `using MP3Sharp.IO;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Fournit des utilitaires pour les données RIFF/WAV et la sortie audio mise en mémoire tampon.

Type représentatif `WaveFile`.

## Quand l’utiliser

Utilisez `WaveFile` pour enregistrer en RIFF/WAV la sortie PCM d’un test de décodeur afin de l’écouter ou de la comparer.

## Disponibilité dans le moteur

- Directive explicite `using MP3Sharp.IO;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `MP3Sharp.dll`

## Exemple court · .cs

```csharp
using MP3Sharp.IO;

System.Console.WriteLine(typeof(WaveFile).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using MP3Sharp.IO;
using System;

Console.WriteLine(typeof(WaveFile).BaseType?.Name);
```

## Rubriques associées

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
