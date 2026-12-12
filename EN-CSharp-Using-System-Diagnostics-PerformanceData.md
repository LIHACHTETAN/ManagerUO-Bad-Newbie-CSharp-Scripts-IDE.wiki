[Українська](CSharp-Using-System-Diagnostics-PerformanceData) · [Русский](RU-CSharp-Using-System-Diagnostics-PerformanceData) · [English](EN-CSharp-Using-System-Diagnostics-PerformanceData) · [Deutsch](DE-CSharp-Using-System-Diagnostics-PerformanceData) · [Français](FR-CSharp-Using-System-Diagnostics-PerformanceData) · [Italiano](IT-CSharp-Using-System-Diagnostics-PerformanceData) · [Español](ES-CSharp-Using-System-Diagnostics-PerformanceData) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-PerformanceData) · [日本語](JA-CSharp-Using-System-Diagnostics-PerformanceData) · [한국어](KO-CSharp-Using-System-Diagnostics-PerformanceData)

# `using System.Diagnostics.PerformanceData;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Windows performance counter set definitions and data types.

Representative type `CounterSetInstanceType`.

## When to use it

Choose the instance model for a provider that publishes Windows performance counters. The sample uses metadata only.

## Availability in the engine

- Additional assembly reference required `using System.Diagnostics.PerformanceData;`
- Assemblies `System.Diagnostics.PerformanceCounter.dll`
- Assembly forwards types to another DLL `System.Diagnostics.PerformanceCounter.dll`

## Quick example · .cs

An example for an external assembly requires the additional dependency in the bundled configuration.

```csharp
using System.Diagnostics.PerformanceData;

System.Console.WriteLine(typeof(CounterSetInstanceType).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Diagnostics.PerformanceData;

Console.WriteLine(string.Join(", ", Enum.GetNames<CounterSetInstanceType>()));
```

## Related topics

- [Microsoft Learn · System.Diagnostics.PerformanceData](https://learn.microsoft.com/dotnet/api/system.diagnostics.performancedata?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.performancedata?view=dotnet-plat-ext-10.0`
