[Українська](CSharp-Using-System-Net-ServerSentEvents) · [Русский](RU-CSharp-Using-System-Net-ServerSentEvents) · [English](EN-CSharp-Using-System-Net-ServerSentEvents) · [Deutsch](DE-CSharp-Using-System-Net-ServerSentEvents) · [Français](FR-CSharp-Using-System-Net-ServerSentEvents) · [Italiano](IT-CSharp-Using-System-Net-ServerSentEvents) · [Español](ES-CSharp-Using-System-Net-ServerSentEvents) · [繁體中文](ZH-TW-CSharp-Using-System-Net-ServerSentEvents) · [日本語](JA-CSharp-Using-System-Net-ServerSentEvents) · [한국어](KO-CSharp-Using-System-Net-ServerSentEvents)

# `using System.Net.ServerSentEvents;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Parses and formats Server-Sent Events streams.

Representative type `SseParser`.

## When to use it

Use `SseParser` to consume complete events one at a time when a server responds with a long-lived `text/event-stream`.

## Availability in the engine

- Explicit directive `using System.Net.ServerSentEvents;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Net.ServerSentEvents.dll`

## Quick example · .cs

```csharp
using System.Net.ServerSentEvents;

System.Console.WriteLine(typeof(SseParser).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Net.ServerSentEvents;
using System;

using var stream = new System.IO.MemoryStream("data: ready\n\n"u8.ToArray());
foreach (var item in SseParser.Create(stream).Enumerate())
    Console.WriteLine(item.Data);
```

## Related topics

- [Microsoft Learn · System.Net.ServerSentEvents](https://learn.microsoft.com/dotnet/api/system.net.serversentevents?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
