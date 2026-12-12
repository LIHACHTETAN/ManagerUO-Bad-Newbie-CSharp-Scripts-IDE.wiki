[Українська](CSharp-Using-System-Runtime-Intrinsics) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics) · [English](EN-CSharp-Using-System-Runtime-Intrinsics) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics)

# `using System.Runtime.Intrinsics;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Creates fixed-width vector values for data-parallel operations.

Representative type `Vector128`.

## When to use it

Use `Vector128` when a measured hot loop benefits from processing several equal-width elements at once.

## Availability in the engine

- Explicit directive `using System.Runtime.Intrinsics;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Private.CoreLib.dll`

## Quick example · .cs

```csharp
using System.Runtime.Intrinsics;

System.Console.WriteLine(typeof(Vector128).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Runtime.Intrinsics;
using System;

var vector = Vector128.Create(4);
Console.WriteLine(vector.GetElement(0));
```

## Related topics

- [Microsoft Learn · System.Runtime.Intrinsics](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
