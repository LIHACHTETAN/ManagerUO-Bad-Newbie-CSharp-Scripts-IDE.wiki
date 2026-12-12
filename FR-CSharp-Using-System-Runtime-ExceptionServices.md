[Українська](CSharp-Using-System-Runtime-ExceptionServices) · [Русский](RU-CSharp-Using-System-Runtime-ExceptionServices) · [English](EN-CSharp-Using-System-Runtime-ExceptionServices) · [Deutsch](DE-CSharp-Using-System-Runtime-ExceptionServices) · [Français](FR-CSharp-Using-System-Runtime-ExceptionServices) · [Italiano](IT-CSharp-Using-System-Runtime-ExceptionServices) · [Español](ES-CSharp-Using-System-Runtime-ExceptionServices) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-ExceptionServices) · [日本語](JA-CSharp-Using-System-Runtime-ExceptionServices) · [한국어](KO-CSharp-Using-System-Runtime-ExceptionServices)

# `using System.Runtime.ExceptionServices;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Transmet les informations d’une exception en conservant ses détails de propagation.

Type représentatif `ExceptionDispatchInfo`.

## Quand l’utiliser

Capturez une exception avec `ExceptionDispatchInfo.Capture` pour la relancer plus tard en préservant la pile d’origine.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.ExceptionServices;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Exemple court · .cs

```csharp
using System.Runtime.ExceptionServices;

System.Console.WriteLine(typeof(ExceptionDispatchInfo).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.ExceptionServices;
using System;

try { throw new InvalidOperationException("example"); }
catch (Exception error)
{
    var captured = ExceptionDispatchInfo.Capture(error);
    Console.WriteLine(captured.SourceException.Message);
}
```

## Rubriques associées

- [Microsoft Learn · System.Runtime.ExceptionServices](https://learn.microsoft.com/dotnet/api/system.runtime.exceptionservices?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
