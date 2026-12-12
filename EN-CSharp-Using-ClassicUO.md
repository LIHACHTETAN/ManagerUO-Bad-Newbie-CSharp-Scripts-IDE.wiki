[Українська](CSharp-Using-ClassicUO) · [Русский](RU-CSharp-Using-ClassicUO) · [English](EN-CSharp-Using-ClassicUO) · [Deutsch](DE-CSharp-Using-ClassicUO) · [Français](FR-CSharp-Using-ClassicUO) · [Italiano](IT-CSharp-Using-ClassicUO) · [Español](ES-CSharp-Using-ClassicUO) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO) · [日本語](JA-CSharp-Using-ClassicUO) · [한국어](KO-CSharp-Using-ClassicUO)

# `using ClassicUO;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Root types that bind the graphical client to its host.

Representative type `HostBindings`.

## When to use it

Identify the client build or inspect a host adapter in a diagnostic tool.

## Availability in the engine

- Explicit directive `using ClassicUO;`
- Graphical client, Background session, Offline editor
- Assemblies `cuo.dll`

## Quick example · .cs

```csharp
using ClassicUO;

System.Console.WriteLine(typeof(HostBindings).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using ClassicUO;

Console.WriteLine(typeof(HostBindings).Assembly.GetName().Name);
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
