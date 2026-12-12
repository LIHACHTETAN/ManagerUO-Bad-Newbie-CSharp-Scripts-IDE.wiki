[Українська](CSharp-Using-System-Net) · [Русский](RU-CSharp-Using-System-Net) · [English](EN-CSharp-Using-System-Net) · [Deutsch](DE-CSharp-Using-System-Net) · [Français](FR-CSharp-Using-System-Net) · [Italiano](IT-CSharp-Using-System-Net) · [Español](ES-CSharp-Using-System-Net) · [繁體中文](ZH-TW-CSharp-Using-System-Net) · [日本語](JA-CSharp-Using-System-Net) · [한국어](KO-CSharp-Using-System-Net)

# `using System.Net;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Represents IP addresses, endpoints, cookies and connection configuration.

Representative type `IPAddress`.

## When to use it

Choose `IPAddress.Loopback` and a port in an `IPEndPoint` when configuring a test service that should accept only local connections.

## Availability in the engine

- Explicit directive `using System.Net;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## Quick example · .cs

```csharp
using System.Net;

System.Console.WriteLine(typeof(IPAddress).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Net;
using System;

var endpoint = new IPEndPoint(IPAddress.Loopback, 8080);
Console.WriteLine(endpoint.Port);
```

## Related topics

- [Microsoft Learn · System.Net](https://learn.microsoft.com/dotnet/api/system.net?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
