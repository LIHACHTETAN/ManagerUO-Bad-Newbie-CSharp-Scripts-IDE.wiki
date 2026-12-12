[Українська](CSharp-Using-CUO_APINetPipes) · [Русский](RU-CSharp-Using-CUO_APINetPipes) · [English](EN-CSharp-Using-CUO_APINetPipes) · [Deutsch](DE-CSharp-Using-CUO_APINetPipes) · [Français](FR-CSharp-Using-CUO_APINetPipes) · [Italiano](IT-CSharp-Using-CUO_APINetPipes) · [Español](ES-CSharp-Using-CUO_APINetPipes) · [繁體中文](ZH-TW-CSharp-Using-CUO_APINetPipes) · [日本語](JA-CSharp-Using-CUO_APINetPipes) · [한국어](KO-CSharp-Using-CUO_APINetPipes)

# `using CUO_APINetPipes;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Names protocol building blocks of the internal client adapter pipe.

Representative type `PacketTypes`.

## When to use it

Check `PacketTypes` when maintaining both sides of the adapter's internal channel and verifying that their message types match.

## Availability in the engine

- Explicit directive `using CUO_APINetPipes;`
- Graphical client, Background session, Offline editor
- Assemblies `cuoapi.dll`

## Quick example · .cs

```csharp
using CUO_APINetPipes;

System.Console.WriteLine(typeof(PacketTypes).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using CUO_APINetPipes;
using System;

Console.WriteLine(typeof(PacketTypes).IsEnum);
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
