[Українська](CSharp-Using-System-Diagnostics-Eventing-Reader) · [Русский](RU-CSharp-Using-System-Diagnostics-Eventing-Reader) · [English](EN-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Français](FR-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Italiano](IT-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Español](ES-CSharp-Using-System-Diagnostics-Eventing-Reader) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Eventing-Reader) · [日本語](JA-CSharp-Using-System-Diagnostics-Eventing-Reader) · [한국어](KO-CSharp-Using-System-Diagnostics-Eventing-Reader)

# `using System.Diagnostics.Eventing.Reader;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Windows event-log readers, queries and event metadata.

Representative type `PathType`.

## When to use it

Choose a file-backed or named event log when building a diagnostic query. Requires the EventLog library and Windows for log access.

## Availability in the engine

- Additional assembly reference required `using System.Diagnostics.Eventing.Reader;`
- Assemblies `System.Diagnostics.EventLog.dll`
- Assembly forwards types to another DLL `System.Diagnostics.EventLog.dll`

## Quick example · .cs

An example for an external assembly requires the additional dependency in the bundled configuration.

```csharp
using System.Diagnostics.Eventing.Reader;

System.Console.WriteLine(typeof(PathType).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Diagnostics.Eventing.Reader;

if (OperatingSystem.IsWindows())
{
    PathType location = PathType.FilePath;
    Console.WriteLine(location);
}
```

## Related topics

- [Microsoft Learn · System.Diagnostics.Eventing.Reader](https://learn.microsoft.com/dotnet/api/system.diagnostics.eventing.reader?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.eventing.reader?view=dotnet-plat-ext-10.0`
