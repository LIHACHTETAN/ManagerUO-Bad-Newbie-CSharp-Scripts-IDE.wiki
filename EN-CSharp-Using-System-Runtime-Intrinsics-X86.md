[Українська](CSharp-Using-System-Runtime-Intrinsics-X86) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics-X86) · [English](EN-CSharp-Using-System-Runtime-Intrinsics-X86) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics-X86) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics-X86) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics-X86) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics-X86) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics-X86) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics-X86) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics-X86)

# `using System.Runtime.Intrinsics.X86;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Exposes x86 and x64 vector and processor instructions.

Representative type `Avx2`.

## When to use it

Use `Avx2.IsSupported` to select a measured AVX2 implementation of a data-processing loop while keeping its portable path.

## Availability in the engine

- Explicit directive `using System.Runtime.Intrinsics.X86;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Private.CoreLib.dll`

## Quick example · .cs

```csharp
using System.Runtime.Intrinsics.X86;

System.Console.WriteLine(typeof(Avx2).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Runtime.Intrinsics.X86;
using System;

Console.WriteLine(Avx2.IsSupported);
```

## Related topics

- [Microsoft Learn · System.Runtime.Intrinsics.X86](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.x86?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
