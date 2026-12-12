[Українська](CSharp-Using-System-Threading-Channels) · [Русский](RU-CSharp-Using-System-Threading-Channels) · [English](EN-CSharp-Using-System-Threading-Channels) · [Deutsch](DE-CSharp-Using-System-Threading-Channels) · [Français](FR-CSharp-Using-System-Threading-Channels) · [Italiano](IT-CSharp-Using-System-Threading-Channels) · [Español](ES-CSharp-Using-System-Threading-Channels) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Channels) · [日本語](JA-CSharp-Using-System-Threading-Channels) · [한국어](KO-CSharp-Using-System-Threading-Channels)

# `using System.Threading.Channels;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Provides async bounded or unbounded producer/consumer queues.

Representative type `Channel`.

## When to use it

Use `Channel.CreateBounded` when producers can outpace consumers and the number of pending work items in memory needs a limit.

## Availability in the engine

- Explicit directive `using System.Threading.Channels;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Threading.Channels.dll`

## Quick example · .cs

```csharp
using System.Threading.Channels;

System.Console.WriteLine(typeof(Channel).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Threading.Channels;
using System;

var queue = Channel.CreateBounded<int>(2);
await queue.Writer.WriteAsync(42);
queue.Writer.Complete();
Console.WriteLine(await queue.Reader.ReadAsync());
```

## Related topics

- [Microsoft Learn · System.Threading.Channels](https://learn.microsoft.com/dotnet/api/system.threading.channels?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
