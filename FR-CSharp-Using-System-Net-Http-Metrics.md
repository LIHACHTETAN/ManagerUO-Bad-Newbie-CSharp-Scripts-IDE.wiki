[Українська](CSharp-Using-System-Net-Http-Metrics) · [Русский](RU-CSharp-Using-System-Net-Http-Metrics) · [English](EN-CSharp-Using-System-Net-Http-Metrics) · [Deutsch](DE-CSharp-Using-System-Net-Http-Metrics) · [Français](FR-CSharp-Using-System-Net-Http-Metrics) · [Italiano](IT-CSharp-Using-System-Net-Http-Metrics) · [Español](ES-CSharp-Using-System-Net-Http-Metrics) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Metrics) · [日本語](JA-CSharp-Using-System-Net-Http-Metrics) · [한국어](KO-CSharp-Using-System-Net-Http-Metrics)

# `using System.Net.Http.Metrics;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Ajoute des balises de contexte aux métriques du client HTTP.

Type représentatif `HttpMetricsEnrichmentContext`.

## Quand l’utiliser

Ajoutez aux métriques HTTP une étiquette à faible cardinalité, comme le nom de la fonctionnalité, avec `HttpMetricsEnrichmentContext`.

## Disponibilité dans le moteur

- Directive explicite `using System.Net.Http.Metrics;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Http.dll`

## Exemple court · .cs

```csharp
using System.Net.Http.Metrics;

System.Console.WriteLine(typeof(HttpMetricsEnrichmentContext).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Http.Metrics;
using System;

using var request = new System.Net.Http.HttpRequestMessage();
HttpMetricsEnrichmentContext.AddCallback(request, context => context.AddCustomTag("feature", "example"));
Console.WriteLine("metric callback registered");
```

## Rubriques associées

- [Microsoft Learn · System.Net.Http.Metrics](https://learn.microsoft.com/dotnet/api/system.net.http.metrics?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
