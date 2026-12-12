[Українська](CSharp-Using-System-Collections-Concurrent) · [Русский](RU-CSharp-Using-System-Collections-Concurrent) · [English](EN-CSharp-Using-System-Collections-Concurrent) · [Deutsch](DE-CSharp-Using-System-Collections-Concurrent) · [Français](FR-CSharp-Using-System-Collections-Concurrent) · [Italiano](IT-CSharp-Using-System-Collections-Concurrent) · [Español](ES-CSharp-Using-System-Collections-Concurrent) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Concurrent) · [日本語](JA-CSharp-Using-System-Collections-Concurrent) · [한국어](KO-CSharp-Using-System-Collections-Concurrent)

# `using System.Collections.Concurrent;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Thread-safe collections for shared data.

Representative type `ConcurrentQueue<T>`.

## When to use it

Pass immutable messages between concurrent workers with enqueue and try-dequeue.

## Availability in the engine

- Explicit directive `using System.Collections.Concurrent;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`

## Quick example · .cs

```csharp
using System.Collections.Concurrent;

System.Console.WriteLine(typeof(ConcurrentQueue<int>).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Collections.Concurrent;

var queue = new ConcurrentQueue<string>();
queue.Enqueue("Inventory refreshed");
if (queue.TryDequeue(out var message)) Console.WriteLine(message);
```

## Related topics

- [Microsoft Learn · System.Collections.Concurrent](https://learn.microsoft.com/dotnet/api/system.collections.concurrent?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent?view=net-10.0`
