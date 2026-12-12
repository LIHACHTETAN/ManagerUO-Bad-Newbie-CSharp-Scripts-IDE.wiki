[Українська](CSharp-Using-System-ServiceModel-Syndication) · [Русский](RU-CSharp-Using-System-ServiceModel-Syndication) · [English](EN-CSharp-Using-System-ServiceModel-Syndication) · [Deutsch](DE-CSharp-Using-System-ServiceModel-Syndication) · [Français](FR-CSharp-Using-System-ServiceModel-Syndication) · [Italiano](IT-CSharp-Using-System-ServiceModel-Syndication) · [Español](ES-CSharp-Using-System-ServiceModel-Syndication) · [繁體中文](ZH-TW-CSharp-Using-System-ServiceModel-Syndication) · [日本語](JA-CSharp-Using-System-ServiceModel-Syndication) · [한국어](KO-CSharp-Using-System-ServiceModel-Syndication)

# `using System.ServiceModel.Syndication;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Rappresenta i feed RSS e Atom e i relativi elementi.

Tipo rappresentativo `SyndicationFeed`.

## Quando usarlo

Crea un `SyndicationFeed` per pubblicare annunci o aggiornamenti delle versioni in RSS o Atom.

## Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.ServiceModel.Syndication;`
- Assembly `System.ServiceModel.Syndication.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ServiceModel.Syndication.dll`

## Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.ServiceModel.Syndication;

System.Console.WriteLine(typeof(SyndicationFeed).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.ServiceModel.Syndication;
using System;

var feed = new SyndicationFeed("Updates", "Example feed", new Uri("https://example.invalid/"));
Console.WriteLine(feed.Title.Text);
```

## Argomenti correlati

- [Microsoft Learn · System.ServiceModel.Syndication](https://learn.microsoft.com/dotnet/api/system.servicemodel.syndication?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
