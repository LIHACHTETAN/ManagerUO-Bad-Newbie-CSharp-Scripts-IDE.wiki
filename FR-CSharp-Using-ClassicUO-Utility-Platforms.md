[Українська](CSharp-Using-ClassicUO-Utility-Platforms) · [Русский](RU-CSharp-Using-ClassicUO-Utility-Platforms) · [English](EN-CSharp-Using-ClassicUO-Utility-Platforms) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility-Platforms) · [Français](FR-CSharp-Using-ClassicUO-Utility-Platforms) · [Italiano](IT-CSharp-Using-ClassicUO-Utility-Platforms) · [Español](ES-CSharp-Using-ClassicUO-Utility-Platforms) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility-Platforms) · [日本語](JA-CSharp-Using-ClassicUO-Utility-Platforms) · [한국어](KO-CSharp-Using-ClassicUO-Utility-Platforms)

# `using ClassicUO.Utility.Platforms;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Détection de la plateforme et fonctions liées au système du client.

Type représentatif `PlatformHelper`.

## Quand l’utiliser

Choisissez une fonction propre au système avec PlatformHelper.

## Disponibilité dans le moteur

- Directive explicite `using ClassicUO.Utility.Platforms;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `ClassicUO.Utility.dll`

## Exemple court · .cs

```csharp
using ClassicUO.Utility.Platforms;

System.Console.WriteLine(typeof(PlatformHelper).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using ClassicUO.Utility.Platforms;

Console.WriteLine(PlatformHelper.IsWindows ? "Windows" : "Other platform");
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
