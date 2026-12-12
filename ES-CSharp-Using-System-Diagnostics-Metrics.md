[Українська](CSharp-Using-System-Diagnostics-Metrics) · [Русский](RU-CSharp-Using-System-Diagnostics-Metrics) · [English](EN-CSharp-Using-System-Diagnostics-Metrics) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Metrics) · [Français](FR-CSharp-Using-System-Diagnostics-Metrics) · [Italiano](IT-CSharp-Using-System-Diagnostics-Metrics) · [Español](ES-CSharp-Using-System-Diagnostics-Metrics) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Metrics) · [日本語](JA-CSharp-Using-System-Diagnostics-Metrics) · [한국어](KO-CSharp-Using-System-Diagnostics-Metrics)

# `using System.Diagnostics.Metrics;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contadores, histogramas e instrumentos de métricas.

Tipo representativo `Meter`.

## Cuándo usarlo

Informa al recolector de las filas de inventario procesadas.

## Disponibilidad en el motor

- Directiva explícita `using System.Diagnostics.Metrics;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Diagnostics.DiagnosticSource.dll`

## Ejemplo breve · .cs

```csharp
using System.Diagnostics.Metrics;

System.Console.WriteLine(typeof(Meter).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Diagnostics.Metrics;

using var meter = new Meter("Example.Inventory", "1.0");
var counter = meter.CreateCounter<int>("inventory.checked");
counter.Add(1);
Console.WriteLine(counter.Name);
```

## Temas relacionados

- [Microsoft Learn · System.Diagnostics.Metrics](https://learn.microsoft.com/dotnet/api/system.diagnostics.metrics?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.metrics?view=net-10.0`
