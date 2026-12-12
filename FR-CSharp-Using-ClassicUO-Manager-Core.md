[Українська](CSharp-Using-ClassicUO-Manager-Core) · [Русский](RU-CSharp-Using-ClassicUO-Manager-Core) · [English](EN-CSharp-Using-ClassicUO-Manager-Core) · [Deutsch](DE-CSharp-Using-ClassicUO-Manager-Core) · [Français](FR-CSharp-Using-ClassicUO-Manager-Core) · [Italiano](IT-CSharp-Using-ClassicUO-Manager-Core) · [Español](ES-CSharp-Using-ClassicUO-Manager-Core) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Manager-Core) · [日本語](JA-CSharp-Using-ClassicUO-Manager-Core) · [한국어](KO-CSharp-Using-ClassicUO-Manager-Core)

# `using ClassicUO.Manager.Core;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Modèles et services de profil, de session et de diagnostic du gestionnaire.

Type représentatif `ManagerBuildInfo`.

## Quand l’utiliser

Lisez la version publiée de Manager dans un rapport d’intégration.

## Disponibilité dans le moteur

- Directive explicite `using ClassicUO.Manager.Core;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `ClassicUO.Manager.Core.dll`

## Exemple court · .cs

```csharp
using ClassicUO.Manager.Core;

System.Console.WriteLine(typeof(ManagerBuildInfo).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using ClassicUO.Manager.Core;

Console.WriteLine(ManagerBuildInfo.DisplayVersion);
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
