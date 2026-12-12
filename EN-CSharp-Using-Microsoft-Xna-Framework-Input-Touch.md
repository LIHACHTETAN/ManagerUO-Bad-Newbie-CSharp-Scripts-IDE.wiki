[Українська](CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Input-Touch)

# `using Microsoft.Xna.Framework.Input.Touch;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Touch contacts, gestures and touch device capability types.

Representative type `TouchLocationState`.

## When to use it

Handle transitions from touch press through movement to release in an input adapter.

## Availability in the engine

- Explicit directive `using Microsoft.Xna.Framework.Input.Touch;`
- Graphical client, Background session, Offline editor
- Assemblies `FNA.dll`

## Quick example · .cs

```csharp
using Microsoft.Xna.Framework.Input.Touch;

System.Console.WriteLine(typeof(TouchLocationState).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using Microsoft.Xna.Framework.Input.Touch;

TouchLocationState state = TouchLocationState.Pressed;
Console.WriteLine(state == TouchLocationState.Pressed);
```

## Related topics

- [FNA](https://fna-xna.github.io/)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
