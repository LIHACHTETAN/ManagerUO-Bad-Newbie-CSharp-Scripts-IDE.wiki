[Українська](CSharp-Using-InjectionScript-Runtime-State) · [Русский](RU-CSharp-Using-InjectionScript-Runtime-State) · [English](EN-CSharp-Using-InjectionScript-Runtime-State) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime-State) · [Français](FR-CSharp-Using-InjectionScript-Runtime-State) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime-State) · [Español](ES-CSharp-Using-InjectionScript-Runtime-State) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime-State) · [日本語](JA-CSharp-Using-InjectionScript-Runtime-State) · [한국어](KO-CSharp-Using-InjectionScript-Runtime-State)

# `using InjectionScript.Runtime.State;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contient l’état d’exécution des scripts, les listes nommées et les ensembles d’équipement enregistrés.

Type représentatif `InjectionRuntimeState`.

## Quand l’utiliser

Examinez `InjectionRuntimeState` dans les tests du moteur qui vérifient la durée de vie des listes nommées ou des ensembles d’équipement enregistrés.

## Disponibilité dans le moteur

- Directive explicite `using InjectionScript.Runtime.State;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `InjectionScript.dll`

## Exemple court · .cs

```csharp
using InjectionScript.Runtime.State;

System.Console.WriteLine(typeof(InjectionRuntimeState).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using InjectionScript.Runtime.State;
using System;

Console.WriteLine(typeof(InjectionRuntimeState).GetProperties().Length);
```

## Rubriques associées

- [UO API](FR-Runtime-API-Alphabetical-Index)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
