[Українська](CSharp-Using-System-Net-Cache) · [Русский](RU-CSharp-Using-System-Net-Cache) · [English](EN-CSharp-Using-System-Net-Cache) · [Deutsch](DE-CSharp-Using-System-Net-Cache) · [Français](FR-CSharp-Using-System-Net-Cache) · [Italiano](IT-CSharp-Using-System-Net-Cache) · [Español](ES-CSharp-Using-System-Net-Cache) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Cache) · [日本語](JA-CSharp-Using-System-Net-Cache) · [한국어](KO-CSharp-Using-System-Net-Cache)

# `using System.Net.Cache;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält Cacherichtlinien für die ältere WebRequest-API.

Beispieltyp `HttpRequestCachePolicy`.

## Wann verwenden

Verwenden Sie `HttpRequestCachePolicy`, wenn Sie in einer älteren `WebRequest`-Integration analysieren, wann Ressourcen neu geladen werden.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Cache;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Primitives.dll`, `System.Net.Requests.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.Primitives.dll`, `System.Net.Requests.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Net.Cache;

System.Console.WriteLine(typeof(HttpRequestCachePolicy).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Cache;
using System;

var policy = new HttpRequestCachePolicy(HttpRequestCacheLevel.Reload);
Console.WriteLine(policy.Level);
```

## Verwandte Themen

- [Microsoft Learn · System.Net.Cache](https://learn.microsoft.com/dotnet/api/system.net.cache?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
