[Українська](CSharp-Using-System-Runtime) · [Русский](RU-CSharp-Using-System-Runtime) · [English](EN-CSharp-Using-System-Runtime) · [Deutsch](DE-CSharp-Using-System-Runtime) · [Français](FR-CSharp-Using-System-Runtime) · [Italiano](IT-CSharp-Using-System-Runtime) · [Español](ES-CSharp-Using-System-Runtime) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime) · [日本語](JA-CSharp-Using-System-Runtime) · [한국어](KO-CSharp-Using-System-Runtime)

# `using System.Runtime;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Exposes CLR runtime characteristics and garbage-collector settings.

Representative type `GCSettings`.

## When to use it

Read `GCSettings.IsServerGC` when a performance report needs to record the process's actual garbage-collector mode.

## Availability in the engine

- Explicit directive `using System.Runtime;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Quick example · .cs

```csharp
using System.Runtime;

System.Console.WriteLine(typeof(GCSettings).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Runtime;
using System;

Console.WriteLine(GCSettings.IsServerGC);
```

## Related topics

- [Microsoft Learn · System.Runtime](https://learn.microsoft.com/dotnet/api/system.runtime?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
