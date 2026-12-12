[Українська](CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [English](EN-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Français](FR-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Español](ES-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic-CompilerServices)

# `using Microsoft.VisualBasic.CompilerServices;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Fonctions d’exécution qui appliquent les règles du compilateur Visual Basic.

Type représentatif `Conversions`.

## Quand l’utiliser

Utilisez-les dans un adaptateur qui reproduit une ancienne règle de conversion Visual Basic.

## Disponibilité dans le moteur

- Directive explicite `using Microsoft.VisualBasic.CompilerServices;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `Microsoft.VisualBasic.Core.dll`
- L’assemblage transfère les types à une autre DLL `Microsoft.VisualBasic.Core.dll`

## Exemple court · .cs

```csharp
using Microsoft.VisualBasic.CompilerServices;

System.Console.WriteLine(typeof(Conversions).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using Microsoft.VisualBasic.CompilerServices;

int count = Conversions.ToInteger("42");
Console.WriteLine(count + 1);
```

## Rubriques associées

- [Microsoft Learn · Microsoft.VisualBasic.CompilerServices](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0`
