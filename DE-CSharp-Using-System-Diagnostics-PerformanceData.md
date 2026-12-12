[Українська](CSharp-Using-System-Diagnostics-PerformanceData) · [Русский](RU-CSharp-Using-System-Diagnostics-PerformanceData) · [English](EN-CSharp-Using-System-Diagnostics-PerformanceData) · [Deutsch](DE-CSharp-Using-System-Diagnostics-PerformanceData) · [Français](FR-CSharp-Using-System-Diagnostics-PerformanceData) · [Italiano](IT-CSharp-Using-System-Diagnostics-PerformanceData) · [Español](ES-CSharp-Using-System-Diagnostics-PerformanceData) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-PerformanceData) · [日本語](JA-CSharp-Using-System-Diagnostics-PerformanceData) · [한국어](KO-CSharp-Using-System-Diagnostics-PerformanceData)

# `using System.Diagnostics.PerformanceData;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Definitionen und Datentypen für Windows-Leistungsindikatoren.

Beispieltyp `CounterSetInstanceType`.

## Wann verwenden

Wähle das Instanzmodell eines Leistungsindikator-Providers. Das Beispiel betrachtet Metadaten.

## Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Diagnostics.PerformanceData;`
- Assemblys `System.Diagnostics.PerformanceCounter.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Diagnostics.PerformanceCounter.dll`

## Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Diagnostics.PerformanceData;

System.Console.WriteLine(typeof(CounterSetInstanceType).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Diagnostics.PerformanceData;

Console.WriteLine(string.Join(", ", Enum.GetNames<CounterSetInstanceType>()));
```

## Verwandte Themen

- [Microsoft Learn · System.Diagnostics.PerformanceData](https://learn.microsoft.com/dotnet/api/system.diagnostics.performancedata?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.performancedata?view=dotnet-plat-ext-10.0`
