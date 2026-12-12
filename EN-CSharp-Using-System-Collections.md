[Українська](CSharp-Using-System-Collections) · [Русский](RU-CSharp-Using-System-Collections) · [English](EN-CSharp-Using-System-Collections) · [Deutsch](DE-CSharp-Using-System-Collections) · [Français](FR-CSharp-Using-System-Collections) · [Italiano](IT-CSharp-Using-System-Collections) · [Español](ES-CSharp-Using-System-Collections) · [繁體中文](ZH-TW-CSharp-Using-System-Collections) · [日本語](JA-CSharp-Using-System-Collections) · [한국어](KO-CSharp-Using-System-Collections)

# `using System.Collections;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Non-generic collection interfaces and containers.

Representative type `ArrayList`.

## When to use it

Adapt a legacy API that accepts IList and returns elements as object.

## Availability in the engine

- Explicit directive `using System.Collections;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Quick example · .cs

```csharp
using System.Collections;

System.Console.WriteLine(typeof(ArrayList).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Collections;

IList oldList = new ArrayList { "iron", "copper" };
Console.WriteLine(oldList.Count);
```

## Related topics

- [Microsoft Learn · System.Collections](https://learn.microsoft.com/dotnet/api/system.collections?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-10.0`
