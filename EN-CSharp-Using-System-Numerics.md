[Українська](CSharp-Using-System-Numerics) · [Русский](RU-CSharp-Using-System-Numerics) · [English](EN-CSharp-Using-System-Numerics) · [Deutsch](DE-CSharp-Using-System-Numerics) · [Français](FR-CSharp-Using-System-Numerics) · [Italiano](IT-CSharp-Using-System-Numerics) · [Español](ES-CSharp-Using-System-Numerics) · [繁體中文](ZH-TW-CSharp-Using-System-Numerics) · [日本語](JA-CSharp-Using-System-Numerics) · [한국어](KO-CSharp-Using-System-Numerics)

# `using System.Numerics;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Provides arbitrary-size integers, complex numbers and numerical vectors.

Representative type `BigInteger`.

## When to use it

Use `BigInteger` when a tally or calculation can exceed `long`, and check the range before converting back to a fixed-width integer.

## Availability in the engine

- Explicit directive `using System.Numerics;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`
- Assembly forwards types to another DLL `System.Numerics.Vectors.dll`, `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`, `System.Runtime.dll`

## Quick example · .cs

```csharp
using System.Numerics;

System.Console.WriteLine(typeof(BigInteger).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Numerics;
using System;

BigInteger total = BigInteger.Pow(2, 80);
Console.WriteLine(total > long.MaxValue);
```

## Related topics

- [Microsoft Learn · System.Numerics](https://learn.microsoft.com/dotnet/api/system.numerics?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
