[Українська](CSharp-Using-System-IO-MemoryMappedFiles) · [Русский](RU-CSharp-Using-System-IO-MemoryMappedFiles) · [English](EN-CSharp-Using-System-IO-MemoryMappedFiles) · [Deutsch](DE-CSharp-Using-System-IO-MemoryMappedFiles) · [Français](FR-CSharp-Using-System-IO-MemoryMappedFiles) · [Italiano](IT-CSharp-Using-System-IO-MemoryMappedFiles) · [Español](ES-CSharp-Using-System-IO-MemoryMappedFiles) · [繁體中文](ZH-TW-CSharp-Using-System-IO-MemoryMappedFiles) · [日本語](JA-CSharp-Using-System-IO-MemoryMappedFiles) · [한국어](KO-CSharp-Using-System-IO-MemoryMappedFiles)

# `using System.IO.MemoryMappedFiles;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Maps a region into memory for indexed access to binary data.

Representative type `MemoryMappedFile`.

## When to use it

Use a mapped view to repeatedly access fields at known offsets in binary data, checking that the requested range fits the view.

## Availability in the engine

- Explicit directive `using System.IO.MemoryMappedFiles;`
- Graphical client, Background session, Offline editor
- Assemblies `System.IO.MemoryMappedFiles.dll`
- Assembly forwards types to another DLL `System.IO.MemoryMappedFiles.dll`

## Quick example · .cs

```csharp
using System.IO.MemoryMappedFiles;

System.Console.WriteLine(typeof(MemoryMappedFile).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.IO.MemoryMappedFiles;
using System;

using var map = MemoryMappedFile.CreateNew(null, 64);
using var view = map.CreateViewAccessor();
view.Write(0, 42);
Console.WriteLine(view.ReadInt32(0));
```

## Related topics

- [Microsoft Learn · System.IO.MemoryMappedFiles](https://learn.microsoft.com/dotnet/api/system.io.memorymappedfiles?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
