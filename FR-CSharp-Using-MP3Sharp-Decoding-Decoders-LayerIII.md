[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII)

# `using MP3Sharp.Decoding.Decoders.LayerIII;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Définit les métadonnées des granules et des facteurs d’échelle de la couche MPEG III.

Type représentatif `GranuleInfo`.

## Quand l’utiliser

Utilisez `GranuleInfo` pour comparer les métadonnées de granule d’une trame et d’un canal lors du débogage de MPEG couche III.

## Disponibilité dans le moteur

- Directive explicite `using MP3Sharp.Decoding.Decoders.LayerIII;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `MP3Sharp.dll`

## Exemple court · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;

System.Console.WriteLine(typeof(GranuleInfo).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;
using System;

Console.WriteLine(typeof(GranuleInfo).GetFields().Length);
```

## Rubriques associées

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
