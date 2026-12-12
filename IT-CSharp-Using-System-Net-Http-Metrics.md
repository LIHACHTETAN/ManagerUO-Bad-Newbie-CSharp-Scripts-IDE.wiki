[Українська](CSharp-Using-System-Net-Http-Metrics) · [Русский](RU-CSharp-Using-System-Net-Http-Metrics) · [English](EN-CSharp-Using-System-Net-Http-Metrics) · [Deutsch](DE-CSharp-Using-System-Net-Http-Metrics) · [Français](FR-CSharp-Using-System-Net-Http-Metrics) · [Italiano](IT-CSharp-Using-System-Net-Http-Metrics) · [Español](ES-CSharp-Using-System-Net-Http-Metrics) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Metrics) · [日本語](JA-CSharp-Using-System-Net-Http-Metrics) · [한국어](KO-CSharp-Using-System-Net-Http-Metrics)

# `using System.Net.Http.Metrics;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Aggiunge etichette di contesto alle metriche del client HTTP.

Tipo rappresentativo `HttpMetricsEnrichmentContext`.

## Quando usarlo

Usa `HttpMetricsEnrichmentContext` per aggiungere una metrica HTTP con etichetta a bassa cardinalità, come il nome della funzionalità.

## Disponibilità nel motore

- Direttiva esplicita `using System.Net.Http.Metrics;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Http.dll`

## Esempio breve · .cs

```csharp
using System.Net.Http.Metrics;

System.Console.WriteLine(typeof(HttpMetricsEnrichmentContext).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Http.Metrics;
using System;

using var request = new System.Net.Http.HttpRequestMessage();
HttpMetricsEnrichmentContext.AddCallback(request, context => context.AddCustomTag("feature", "example"));
Console.WriteLine("metric callback registered");
```

## Argomenti correlati

- [Microsoft Learn · System.Net.Http.Metrics](https://learn.microsoft.com/dotnet/api/system.net.http.metrics?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
