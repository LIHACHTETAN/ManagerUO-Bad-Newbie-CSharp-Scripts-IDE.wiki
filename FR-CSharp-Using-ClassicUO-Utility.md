[Українська](CSharp-Using-ClassicUO-Utility) · [Русский](RU-CSharp-Using-ClassicUO-Utility) · [English](EN-CSharp-Using-ClassicUO-Utility) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility) · [Français](FR-CSharp-Using-ClassicUO-Utility) · [Italiano](IT-CSharp-Using-ClassicUO-Utility) · [Español](ES-CSharp-Using-ClassicUO-Utility) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility) · [日本語](JA-CSharp-Using-ClassicUO-Utility) · [한국어](KO-CSharp-Using-ClassicUO-Utility)

# `using ClassicUO.Utility;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Fonctions communes de version, de texte, de couleur et de mémoire.

Type représentatif `ClientVersion`.

## Quand l’utiliser

Vérifiez les identifiants de version lorsqu’un outil traite plusieurs formats de client.

## Disponibilité dans le moteur

- Directive explicite `using ClassicUO.Utility;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `ClassicUO.Utility.dll`

## Exemple court · .cs

```csharp
using ClassicUO.Utility;

System.Console.WriteLine(typeof(ClientVersion).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using ClassicUO.Utility;

Console.WriteLine(Enum.GetNames<ClientVersion>().Length);
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
