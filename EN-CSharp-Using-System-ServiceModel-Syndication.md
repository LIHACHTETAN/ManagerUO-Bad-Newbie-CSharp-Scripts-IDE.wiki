[Українська](CSharp-Using-System-ServiceModel-Syndication) · [Русский](RU-CSharp-Using-System-ServiceModel-Syndication) · [English](EN-CSharp-Using-System-ServiceModel-Syndication) · [Deutsch](DE-CSharp-Using-System-ServiceModel-Syndication) · [Français](FR-CSharp-Using-System-ServiceModel-Syndication) · [Italiano](IT-CSharp-Using-System-ServiceModel-Syndication) · [Español](ES-CSharp-Using-System-ServiceModel-Syndication) · [繁體中文](ZH-TW-CSharp-Using-System-ServiceModel-Syndication) · [日本語](JA-CSharp-Using-System-ServiceModel-Syndication) · [한국어](KO-CSharp-Using-System-ServiceModel-Syndication)

# `using System.ServiceModel.Syndication;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Represents RSS and Atom feeds and items.

Representative type `SyndicationFeed`.

## When to use it

Build a `SyndicationFeed` when release updates or announcements need to be emitted as an RSS or Atom feed.

## Availability in the engine

- Additional assembly reference required `using System.ServiceModel.Syndication;`
- Assemblies `System.ServiceModel.Syndication.dll`
- Assembly forwards types to another DLL `System.ServiceModel.Syndication.dll`

## Quick example · .cs

An example for an external assembly requires the additional dependency in the bundled configuration.

```csharp
using System.ServiceModel.Syndication;

System.Console.WriteLine(typeof(SyndicationFeed).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.ServiceModel.Syndication;
using System;

var feed = new SyndicationFeed("Updates", "Example feed", new Uri("https://example.invalid/"));
Console.WriteLine(feed.Title.Text);
```

## Related topics

- [Microsoft Learn · System.ServiceModel.Syndication](https://learn.microsoft.com/dotnet/api/system.servicemodel.syndication?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
