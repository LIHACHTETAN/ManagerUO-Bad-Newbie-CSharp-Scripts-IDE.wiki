[Українська](CSharp-Using-ClassicUO-Utility-Platforms) · [Русский](RU-CSharp-Using-ClassicUO-Utility-Platforms) · [English](EN-CSharp-Using-ClassicUO-Utility-Platforms) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility-Platforms) · [Français](FR-CSharp-Using-ClassicUO-Utility-Platforms) · [Italiano](IT-CSharp-Using-ClassicUO-Utility-Platforms) · [Español](ES-CSharp-Using-ClassicUO-Utility-Platforms) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility-Platforms) · [日本語](JA-CSharp-Using-ClassicUO-Utility-Platforms) · [한국어](KO-CSharp-Using-ClassicUO-Utility-Platforms)

# `using ClassicUO.Utility.Platforms;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Platform detection and operating-system integration types for the client.

Representative type `PlatformHelper`.

## When to use it

Select a platform-specific client feature or describe the platform in a local diagnostic.

## Availability in the engine

- Explicit directive `using ClassicUO.Utility.Platforms;`
- Graphical client, Background session, Offline editor
- Assemblies `ClassicUO.Utility.dll`

## Quick example · .cs

```csharp
using ClassicUO.Utility.Platforms;

System.Console.WriteLine(typeof(PlatformHelper).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using ClassicUO.Utility.Platforms;

Console.WriteLine(PlatformHelper.IsWindows ? "Windows" : "Other platform");
```

## Related topics

- [UO API](EN-Runtime-API-Alphabetical-Index)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
