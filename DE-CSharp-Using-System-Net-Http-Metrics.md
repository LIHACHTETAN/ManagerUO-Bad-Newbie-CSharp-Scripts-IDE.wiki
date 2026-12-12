[Українська](CSharp-Using-System-Net-Http-Metrics) · [Русский](RU-CSharp-Using-System-Net-Http-Metrics) · [English](EN-CSharp-Using-System-Net-Http-Metrics) · [Deutsch](DE-CSharp-Using-System-Net-Http-Metrics) · [Français](FR-CSharp-Using-System-Net-Http-Metrics) · [Italiano](IT-CSharp-Using-System-Net-Http-Metrics) · [Español](ES-CSharp-Using-System-Net-Http-Metrics) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Metrics) · [日本語](JA-CSharp-Using-System-Net-Http-Metrics) · [한국어](KO-CSharp-Using-System-Net-Http-Metrics)

# `using System.Net.Http.Metrics;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Fügt den Metriken von HTTP-Clients Kontexttags hinzu.

Beispieltyp `HttpMetricsEnrichmentContext`.

## Wann verwenden

Ergänzen Sie mit `HttpMetricsEnrichmentContext` die HTTP-Metriken um ein Merkmal mit wenigen möglichen Werten, etwa den Namen der Anwendungsfunktion.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Http.Metrics;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Http.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Net.Http.Metrics;

System.Console.WriteLine(typeof(HttpMetricsEnrichmentContext).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Http.Metrics;
using System;

using var request = new System.Net.Http.HttpRequestMessage();
HttpMetricsEnrichmentContext.AddCallback(request, context => context.AddCustomTag("feature", "example"));
Console.WriteLine("metric callback registered");
```

## Verwandte Themen

- [Microsoft Learn · System.Net.Http.Metrics](https://learn.microsoft.com/dotnet/api/system.net.http.metrics?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
