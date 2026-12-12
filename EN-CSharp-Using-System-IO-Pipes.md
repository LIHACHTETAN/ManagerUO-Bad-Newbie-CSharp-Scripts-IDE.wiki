[Українська](CSharp-Using-System-IO-Pipes) · [Русский](RU-CSharp-Using-System-IO-Pipes) · [English](EN-CSharp-Using-System-IO-Pipes) · [Deutsch](DE-CSharp-Using-System-IO-Pipes) · [Français](FR-CSharp-Using-System-IO-Pipes) · [Italiano](IT-CSharp-Using-System-IO-Pipes) · [Español](ES-CSharp-Using-System-IO-Pipes) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Pipes) · [日本語](JA-CSharp-Using-System-IO-Pipes) · [한국어](KO-CSharp-Using-System-IO-Pipes)

# `using System.IO.Pipes;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Exposes anonymous and named pipes for local process communication.

Representative type `NamedPipeClientStream`.

## When to use it

Use `NamedPipeClientStream` when a client process connects to a local service under an agreed pipe name.

## Availability in the engine

- Explicit directive `using System.IO.Pipes;`
- Graphical client, Background session, Offline editor
- Assemblies `System.IO.Pipes.dll`
- Assembly forwards types to another DLL `System.IO.Pipes.AccessControl.dll`, `System.IO.Pipes.dll`

## Quick example · .cs

```csharp
using System.IO.Pipes;

System.Console.WriteLine(typeof(NamedPipeClientStream).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.IO.Pipes;
using System;

using var connection = new NamedPipeClientStream(".", "example-pipe");
Console.WriteLine(connection.IsConnected);
```

## Related topics

- [Microsoft Learn · System.IO.Pipes](https://learn.microsoft.com/dotnet/api/system.io.pipes?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
