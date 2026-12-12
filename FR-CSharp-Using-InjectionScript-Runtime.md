[Українська](CSharp-Using-InjectionScript-Runtime) · [Русский](RU-CSharp-Using-InjectionScript-Runtime) · [English](EN-CSharp-Using-InjectionScript-Runtime) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime) · [Français](FR-CSharp-Using-InjectionScript-Runtime) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime) · [Español](ES-CSharp-Using-InjectionScript-Runtime) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime) · [日本語](JA-CSharp-Using-InjectionScript-Runtime) · [한국어](KO-CSharp-Using-InjectionScript-Runtime)

# `using InjectionScript.Runtime;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contient les contrats de compatibilité Injection pour les appels au jeu, l’état et le déplacement.

Type représentatif `FollowComparison`.

## Quand l’utiliser

Utilisez `FollowComparison` pour une condition d’arrêt de `Follow` qui compare la hauteur ou la distance à un seuil.

## Disponibilité dans le moteur

- Directive explicite `using InjectionScript.Runtime;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `InjectionScript.dll`

## Exemple court · .cs

```csharp
using InjectionScript.Runtime;

System.Console.WriteLine(typeof(FollowComparison).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using InjectionScript.Runtime;
using System;

Console.WriteLine(typeof(FollowComparison).GetEnumNames().Length);
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
