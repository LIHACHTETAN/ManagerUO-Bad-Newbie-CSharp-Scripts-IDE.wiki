[Українська](CSharp-Using-System-Diagnostics) · [Русский](RU-CSharp-Using-System-Diagnostics) · [English](EN-CSharp-Using-System-Diagnostics) · [Deutsch](DE-CSharp-Using-System-Diagnostics) · [Français](FR-CSharp-Using-System-Diagnostics) · [Italiano](IT-CSharp-Using-System-Diagnostics) · [Español](ES-CSharp-Using-System-Diagnostics) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics) · [日本語](JA-CSharp-Using-System-Diagnostics) · [한국어](KO-CSharp-Using-System-Diagnostics)

# `using System.Diagnostics;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Timing, debugging, tracing and process-related APIs.

Representative type `Stopwatch`.

## When to use it

Measure an elapsed interval or compare local execution steps. Use a monotonic stopwatch for durations.

## Availability in the engine

- Explicit directive `using System.Diagnostics;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Diagnostics.DiagnosticSource.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Diagnostics.EventLog.dll`, `System.Diagnostics.FileVersionInfo.dll`, `System.Diagnostics.PerformanceCounter.dll`, `System.Diagnostics.Process.dll`, `System.Diagnostics.StackTrace.dll`, `System.Diagnostics.TextWriterTraceListener.dll`, `System.Diagnostics.TraceSource.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## Quick example · .cs

```csharp
using System.Diagnostics;

System.Console.WriteLine(typeof(Stopwatch).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Diagnostics;

var stopwatch = Stopwatch.StartNew();
int squared = 42 * 42;
stopwatch.Stop();
Console.WriteLine($"{squared}: {stopwatch.Elapsed.TotalMilliseconds:F3} ms");
```

## Related topics

- [Microsoft Learn · System.Diagnostics](https://learn.microsoft.com/dotnet/api/system.diagnostics?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics?view=net-10.0`
