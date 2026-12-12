[Українська](CSharp-Using-Microsoft-VisualBasic-FileIO) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic-FileIO) · [English](EN-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Français](FR-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Español](ES-CSharp-Using-Microsoft-VisualBasic-FileIO) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic-FileIO) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic-FileIO) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic-FileIO)

# `using Microsoft.VisualBasic.FileIO;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Text parsers and file operations used by Visual Basic's FileSystem API.

Representative type `TextFieldParser`.

## When to use it

Parse a simple table with quoted separators without hand-splitting the row.

## Availability in the engine

- Explicit directive `using Microsoft.VisualBasic.FileIO;`
- Graphical client, Background session, Offline editor
- Assemblies `Microsoft.VisualBasic.Core.dll`
- Assembly forwards types to another DLL `Microsoft.VisualBasic.Core.dll`

## Quick example · .cs

```csharp
using Microsoft.VisualBasic.FileIO;

System.Console.WriteLine(typeof(TextFieldParser).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using Microsoft.VisualBasic.FileIO;

using var input = new System.IO.StringReader("\"Iron, pure\",42");
using var parser = new TextFieldParser(input);
parser.SetDelimiters(",");
Console.WriteLine(parser.ReadFields()![0]);
```

## Related topics

- [Microsoft Learn · Microsoft.VisualBasic.FileIO](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0`
