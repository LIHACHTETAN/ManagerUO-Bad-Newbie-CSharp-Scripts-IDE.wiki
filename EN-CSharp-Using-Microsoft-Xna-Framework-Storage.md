[Українська](CSharp-Using-Microsoft-Xna-Framework-Storage) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Storage) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Storage) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Storage) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Storage) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Storage)

# `using Microsoft.Xna.Framework.Storage;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

XNA-compatible storage devices and saved-data containers.

Representative type `StorageContainer`.

## When to use it

Check which API a port uses for its saves. Real storage access requires an initialized container.

## Availability in the engine

- Explicit directive `using Microsoft.Xna.Framework.Storage;`
- Graphical client, Background session, Offline editor
- Assemblies `FNA.dll`

## Quick example · .cs

```csharp
using Microsoft.Xna.Framework.Storage;

System.Console.WriteLine(typeof(StorageContainer).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using Microsoft.Xna.Framework.Storage;

Console.WriteLine(typeof(StorageContainer).FullName);
```

## Related topics

- [FNA](https://fna-xna.github.io/)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
