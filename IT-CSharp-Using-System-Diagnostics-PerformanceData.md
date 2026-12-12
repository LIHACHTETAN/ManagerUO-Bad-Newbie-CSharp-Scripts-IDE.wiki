[Українська](CSharp-Using-System-Diagnostics-PerformanceData) · [Русский](RU-CSharp-Using-System-Diagnostics-PerformanceData) · [English](EN-CSharp-Using-System-Diagnostics-PerformanceData) · [Deutsch](DE-CSharp-Using-System-Diagnostics-PerformanceData) · [Français](FR-CSharp-Using-System-Diagnostics-PerformanceData) · [Italiano](IT-CSharp-Using-System-Diagnostics-PerformanceData) · [Español](ES-CSharp-Using-System-Diagnostics-PerformanceData) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-PerformanceData) · [日本語](JA-CSharp-Using-System-Diagnostics-PerformanceData) · [한국어](KO-CSharp-Using-System-Diagnostics-PerformanceData)

# `using System.Diagnostics.PerformanceData;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Definizioni e tipi per i contatori di prestazioni di Windows.

Tipo rappresentativo `CounterSetInstanceType`.

## Quando usarlo

Scegli il modello delle istanze di un provider di contatori. L’esempio usa i metadati.

## Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Diagnostics.PerformanceData;`
- Assembly `System.Diagnostics.PerformanceCounter.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Diagnostics.PerformanceCounter.dll`

## Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Diagnostics.PerformanceData;

System.Console.WriteLine(typeof(CounterSetInstanceType).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Diagnostics.PerformanceData;

Console.WriteLine(string.Join(", ", Enum.GetNames<CounterSetInstanceType>()));
```

## Argomenti correlati

- [Microsoft Learn · System.Diagnostics.PerformanceData](https://learn.microsoft.com/dotnet/api/system.diagnostics.performancedata?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.performancedata?view=dotnet-plat-ext-10.0`
