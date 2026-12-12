[Українська](CSharp-Using-System-Diagnostics-Metrics) · [Русский](RU-CSharp-Using-System-Diagnostics-Metrics) · [English](EN-CSharp-Using-System-Diagnostics-Metrics) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Metrics) · [Français](FR-CSharp-Using-System-Diagnostics-Metrics) · [Italiano](IT-CSharp-Using-System-Diagnostics-Metrics) · [Español](ES-CSharp-Using-System-Diagnostics-Metrics) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Metrics) · [日本語](JA-CSharp-Using-System-Diagnostics-Metrics) · [한국어](KO-CSharp-Using-System-Diagnostics-Metrics)

# `using System.Diagnostics.Metrics;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contatori, istogrammi e strumenti per le metriche.

Tipo rappresentativo `Meter`.

## Quando usarlo

Segnala al collettore le righe di inventario elaborate.

## Disponibilità nel motore

- Direttiva esplicita `using System.Diagnostics.Metrics;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Diagnostics.DiagnosticSource.dll`

## Esempio breve · .cs

```csharp
using System.Diagnostics.Metrics;

System.Console.WriteLine(typeof(Meter).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Diagnostics.Metrics;

using var meter = new Meter("Example.Inventory", "1.0");
var counter = meter.CreateCounter<int>("inventory.checked");
counter.Add(1);
Console.WriteLine(counter.Name);
```

## Argomenti correlati

- [Microsoft Learn · System.Diagnostics.Metrics](https://learn.microsoft.com/dotnet/api/system.diagnostics.metrics?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.metrics?view=net-10.0`
