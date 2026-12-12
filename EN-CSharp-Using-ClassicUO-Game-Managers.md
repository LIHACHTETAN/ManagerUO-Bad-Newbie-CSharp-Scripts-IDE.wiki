[Українська](CSharp-Using-ClassicUO-Game-Managers) · [Русский](RU-CSharp-Using-ClassicUO-Game-Managers) · [English](EN-CSharp-Using-ClassicUO-Game-Managers) · [Deutsch](DE-CSharp-Using-ClassicUO-Game-Managers) · [Français](FR-CSharp-Using-ClassicUO-Game-Managers) · [Italiano](IT-CSharp-Using-ClassicUO-Game-Managers) · [Español](ES-CSharp-Using-ClassicUO-Game-Managers) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Game-Managers) · [日本語](JA-CSharp-Using-ClassicUO-Game-Managers) · [한국어](KO-CSharp-Using-ClassicUO-Game-Managers)

# `using ClassicUO.Game.Managers;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Client manager types for character selection history.

Representative type `LastCharacterInfo`.

## When to use it

Model a remembered character in a test fixture without updating stored profiles.

## Availability in the engine

- Explicit directive `using ClassicUO.Game.Managers;`
- Graphical client, Background session, Offline editor
- Assemblies `cuo.dll`

## Quick example · .cs

```csharp
using ClassicUO.Game.Managers;

System.Console.WriteLine(typeof(LastCharacterInfo).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using ClassicUO.Game.Managers;

var entry = new LastCharacterInfo { LastCharacterName = "Test Mage" };
Console.WriteLine(entry.LastCharacterName);
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
