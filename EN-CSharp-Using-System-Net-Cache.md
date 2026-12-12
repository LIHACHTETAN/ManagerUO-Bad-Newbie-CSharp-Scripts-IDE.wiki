[Українська](CSharp-Using-System-Net-Cache) · [Русский](RU-CSharp-Using-System-Net-Cache) · [English](EN-CSharp-Using-System-Net-Cache) · [Deutsch](DE-CSharp-Using-System-Net-Cache) · [Français](FR-CSharp-Using-System-Net-Cache) · [Italiano](IT-CSharp-Using-System-Net-Cache) · [Español](ES-CSharp-Using-System-Net-Cache) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Cache) · [日本語](JA-CSharp-Using-System-Net-Cache) · [한국어](KO-CSharp-Using-System-Net-Cache)

# `using System.Net.Cache;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Holds cache policies for the older WebRequest API.

Representative type `HttpRequestCachePolicy`.

## When to use it

Use `HttpRequestCachePolicy` when diagnosing resource reload behavior in an older `WebRequest` integration.

## Availability in the engine

- Explicit directive `using System.Net.Cache;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Net.Primitives.dll`, `System.Net.Requests.dll`
- Assembly forwards types to another DLL `System.Net.Primitives.dll`, `System.Net.Requests.dll`

## Quick example · .cs

```csharp
using System.Net.Cache;

System.Console.WriteLine(typeof(HttpRequestCachePolicy).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Net.Cache;
using System;

var policy = new HttpRequestCachePolicy(HttpRequestCacheLevel.Reload);
Console.WriteLine(policy.Level);
```

## Related topics

- [Microsoft Learn · System.Net.Cache](https://learn.microsoft.com/dotnet/api/system.net.cache?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
