[Українська](CSharp-Using-System-Diagnostics-Metrics) · [Русский](RU-CSharp-Using-System-Diagnostics-Metrics) · [English](EN-CSharp-Using-System-Diagnostics-Metrics) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Metrics) · [Français](FR-CSharp-Using-System-Diagnostics-Metrics) · [Italiano](IT-CSharp-Using-System-Diagnostics-Metrics) · [Español](ES-CSharp-Using-System-Diagnostics-Metrics) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Metrics) · [日本語](JA-CSharp-Using-System-Diagnostics-Metrics) · [한국어](KO-CSharp-Using-System-Diagnostics-Metrics)

# `using System.Diagnostics.Metrics;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Compteurs, histogrammes et instruments de mesure.

Type représentatif `Meter`.

## Quand l’utiliser

Signalez au collecteur les lignes d’inventaire traitées.

## Disponibilité dans le moteur

- Directive explicite `using System.Diagnostics.Metrics;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Diagnostics.DiagnosticSource.dll`

## Exemple court · .cs

```csharp
using System.Diagnostics.Metrics;

System.Console.WriteLine(typeof(Meter).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System;
using System.Diagnostics.Metrics;

using var meter = new Meter("Example.Inventory", "1.0");
var counter = meter.CreateCounter<int>("inventory.checked");
counter.Add(1);
Console.WriteLine(counter.Name);
```

## Rubriques associées

- [Microsoft Learn · System.Diagnostics.Metrics](https://learn.microsoft.com/dotnet/api/system.diagnostics.metrics?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.metrics?view=net-10.0`
