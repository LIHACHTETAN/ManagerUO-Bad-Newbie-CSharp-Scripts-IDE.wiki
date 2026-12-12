[Українська](CSharp-Using-System-Diagnostics-PerformanceData) · [Русский](RU-CSharp-Using-System-Diagnostics-PerformanceData) · [English](EN-CSharp-Using-System-Diagnostics-PerformanceData) · [Deutsch](DE-CSharp-Using-System-Diagnostics-PerformanceData) · [Français](FR-CSharp-Using-System-Diagnostics-PerformanceData) · [Italiano](IT-CSharp-Using-System-Diagnostics-PerformanceData) · [Español](ES-CSharp-Using-System-Diagnostics-PerformanceData) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-PerformanceData) · [日本語](JA-CSharp-Using-System-Diagnostics-PerformanceData) · [한국어](KO-CSharp-Using-System-Diagnostics-PerformanceData)

# `using System.Diagnostics.PerformanceData;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Définitions et types des compteurs de performances Windows.

Type représentatif `CounterSetInstanceType`.

## Quand l’utiliser

Choisissez le modèle d’instances d’un fournisseur de compteurs. L’exemple porte sur les métadonnées.

## Disponibilité dans le moteur

- Référence d’assemblage supplémentaire requise `using System.Diagnostics.PerformanceData;`
- Assemblages `System.Diagnostics.PerformanceCounter.dll`
- L’assemblage transfère les types à une autre DLL `System.Diagnostics.PerformanceCounter.dll`

## Exemple court · .cs

Les exemples avec un assemblage externe nécessitent une dépendance supplémentaire dans la distribution.

```csharp
using System.Diagnostics.PerformanceData;

System.Console.WriteLine(typeof(CounterSetInstanceType).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Diagnostics.PerformanceData;

Console.WriteLine(string.Join(", ", Enum.GetNames<CounterSetInstanceType>()));
```

## Rubriques associées

- [Microsoft Learn · System.Diagnostics.PerformanceData](https://learn.microsoft.com/dotnet/api/system.diagnostics.performancedata?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.performancedata?view=dotnet-plat-ext-10.0`
