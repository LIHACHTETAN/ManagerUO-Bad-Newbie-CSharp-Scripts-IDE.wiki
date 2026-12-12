[Українська](CSharp-Using-ClassicUO-CSharp) · [Русский](RU-CSharp-Using-ClassicUO-CSharp) · [English](EN-CSharp-Using-ClassicUO-CSharp) · [Deutsch](DE-CSharp-Using-ClassicUO-CSharp) · [Français](FR-CSharp-Using-ClassicUO-CSharp) · [Italiano](IT-CSharp-Using-ClassicUO-CSharp) · [Español](ES-CSharp-Using-ClassicUO-CSharp) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-CSharp) · [日本語](JA-CSharp-Using-ClassicUO-CSharp) · [한국어](KO-CSharp-Using-ClassicUO-CSharp)

# `using ClassicUO.CSharp;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Script context, the UO facade, compiler messages and script lifecycle types.

Representative type `CSharpScriptContext`.

## When to use it

Implement a typed script helper that receives the active context. The snippet uses the script output.

## Availability in the engine

- Explicit directive `using ClassicUO.CSharp;`
- Graphical client, Background session, Offline editor
- Assemblies `ClassicUO.CSharp.dll`

## Quick example · .cs

```csharp
using ClassicUO.CSharp;

System.Console.WriteLine(typeof(CSharpScriptContext).Name);
```

## Practical example · .csx

Run each code block separately.

```csharp
using System;
using ClassicUO.CSharp;

var context = CSharpScriptContext.Current;
context.UO.Print("Started");
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- [C# Scripts IDE](EN-CSharp-IDE)
