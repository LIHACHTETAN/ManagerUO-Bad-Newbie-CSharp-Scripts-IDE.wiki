[Українська](CSharp-Using-System-Linq-Expressions) · [Русский](RU-CSharp-Using-System-Linq-Expressions) · [English](EN-CSharp-Using-System-Linq-Expressions) · [Deutsch](DE-CSharp-Using-System-Linq-Expressions) · [Français](FR-CSharp-Using-System-Linq-Expressions) · [Italiano](IT-CSharp-Using-System-Linq-Expressions) · [Español](ES-CSharp-Using-System-Linq-Expressions) · [繁體中文](ZH-TW-CSharp-Using-System-Linq-Expressions) · [日本語](JA-CSharp-Using-System-Linq-Expressions) · [한국어](KO-CSharp-Using-System-Linq-Expressions)

# `using System.Linq.Expressions;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Builds inspection-friendly expression trees for queries or dynamic rules.

Representative type `Expression`.

## When to use it

Use `Expression<Func<…>>` for a condition that a query builder needs to inspect or that your code constructs before compiling it to a delegate.

## Availability in the engine

- Explicit directive `using System.Linq.Expressions;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Linq.Expressions.dll`
- Assembly forwards types to another DLL `System.Linq.Expressions.dll`

## Quick example · .cs

```csharp
using System.Linq.Expressions;

System.Console.WriteLine(typeof(Expression).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Linq.Expressions;
using System;

Expression<Func<int, bool>> isHealthy = hp => hp >= 40;
Console.WriteLine(isHealthy.Compile()(55));
```

## Related topics

- [Microsoft Learn · System.Linq.Expressions](https://learn.microsoft.com/dotnet/api/system.linq.expressions?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
