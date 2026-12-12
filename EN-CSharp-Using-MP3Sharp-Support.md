[Українська](CSharp-Using-MP3Sharp-Support) · [Русский](RU-CSharp-Using-MP3Sharp-Support) · [English](EN-CSharp-Using-MP3Sharp-Support) · [Deutsch](DE-CSharp-Using-MP3Sharp-Support) · [Français](FR-CSharp-Using-MP3Sharp-Support) · [Italiano](IT-CSharp-Using-MP3Sharp-Support) · [Español](ES-CSharp-Using-MP3Sharp-Support) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Support) · [日本語](JA-CSharp-Using-MP3Sharp-Support) · [한국어](KO-CSharp-Using-MP3Sharp-Support)

# `using MP3Sharp.Support;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Contains compatibility helpers used by the MP3 decoder implementation.

Representative type `SupportClass`.

## When to use it

Consult `SupportClass` when maintaining ported MP3 decoder code that still uses its compatibility helpers.

## Availability in the engine

- Explicit directive `using MP3Sharp.Support;`
- Graphical client, Background session, Offline editor
- Assemblies `MP3Sharp.dll`

## Quick example · .cs

```csharp
using MP3Sharp.Support;

System.Console.WriteLine(typeof(SupportClass).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using MP3Sharp.Support;
using System;

Console.WriteLine(typeof(SupportClass).Assembly.GetName().Name);
```

## Related topics

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
