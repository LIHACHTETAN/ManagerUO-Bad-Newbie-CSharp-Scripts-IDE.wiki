[Українська](CSharp-Using-ClassicUO-Game) · [Русский](RU-CSharp-Using-ClassicUO-Game) · [English](EN-CSharp-Using-ClassicUO-Game) · [Deutsch](DE-CSharp-Using-ClassicUO-Game) · [Français](FR-CSharp-Using-ClassicUO-Game) · [Italiano](IT-CSharp-Using-ClassicUO-Game) · [Español](ES-CSharp-Using-ClassicUO-Game) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Game) · [日本語](JA-CSharp-Using-ClassicUO-Game) · [한국어](KO-CSharp-Using-ClassicUO-Game)

# `using ClassicUO.Game;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Public client types for game-world integration. UltimaLive handles dynamic map integration.

Representative type `UltimaLive`.

## When to use it

Read the current dynamic-map integration flag for a client status report.

## Availability in the engine

- Explicit directive `using ClassicUO.Game;`
- Graphical client, Background session, Offline editor
- Assemblies `cuo.dll`

## Quick example · .cs

```csharp
using ClassicUO.Game;

System.Console.WriteLine(typeof(UltimaLive).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using ClassicUO.Game;

Console.WriteLine(UltimaLive.UltimaLiveActive);
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
