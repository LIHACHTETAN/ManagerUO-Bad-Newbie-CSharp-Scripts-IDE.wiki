[Українська](CSharp-Using-System-Text) · [Русский](RU-CSharp-Using-System-Text) · [English](EN-CSharp-Using-System-Text) · [Deutsch](DE-CSharp-Using-System-Text) · [Français](FR-CSharp-Using-System-Text) · [Italiano](IT-CSharp-Using-System-Text) · [Español](ES-CSharp-Using-System-Text) · [繁體中文](ZH-TW-CSharp-Using-System-Text) · [日本語](JA-CSharp-Using-System-Text) · [한국어](KO-CSharp-Using-System-Text)

# `using System.Text;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Builds and encodes text and works with Unicode scalars.

Representative type `StringBuilder`.

## When to use it

Use `StringBuilder` when assembling a report or log from many appends and the final string is needed after the loop.

## Availability in the engine

- Explicit directive `using System.Text;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Text.Encoding.CodePages.dll`
- Assembly forwards types to another DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Text.Encoding.Extensions.dll`

## Quick example · .cs

```csharp
using System.Text;

System.Console.WriteLine(typeof(StringBuilder).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Text;
using System;

var text = new StringBuilder();
text.Append("Count = ").Append(3);
Console.WriteLine(text.ToString());
```

## Related topics

- [Microsoft Learn · System.Text](https://learn.microsoft.com/dotnet/api/system.text?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
