[Українська](CSharp-Using-System-Diagnostics-Tracing) · [Русский](RU-CSharp-Using-System-Diagnostics-Tracing) · [English](EN-CSharp-Using-System-Diagnostics-Tracing) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Tracing) · [Français](FR-CSharp-Using-System-Diagnostics-Tracing) · [Italiano](IT-CSharp-Using-System-Diagnostics-Tracing) · [Español](ES-CSharp-Using-System-Diagnostics-Tracing) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Tracing) · [日本語](JA-CSharp-Using-System-Diagnostics-Tracing) · [한국어](KO-CSharp-Using-System-Diagnostics-Tracing)

# `using System.Diagnostics.Tracing;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Structured event publishing, event listeners and event payload types.

Representative type `EventSource`.

## When to use it

Emit a named event for local diagnostics when a listener is active.

## Availability in the engine

- Explicit directive `using System.Diagnostics.Tracing;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Diagnostics.Tracing.dll`, `System.Private.CoreLib.dll`

## Quick example · .cs

```csharp
using System.Diagnostics.Tracing;

System.Console.WriteLine(typeof(EventSource).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Diagnostics.Tracing;

using var trace = new EventSource("Example-Inventory");
if (trace.IsEnabled()) trace.Write("Refresh", new { Count = 42 });
Console.WriteLine(trace.Name);
```

## Related topics

- [Microsoft Learn · System.Diagnostics.Tracing](https://learn.microsoft.com/dotnet/api/system.diagnostics.tracing?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.tracing?view=net-10.0`
