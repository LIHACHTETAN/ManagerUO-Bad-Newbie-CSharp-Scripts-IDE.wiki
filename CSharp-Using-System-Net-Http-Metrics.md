[Українська](CSharp-Using-System-Net-Http-Metrics) · [Русский](RU-CSharp-Using-System-Net-Http-Metrics) · [English](EN-CSharp-Using-System-Net-Http-Metrics) · [Deutsch](DE-CSharp-Using-System-Net-Http-Metrics) · [Français](FR-CSharp-Using-System-Net-Http-Metrics) · [Italiano](IT-CSharp-Using-System-Net-Http-Metrics) · [Español](ES-CSharp-Using-System-Net-Http-Metrics) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Metrics) · [日本語](JA-CSharp-Using-System-Net-Http-Metrics) · [한국어](KO-CSharp-Using-System-Net-Http-Metrics)

# `using System.Net.Http.Metrics;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Додаткові позначки для метрик HTTP-клієнта.

Основний тип `HttpMetricsEnrichmentContext`.

## Коли використовувати

Додавайте до метрик запиту мітку з обмеженим набором значень, наприклад назву функції застосунку, через `HttpMetricsEnrichmentContext`.

## Підключення в рушії

- Явна директива `using System.Net.Http.Metrics;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Http.dll`

## Мінімальний приклад · .cs

```csharp
using System.Net.Http.Metrics;

System.Console.WriteLine(typeof(HttpMetricsEnrichmentContext).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.Http.Metrics;
using System;

using var request = new System.Net.Http.HttpRequestMessage();
HttpMetricsEnrichmentContext.AddCallback(request, context => context.AddCustomTag("feature", "example"));
Console.WriteLine("metric callback registered");
```

## Дивіться також

- [Microsoft Learn · System.Net.Http.Metrics](https://learn.microsoft.com/dotnet/api/system.net.http.metrics?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
