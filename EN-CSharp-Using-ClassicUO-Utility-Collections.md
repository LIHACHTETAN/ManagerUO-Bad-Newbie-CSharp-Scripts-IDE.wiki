[Українська](CSharp-Using-ClassicUO-Utility-Collections) · [Русский](RU-CSharp-Using-ClassicUO-Utility-Collections) · [English](EN-CSharp-Using-ClassicUO-Utility-Collections) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility-Collections) · [Français](FR-CSharp-Using-ClassicUO-Utility-Collections) · [Italiano](IT-CSharp-Using-ClassicUO-Utility-Collections) · [Español](ES-CSharp-Using-ClassicUO-Utility-Collections) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility-Collections) · [日本語](JA-CSharp-Using-ClassicUO-Utility-Collections) · [한국어](KO-CSharp-Using-ClassicUO-Utility-Collections)

# `using ClassicUO.Utility.Collections;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Specialized containers for the client, including deques and pooled lists.

Representative type `Deque<T>`.

## When to use it

Use a deque when a work list needs insertion and removal at both ends.

## Availability in the engine

- Explicit directive `using ClassicUO.Utility.Collections;`
- Graphical client, Background session, Offline editor
- Assemblies `ClassicUO.Utility.dll`

## Quick example · .cs

```csharp
using ClassicUO.Utility.Collections;

System.Console.WriteLine(typeof(Deque<int>).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using ClassicUO.Utility.Collections;

var route = new Deque<int>(new[] { 12, 15 });
Console.WriteLine(route.Count);
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
