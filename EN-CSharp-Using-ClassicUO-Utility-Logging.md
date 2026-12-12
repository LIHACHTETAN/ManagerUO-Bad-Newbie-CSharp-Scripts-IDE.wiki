[Українська](CSharp-Using-ClassicUO-Utility-Logging) · [Русский](RU-CSharp-Using-ClassicUO-Utility-Logging) · [English](EN-CSharp-Using-ClassicUO-Utility-Logging) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility-Logging) · [Français](FR-CSharp-Using-ClassicUO-Utility-Logging) · [Italiano](IT-CSharp-Using-ClassicUO-Utility-Logging) · [Español](ES-CSharp-Using-ClassicUO-Utility-Logging) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility-Logging) · [日本語](JA-CSharp-Using-ClassicUO-Utility-Logging) · [한국어](KO-CSharp-Using-ClassicUO-Utility-Logging)

# `using ClassicUO.Utility.Logging;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Logger and level flags shared by the game client.

Representative type `LogTypes`.

## When to use it

Compose a diagnostic level mask and pass it to an existing logging integration.

## Availability in the engine

- Explicit directive `using ClassicUO.Utility.Logging;`
- Graphical client, Background session, Offline editor
- Assemblies `ClassicUO.Utility.dll`

## Quick example · .cs

```csharp
using ClassicUO.Utility.Logging;

System.Console.WriteLine(typeof(LogTypes).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using ClassicUO.Utility.Logging;

LogTypes severity = LogTypes.Warning | LogTypes.Error;
Console.WriteLine(severity.HasFlag(LogTypes.Error));
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
