[Українська](CSharp-Using-System-Linq) · [Русский](RU-CSharp-Using-System-Linq) · [English](EN-CSharp-Using-System-Linq) · [Deutsch](DE-CSharp-Using-System-Linq) · [Français](FR-CSharp-Using-System-Linq) · [Italiano](IT-CSharp-Using-System-Linq) · [Español](ES-CSharp-Using-System-Linq) · [繁體中文](ZH-TW-CSharp-Using-System-Linq) · [日本語](JA-CSharp-Using-System-Linq) · [한국어](KO-CSharp-Using-System-Linq)

# `using System.Linq;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Filters, transforms, groups, joins and aggregates sequences.

Representative type `Enumerable`.

## When to use it

Use `Where` followed by `Order` to retain and sort values above a threshold, then call `ToArray` when the caller needs a materialized snapshot.

## Availability in the engine

- Imported automatically in .csx `using System.Linq;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Collections.Immutable.dll`, `System.Linq.AsyncEnumerable.dll`, `System.Linq.Expressions.dll`, `System.Linq.Parallel.dll`, `System.Linq.Queryable.dll`, `System.Linq.dll`
- Assembly forwards types to another DLL `System.Linq.Expressions.dll`, `System.Linq.Parallel.dll`, `System.Linq.Queryable.dll`, `System.Linq.dll`

## Quick example · .cs

```csharp
using System.Linq;

System.Console.WriteLine(typeof(Enumerable).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Linq;
using System;

int[] hits = [22, 80, 41];
int[] healthy = hits.Where(hp => hp >= 40).Order().ToArray();
Console.WriteLine(string.Join(", ", healthy));
```

## Related topics

- [Microsoft Learn · System.Linq](https://learn.microsoft.com/dotnet/api/system.linq?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
