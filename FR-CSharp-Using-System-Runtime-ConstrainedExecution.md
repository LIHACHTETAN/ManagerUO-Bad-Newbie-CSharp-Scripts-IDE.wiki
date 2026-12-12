[Українська](CSharp-Using-System-Runtime-ConstrainedExecution) · [Русский](RU-CSharp-Using-System-Runtime-ConstrainedExecution) · [English](EN-CSharp-Using-System-Runtime-ConstrainedExecution) · [Deutsch](DE-CSharp-Using-System-Runtime-ConstrainedExecution) · [Français](FR-CSharp-Using-System-Runtime-ConstrainedExecution) · [Italiano](IT-CSharp-Using-System-Runtime-ConstrainedExecution) · [Español](ES-CSharp-Using-System-Runtime-ConstrainedExecution) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-ConstrainedExecution) · [日本語](JA-CSharp-Using-System-Runtime-ConstrainedExecution) · [한국어](KO-CSharp-Using-System-Runtime-ConstrainedExecution)

# `using System.Runtime.ConstrainedExecution;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Contient les anciens contrats de fiabilité et les marqueurs d’exécution contrainte.

Type représentatif `Cer`.

## Quand l’utiliser

Lors d’un portage de .NET Framework, examinez `Cer` et les anciennes annotations de fiabilité au regard des garanties de l’environnement cible.

## Disponibilité dans le moteur

- Directive explicite `using System.Runtime.ConstrainedExecution;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Exemple court · .cs

```csharp
using System.Runtime.ConstrainedExecution;

System.Console.WriteLine(typeof(Cer).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Runtime.ConstrainedExecution;
using System;

Console.WriteLine(Cer.Success);
```

## Rubriques associées

- [Microsoft Learn · System.Runtime.ConstrainedExecution](https://learn.microsoft.com/dotnet/api/system.runtime.constrainedexecution?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
