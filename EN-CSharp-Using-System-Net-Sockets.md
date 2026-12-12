[Українська](CSharp-Using-System-Net-Sockets) · [Русский](RU-CSharp-Using-System-Net-Sockets) · [English](EN-CSharp-Using-System-Net-Sockets) · [Deutsch](DE-CSharp-Using-System-Net-Sockets) · [Français](FR-CSharp-Using-System-Net-Sockets) · [Italiano](IT-CSharp-Using-System-Net-Sockets) · [Español](ES-CSharp-Using-System-Net-Sockets) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Sockets) · [日本語](JA-CSharp-Using-System-Net-Sockets) · [한국어](KO-CSharp-Using-System-Net-Sockets)

# `using System.Net.Sockets;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Models transport endpoints and low-level socket clients or servers.

Representative type `Socket`.

## When to use it

Use `Socket` when implementing a protocol that needs explicit control over address family, stream type and TCP I/O.

## Availability in the engine

- Explicit directive `using System.Net.Sockets;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Net.Primitives.dll`, `System.Net.Sockets.dll`
- Assembly forwards types to another DLL `System.Net.Primitives.dll`, `System.Net.Sockets.dll`

## Quick example · .cs

```csharp
using System.Net.Sockets;

System.Console.WriteLine(typeof(Socket).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Net.Sockets;
using System;

using var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
Console.WriteLine(socket.SocketType);
```

## Related topics

- [Microsoft Learn · System.Net.Sockets](https://learn.microsoft.com/dotnet/api/system.net.sockets?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
