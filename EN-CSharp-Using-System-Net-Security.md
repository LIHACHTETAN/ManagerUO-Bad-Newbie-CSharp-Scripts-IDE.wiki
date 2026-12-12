[Українська](CSharp-Using-System-Net-Security) · [Русский](RU-CSharp-Using-System-Net-Security) · [English](EN-CSharp-Using-System-Net-Security) · [Deutsch](DE-CSharp-Using-System-Net-Security) · [Français](FR-CSharp-Using-System-Net-Security) · [Italiano](IT-CSharp-Using-System-Net-Security) · [Español](ES-CSharp-Using-System-Net-Security) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Security) · [日本語](JA-CSharp-Using-System-Net-Security) · [한국어](KO-CSharp-Using-System-Net-Security)

# `using System.Net.Security;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Configures TLS and authentication of secured streams.

Representative type `SslClientAuthenticationOptions`.

## When to use it

Set the expected server DNS name in `SslClientAuthenticationOptions.TargetHost` when an application manages client TLS directly through `SslStream`.

## Availability in the engine

- Explicit directive `using System.Net.Security;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Assembly forwards types to another DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

## Quick example · .cs

```csharp
using System.Net.Security;

System.Console.WriteLine(typeof(SslClientAuthenticationOptions).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Net.Security;
using System;

var options = new SslClientAuthenticationOptions { TargetHost = "example.invalid" };
Console.WriteLine(options.TargetHost);
```

## Related topics

- [Microsoft Learn · System.Net.Security](https://learn.microsoft.com/dotnet/api/system.net.security?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
