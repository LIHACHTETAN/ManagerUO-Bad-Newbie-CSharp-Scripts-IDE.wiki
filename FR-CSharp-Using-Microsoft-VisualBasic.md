[Українська](CSharp-Using-Microsoft-VisualBasic) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic) · [English](EN-CSharp-Using-Microsoft-VisualBasic) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic) · [Français](FR-CSharp-Using-Microsoft-VisualBasic) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic) · [Español](ES-CSharp-Using-Microsoft-VisualBasic) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic)

# `using Microsoft.VisualBasic;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Fonctions de chaîne et de conversion partagées avec Visual Basic.

Type représentatif `Strings`.

## Quand l’utiliser

Reproduisez le comportement d’une routine VB portée qui extrait les derniers caractères d’un identifiant.

## Disponibilité dans le moteur

- Directive explicite `using Microsoft.VisualBasic;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `Microsoft.VisualBasic.Core.dll`
- L’assemblage transfère les types à une autre DLL `Microsoft.VisualBasic.Core.dll`, `System.CodeDom.dll`

## Exemple court · .cs

```csharp
using Microsoft.VisualBasic;

System.Console.WriteLine(typeof(Strings).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using Microsoft.VisualBasic;

Console.WriteLine(Strings.Right("ore-0042", 4));
```

## Rubriques associées

- [Microsoft Learn · Microsoft.VisualBasic](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic?view=net-10.0`
