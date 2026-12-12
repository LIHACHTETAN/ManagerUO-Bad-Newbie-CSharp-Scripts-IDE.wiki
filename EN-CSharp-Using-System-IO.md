[Українська](CSharp-Using-System-IO) · [Русский](RU-CSharp-Using-System-IO) · [English](EN-CSharp-Using-System-IO) · [Deutsch](DE-CSharp-Using-System-IO) · [Français](FR-CSharp-Using-System-IO) · [Italiano](IT-CSharp-Using-System-IO) · [Español](ES-CSharp-Using-System-IO) · [繁體中文](ZH-TW-CSharp-Using-System-IO) · [日本語](JA-CSharp-Using-System-IO) · [한국어](KO-CSharp-Using-System-IO)

# `using System.IO;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Reads and writes streams, files and directories.

Representative type `MemoryStream`.

## When to use it

Use `MemoryStream` when testing byte reads and writes through the same `Stream` interface your production code uses for files.

## Availability in the engine

- Explicit directive `using System.IO;`
- Graphical client, Background session, Offline editor
- Assemblies `System.IO.FileSystem.AccessControl.dll`, `System.IO.FileSystem.DriveInfo.dll`, `System.IO.FileSystem.Watcher.dll`, `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.IO.FileSystem.DriveInfo.dll`, `System.IO.FileSystem.Watcher.dll`, `System.IO.Packaging.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

## Quick example · .cs

```csharp
using System.IO;

System.Console.WriteLine(typeof(MemoryStream).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.IO;
using System;

using var stream = new MemoryStream();
stream.WriteByte(65);
stream.Position = 0;
Console.WriteLine(stream.ReadByte());
```

## Related topics

- [Microsoft Learn · System.IO](https://learn.microsoft.com/dotnet/api/system.io?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
