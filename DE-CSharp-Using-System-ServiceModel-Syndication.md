[Українська](CSharp-Using-System-ServiceModel-Syndication) · [Русский](RU-CSharp-Using-System-ServiceModel-Syndication) · [English](EN-CSharp-Using-System-ServiceModel-Syndication) · [Deutsch](DE-CSharp-Using-System-ServiceModel-Syndication) · [Français](FR-CSharp-Using-System-ServiceModel-Syndication) · [Italiano](IT-CSharp-Using-System-ServiceModel-Syndication) · [Español](ES-CSharp-Using-System-ServiceModel-Syndication) · [繁體中文](ZH-TW-CSharp-Using-System-ServiceModel-Syndication) · [日本語](JA-CSharp-Using-System-ServiceModel-Syndication) · [한국어](KO-CSharp-Using-System-ServiceModel-Syndication)

# `using System.ServiceModel.Syndication;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Stellt RSS- und Atom-Feeds sowie deren Einträge dar.

Beispieltyp `SyndicationFeed`.

## Wann verwenden

Erstellen Sie einen `SyndicationFeed`, um Versionshinweise oder Ankündigungen als RSS- oder Atom-Feed bereitzustellen.

## Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.ServiceModel.Syndication;`
- Assemblys `System.ServiceModel.Syndication.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ServiceModel.Syndication.dll`

## Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.ServiceModel.Syndication;

System.Console.WriteLine(typeof(SyndicationFeed).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.ServiceModel.Syndication;
using System;

var feed = new SyndicationFeed("Updates", "Example feed", new Uri("https://example.invalid/"));
Console.WriteLine(feed.Title.Text);
```

## Verwandte Themen

- [Microsoft Learn · System.ServiceModel.Syndication](https://learn.microsoft.com/dotnet/api/system.servicemodel.syndication?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
