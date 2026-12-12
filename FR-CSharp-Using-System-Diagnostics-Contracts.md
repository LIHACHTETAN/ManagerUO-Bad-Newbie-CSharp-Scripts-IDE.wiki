[Українська](CSharp-Using-System-Diagnostics-Contracts) · [Русский](RU-CSharp-Using-System-Diagnostics-Contracts) · [English](EN-CSharp-Using-System-Diagnostics-Contracts) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Contracts) · [Français](FR-CSharp-Using-System-Diagnostics-Contracts) · [Italiano](IT-CSharp-Using-System-Diagnostics-Contracts) · [Español](ES-CSharp-Using-System-Diagnostics-Contracts) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Contracts) · [日本語](JA-CSharp-Using-System-Diagnostics-Contracts) · [한국어](KO-CSharp-Using-System-Diagnostics-Contracts)

# `using System.Diagnostics.Contracts;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Annotations historiques de Code Contracts et catégories d’erreurs.

Type représentatif `ContractFailureKind`.

## Quand l’utiliser

Interprétez les échecs de code existant qui utilise des préconditions, des postconditions ou des invariants.

## Disponibilité dans le moteur

- Directive explicite `using System.Diagnostics.Contracts;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Private.CoreLib.dll`
- L’assemblage transfère les types à une autre DLL `System.Diagnostics.Contracts.dll`, `System.Private.CoreLib.dll`

## Exemple court · .cs

```csharp
using System.Diagnostics.Contracts;

System.Console.WriteLine(typeof(ContractFailureKind).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Diagnostics.Contracts;

ContractFailureKind failure = ContractFailureKind.Precondition;
Console.WriteLine(failure);
```

## Rubriques associées

- [Microsoft Learn · System.Diagnostics.Contracts](https://learn.microsoft.com/dotnet/api/system.diagnostics.contracts?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.contracts?view=net-10.0`
