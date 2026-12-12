[Українська](CSharp-Using-System-Runtime-Loader) · [Русский](RU-CSharp-Using-System-Runtime-Loader) · [English](EN-CSharp-Using-System-Runtime-Loader) · [Deutsch](DE-CSharp-Using-System-Runtime-Loader) · [Français](FR-CSharp-Using-System-Runtime-Loader) · [Italiano](IT-CSharp-Using-System-Runtime-Loader) · [Español](ES-CSharp-Using-System-Runtime-Loader) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Loader) · [日本語](JA-CSharp-Using-System-Runtime-Loader) · [한국어](KO-CSharp-Using-System-Runtime-Loader)

# `using System.Runtime.Loader;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Sépare les contextes de chargement d’assemblys et leurs règles de résolution.

Type représentatif `AssemblyLoadContext`.

## Quand l’utiliser

Utilisez `AssemblyLoadContext.GetLoadContext` pour identifier le contexte qui a chargé un assembly dans une application avec extensions.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.Loader;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`

## Exemple court · .cs

```csharp
using System.Runtime.Loader;

System.Console.WriteLine(typeof(AssemblyLoadContext).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.Loader;
using System;

var current = AssemblyLoadContext.GetLoadContext(typeof(object).Assembly);
Console.WriteLine(current?.Name);
```

## Rubriques associées

- [Microsoft Learn · System.Runtime.Loader](https://learn.microsoft.com/dotnet/api/system.runtime.loader?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
