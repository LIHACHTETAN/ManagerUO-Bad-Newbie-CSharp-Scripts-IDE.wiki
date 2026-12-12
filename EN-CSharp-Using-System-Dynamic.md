[Українська](CSharp-Using-System-Dynamic) · [Русский](RU-CSharp-Using-System-Dynamic) · [English](EN-CSharp-Using-System-Dynamic) · [Deutsch](DE-CSharp-Using-System-Dynamic) · [Français](FR-CSharp-Using-System-Dynamic) · [Italiano](IT-CSharp-Using-System-Dynamic) · [Español](ES-CSharp-Using-System-Dynamic) · [繁體中文](ZH-TW-CSharp-Using-System-Dynamic) · [日本語](JA-CSharp-Using-System-Dynamic) · [한국어](KO-CSharp-Using-System-Dynamic)

# `using System.Dynamic;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Dynamic-language binding abstractions and expandable object shapes.

Representative type `ExpandoObject`.

## When to use it

Build a temporary object whose member set is filled at runtime by a compatibility adapter.

## Availability in the engine

- Explicit directive `using System.Dynamic;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Linq.Expressions.dll`
- Assembly forwards types to another DLL `System.Linq.Expressions.dll`

## Quick example · .cs

```csharp
using System.Dynamic;

System.Console.WriteLine(typeof(ExpandoObject).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Dynamic;

dynamic row = new ExpandoObject();
row.Quantity = 42;
Console.WriteLine(row.Quantity);
```

## Related topics

- [Microsoft Learn · System.Dynamic](https://learn.microsoft.com/dotnet/api/system.dynamic?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.dynamic?view=net-10.0`
