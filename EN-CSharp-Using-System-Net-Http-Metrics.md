[Українська](CSharp-Using-System-Net-Http-Metrics) · [Русский](RU-CSharp-Using-System-Net-Http-Metrics) · [English](EN-CSharp-Using-System-Net-Http-Metrics) · [Deutsch](DE-CSharp-Using-System-Net-Http-Metrics) · [Français](FR-CSharp-Using-System-Net-Http-Metrics) · [Italiano](IT-CSharp-Using-System-Net-Http-Metrics) · [Español](ES-CSharp-Using-System-Net-Http-Metrics) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Metrics) · [日本語](JA-CSharp-Using-System-Net-Http-Metrics) · [한국어](KO-CSharp-Using-System-Net-Http-Metrics)

# `using System.Net.Http.Metrics;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Attaches contextual tags to HTTP client metrics.

Representative type `HttpMetricsEnrichmentContext`.

## When to use it

Use `HttpMetricsEnrichmentContext` to add a low-cardinality label, such as the application feature name, to an HTTP request's metrics.

## Availability in the engine

- Explicit directive `using System.Net.Http.Metrics;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Net.Http.dll`

## Quick example · .cs

```csharp
using System.Net.Http.Metrics;

System.Console.WriteLine(typeof(HttpMetricsEnrichmentContext).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Net.Http.Metrics;
using System;

using var request = new System.Net.Http.HttpRequestMessage();
HttpMetricsEnrichmentContext.AddCallback(request, context => context.AddCustomTag("feature", "example"));
Console.WriteLine("metric callback registered");
```

## Related topics

- [Microsoft Learn · System.Net.Http.Metrics](https://learn.microsoft.com/dotnet/api/system.net.http.metrics?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
