[Українська](CSharp-Using-System-Collections-Specialized) · [Русский](RU-CSharp-Using-System-Collections-Specialized) · [English](EN-CSharp-Using-System-Collections-Specialized) · [Deutsch](DE-CSharp-Using-System-Collections-Specialized) · [Français](FR-CSharp-Using-System-Collections-Specialized) · [Italiano](IT-CSharp-Using-System-Collections-Specialized) · [Español](ES-CSharp-Using-System-Collections-Specialized) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Specialized) · [日本語](JA-CSharp-Using-System-Collections-Specialized) · [한국어](KO-CSharp-Using-System-Collections-Specialized)

# `using System.Collections.Specialized;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Collections specialized for name/value data or particular ordering needs.

Representative type `NameValueCollection`.

## When to use it

Read a name that may occur more than once in a legacy configuration format.

## Availability in the engine

- Explicit directive `using System.Collections.Specialized;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`
- Assembly forwards types to another DLL `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`

## Quick example · .cs

```csharp
using System.Collections.Specialized;

System.Console.WriteLine(typeof(NameValueCollection).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Collections.Specialized;

var options = new NameValueCollection();
options.Add("filter", "ore");
options.Add("filter", "wood");
Console.WriteLine(string.Join(", ", options.GetValues("filter")!));
```

## Related topics

- [Microsoft Learn · System.Collections.Specialized](https://learn.microsoft.com/dotnet/api/system.collections.specialized?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.specialized?view=net-10.0`
