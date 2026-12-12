[Українська](CSharp-Using-MP3Sharp-Decoding) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding) · [English](EN-CSharp-Using-MP3Sharp-Decoding) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding) · [Français](FR-CSharp-Using-MP3Sharp-Decoding) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding) · [Español](ES-CSharp-Using-MP3Sharp-Decoding) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding)

# `using MP3Sharp.Decoding;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contient le lecteur de flux binaire MP3, le décodeur et les métadonnées des trames.

Type représentatif `Decoder`.

## Quand l’utiliser

Testez `Decoder` sur une trame MP3 connue pour isoler un problème de lecture ou de décodage.

## Disponibilité dans le moteur

- Directive explicite `using MP3Sharp.Decoding;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `MP3Sharp.dll`

## Exemple court · .cs

```csharp
using MP3Sharp.Decoding;

System.Console.WriteLine(typeof(Decoder).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using MP3Sharp.Decoding;
using System;

Console.WriteLine(typeof(Decoder).GetConstructors().Length);
```

## Rubriques associées

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
