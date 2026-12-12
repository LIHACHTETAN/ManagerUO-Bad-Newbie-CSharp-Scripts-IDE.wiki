[Українська](CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [English](EN-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-ObjectiveC)

# `using System.Runtime.InteropServices.ObjectiveC;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Contains tracked Objective-C interop types for Apple platforms.

Representative type `ObjectiveCTrackedTypeAttribute`.

## When to use it

Consult `ObjectiveCTrackedTypeAttribute` when reviewing types tracked by the Apple-specific Objective-C interop runtime.

## Availability in the engine

- Explicit directive `using System.Runtime.InteropServices.ObjectiveC;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Private.CoreLib.dll`

## Quick example · .cs

```csharp
using System.Runtime.InteropServices.ObjectiveC;

System.Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Runtime.InteropServices.ObjectiveC;
using System;

Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

## Related topics

- [Microsoft Learn · System.Runtime.InteropServices.ObjectiveC](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.objectivec?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
