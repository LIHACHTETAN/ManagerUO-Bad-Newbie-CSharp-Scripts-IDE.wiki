[Українська](CSharp-Using-ClassicUO-IO-Audio) · [Русский](RU-CSharp-Using-ClassicUO-IO-Audio) · [English](EN-CSharp-Using-ClassicUO-IO-Audio) · [Deutsch](DE-CSharp-Using-ClassicUO-IO-Audio) · [Français](FR-CSharp-Using-ClassicUO-IO-Audio) · [Italiano](IT-CSharp-Using-ClassicUO-IO-Audio) · [Español](ES-CSharp-Using-ClassicUO-IO-Audio) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-IO-Audio) · [日本語](JA-CSharp-Using-ClassicUO-IO-Audio) · [한국어](KO-CSharp-Using-ClassicUO-IO-Audio)

# `using ClassicUO.IO.Audio;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Types des sources de son et de musique du client.

Type représentatif `UOSound`.

## Quand l’utiliser

Repérez UOSound dans un registre local des ressources.

## Disponibilité dans le moteur

- Directive explicite `using ClassicUO.IO.Audio;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `ClassicUO.IO.dll`

## Exemple court · .cs

```csharp
using ClassicUO.IO.Audio;

System.Console.WriteLine(typeof(UOSound).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using ClassicUO.IO.Audio;

Type assetType = typeof(UOSound);
Console.WriteLine(assetType.IsSubclassOf(typeof(Sound)));
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
