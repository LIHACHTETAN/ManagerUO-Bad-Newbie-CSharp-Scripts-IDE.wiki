[Українська](CSharp-Using-System-CodeDom) · [Русский](RU-CSharp-Using-System-CodeDom) · [English](EN-CSharp-Using-System-CodeDom) · [Deutsch](DE-CSharp-Using-System-CodeDom) · [Français](FR-CSharp-Using-System-CodeDom) · [Italiano](IT-CSharp-Using-System-CodeDom) · [Español](ES-CSharp-Using-System-CodeDom) · [繁體中文](ZH-TW-CSharp-Using-System-CodeDom) · [日本語](JA-CSharp-Using-System-CodeDom) · [한국어](KO-CSharp-Using-System-CodeDom)

# `using System.CodeDom;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Types for building a code document as an object tree.

Representative type `CodeTypeDeclaration`.

## When to use it

Represent a class and its members before rendering source for an existing CodeDOM pipeline. Requires System.CodeDom.

## Availability in the engine

- Additional assembly reference required `using System.CodeDom;`
- Assemblies `System.CodeDom.dll`
- Assembly forwards types to another DLL `System.CodeDom.dll`

## Quick example · .cs

An example for an external assembly requires the additional dependency in the bundled configuration.

```csharp
using System.CodeDom;

System.Console.WriteLine(typeof(CodeTypeDeclaration).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.CodeDom;

var model = new CodeTypeDeclaration("LootSummary");
model.Members.Add(new CodeMemberField(typeof(int), "Count"));
Console.WriteLine(model.Members.Count);
```

## Related topics

- [Microsoft Learn · System.CodeDom](https://learn.microsoft.com/dotnet/api/system.codedom?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.codedom?view=dotnet-plat-ext-10.0`
