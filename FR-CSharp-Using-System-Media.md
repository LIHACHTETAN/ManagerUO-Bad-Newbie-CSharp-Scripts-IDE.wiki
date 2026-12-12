[Українська](CSharp-Using-System-Media) · [Русский](RU-CSharp-Using-System-Media) · [English](EN-CSharp-Using-System-Media) · [Deutsch](DE-CSharp-Using-System-Media) · [Français](FR-CSharp-Using-System-Media) · [Italiano](IT-CSharp-Using-System-Media) · [Español](ES-CSharp-Using-System-Media) · [繁體中文](ZH-TW-CSharp-Using-System-Media) · [日本語](JA-CSharp-Using-System-Media) · [한국어](KO-CSharp-Using-System-Media)

# `using System.Media;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Lit les sons WAV et les sons système de Windows.

Type représentatif `SoundPlayer`.

## Quand l’utiliser

Définissez `SoundPlayer.SoundLocation` pour une courte notification WAV sous Windows que l’application déclenchera séparément.

## Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Media;`
- Assemblages `System.Windows.Extensions.dll`
- L’assemblage transfère les types à une autre DLL `System.Windows.Extensions.dll`

## Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Media;

System.Console.WriteLine(typeof(SoundPlayer).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Media;
using System;

using var player = new SoundPlayer("notice.wav");
Console.WriteLine(player.SoundLocation);
```

## Rubriques associées

- [Microsoft Learn · System.Media](https://learn.microsoft.com/dotnet/api/system.media?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
