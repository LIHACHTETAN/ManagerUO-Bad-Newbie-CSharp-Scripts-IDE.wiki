[Українська](CSharp-Using-System-Timers) · [Русский](RU-CSharp-Using-System-Timers) · [English](EN-CSharp-Using-System-Timers) · [Deutsch](DE-CSharp-Using-System-Timers) · [Français](FR-CSharp-Using-System-Timers) · [Italiano](IT-CSharp-Using-System-Timers) · [Español](ES-CSharp-Using-System-Timers) · [繁體中文](ZH-TW-CSharp-Using-System-Timers) · [日本語](JA-CSharp-Using-System-Timers) · [한국어](KO-CSharp-Using-System-Timers)

# `using System.Timers;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Schedules repeating or single elapsed events on a timer.

Representative type `Timer`.

## When to use it

Configure `System.Timers.Timer` with `AutoReset = false` when diagnostics need one callback after a chosen interval.

## Availability in the engine

- Explicit directive `using System.Timers;`
- Graphical client, Background session, Offline editor
- Assemblies `System.ComponentModel.TypeConverter.dll`
- Assembly forwards types to another DLL `System.ComponentModel.TypeConverter.dll`

## Quick example · .cs

```csharp
using System.Timers;

System.Console.WriteLine(typeof(Timer).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Timers;
using System;

using var timer = new System.Timers.Timer(250) { AutoReset = false };
Console.WriteLine(timer.Interval);
```

## Related topics

- [Microsoft Learn · System.Timers](https://learn.microsoft.com/dotnet/api/system.timers?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
