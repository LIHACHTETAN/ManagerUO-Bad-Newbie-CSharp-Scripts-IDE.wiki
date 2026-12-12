[Українська](CSharp-Using-System-Drawing-Text) · [Русский](RU-CSharp-Using-System-Drawing-Text) · [English](EN-CSharp-Using-System-Drawing-Text) · [Deutsch](DE-CSharp-Using-System-Drawing-Text) · [Français](FR-CSharp-Using-System-Drawing-Text) · [Italiano](IT-CSharp-Using-System-Drawing-Text) · [Español](ES-CSharp-Using-System-Drawing-Text) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Text) · [日本語](JA-CSharp-Using-System-Drawing-Text) · [한국어](KO-CSharp-Using-System-Drawing-Text)

# `using System.Drawing.Text;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

GDI+ text rendering hints and font collection types.

Representative type `TextRenderingHint`.

## When to use it

Choose how a caption should be antialiased in a Windows drawing application.

## Availability in the engine

- Additional assembly reference required `using System.Drawing.Text;`
- Assemblies `System.Drawing.Common.dll`
- Assembly forwards types to another DLL `System.Drawing.Common.dll`

## Quick example · .cs

An example for an external assembly requires the additional dependency in the bundled configuration.

```csharp
using System.Drawing.Text;

System.Console.WriteLine(typeof(TextRenderingHint).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Drawing.Text;

TextRenderingHint style = TextRenderingHint.AntiAliasGridFit;
Console.WriteLine(style);
```

## Related topics

- [Microsoft Learn · System.Drawing.Text](https://learn.microsoft.com/dotnet/api/system.drawing.text?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.text?view=dotnet-plat-ext-10.0`
