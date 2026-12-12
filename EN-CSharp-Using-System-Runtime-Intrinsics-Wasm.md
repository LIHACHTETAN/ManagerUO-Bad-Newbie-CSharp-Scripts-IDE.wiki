[Українська](CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [English](EN-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics-Wasm)

# `using System.Runtime.Intrinsics.Wasm;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Exposes packed SIMD instructions for WebAssembly targets.

Representative type `PackedSimd`.

## When to use it

Check `PackedSimd.IsSupported` before taking a packed-vector path in a WebAssembly build.

## Availability in the engine

- Explicit directive `using System.Runtime.Intrinsics.Wasm;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Private.CoreLib.dll`

## Quick example · .cs

```csharp
using System.Runtime.Intrinsics.Wasm;

System.Console.WriteLine(typeof(PackedSimd).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Runtime.Intrinsics.Wasm;
using System;

Console.WriteLine(PackedSimd.IsSupported);
```

## Related topics

- [Microsoft Learn · System.Runtime.Intrinsics.Wasm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.wasm?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
