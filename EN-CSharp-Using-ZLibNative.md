[Українська](CSharp-Using-ZLibNative) · [Русский](RU-CSharp-Using-ZLibNative) · [English](EN-CSharp-Using-ZLibNative) · [Deutsch](DE-CSharp-Using-ZLibNative) · [Français](FR-CSharp-Using-ZLibNative) · [Italiano](IT-CSharp-Using-ZLibNative) · [Español](ES-CSharp-Using-ZLibNative) · [繁體中文](ZH-TW-CSharp-Using-ZLibNative) · [日本語](JA-CSharp-Using-ZLibNative) · [한국어](KO-CSharp-Using-ZLibNative)

# `using ZLibNative;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Wraps zlib compression for the engine's native integration code.

Representative type `ZLIBStream`.

## When to use it

Check the assembly defining `ZLIBStream` when diagnosing which native compression wrapper the client loads.

## Availability in the engine

- Explicit directive `using ZLibNative;`
- Graphical client, Background session, Offline editor
- Assemblies `ClassicUO.Utility.dll`

## Quick example · .cs

```csharp
using ZLibNative;

System.Console.WriteLine(typeof(ZLIBStream).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using ZLibNative;
using System;

Console.WriteLine(typeof(ZLIBStream).Assembly.GetName().Name);
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
