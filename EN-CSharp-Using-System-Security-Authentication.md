[Українська](CSharp-Using-System-Security-Authentication) · [Русский](RU-CSharp-Using-System-Security-Authentication) · [English](EN-CSharp-Using-System-Security-Authentication) · [Deutsch](DE-CSharp-Using-System-Security-Authentication) · [Français](FR-CSharp-Using-System-Security-Authentication) · [Italiano](IT-CSharp-Using-System-Security-Authentication) · [Español](ES-CSharp-Using-System-Security-Authentication) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Authentication) · [日本語](JA-CSharp-Using-System-Security-Authentication) · [한국어](KO-CSharp-Using-System-Security-Authentication)

# `using System.Security.Authentication;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Defines authentication errors and protocol identifiers.

Representative type `SslProtocols`.

## When to use it

Use `SslProtocols.None` when a modern TLS client should let the platform negotiate the enabled TLS version according to its policy.

## Availability in the engine

- Explicit directive `using System.Security.Authentication;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Assembly forwards types to another DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

## Quick example · .cs

```csharp
using System.Security.Authentication;

System.Console.WriteLine(typeof(SslProtocols).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Security.Authentication;
using System;

var protocols = SslProtocols.None;
Console.WriteLine(protocols);
```

## Related topics

- [Microsoft Learn · System.Security.Authentication](https://learn.microsoft.com/dotnet/api/system.security.authentication?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
