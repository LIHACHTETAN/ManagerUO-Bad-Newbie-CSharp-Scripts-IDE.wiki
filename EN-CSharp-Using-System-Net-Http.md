[Українська](CSharp-Using-System-Net-Http) · [Русский](RU-CSharp-Using-System-Net-Http) · [English](EN-CSharp-Using-System-Net-Http) · [Deutsch](DE-CSharp-Using-System-Net-Http) · [Français](FR-CSharp-Using-System-Net-Http) · [Italiano](IT-CSharp-Using-System-Net-Http) · [Español](ES-CSharp-Using-System-Net-Http) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http) · [日本語](JA-CSharp-Using-System-Net-Http) · [한국어](KO-CSharp-Using-System-Net-Http)

# `using System.Net.Http;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Builds HTTP requests and reads responses with cancellation and streaming.

Representative type `HttpClient`.

## When to use it

Build an `HttpRequestMessage` when setting a method, URL or headers explicitly before sending it through a reused `HttpClient`.

## Availability in the engine

- Explicit directive `using System.Net.Http;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Net.Http.dll`
- Assembly forwards types to another DLL `System.Net.Http.dll`

## Quick example · .cs

```csharp
using System.Net.Http;

System.Console.WriteLine(typeof(HttpClient).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Net.Http;
using System;

using var request = new HttpRequestMessage(HttpMethod.Get, "https://example.invalid/status");
Console.WriteLine(request.Method);
```

## Related topics

- [Microsoft Learn · System.Net.Http](https://learn.microsoft.com/dotnet/api/system.net.http?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
