[Українська](CSharp-Using-System-Security) · [Русский](RU-CSharp-Using-System-Security) · [English](EN-CSharp-Using-System-Security) · [Deutsch](DE-CSharp-Using-System-Security) · [Français](FR-CSharp-Using-System-Security) · [Italiano](IT-CSharp-Using-System-Security) · [Español](ES-CSharp-Using-System-Security) · [繁體中文](ZH-TW-CSharp-Using-System-Security) · [日本語](JA-CSharp-Using-System-Security) · [한국어](KO-CSharp-Using-System-Security)

# `using System.Security;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Contains shared security-related exceptions and historical trust contracts.

Representative type `SecurityException`.

## When to use it

Catch `SecurityException` when a library reports an access refusal that your application should surface or log.

## Availability in the engine

- Explicit directive `using System.Security;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- Assembly forwards types to another DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## Quick example · .cs

```csharp
using System.Security;

System.Console.WriteLine(typeof(SecurityException).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Security;
using System;

var error = new SecurityException("Example access refusal");
Console.WriteLine(error.Message);
```

## Related topics

- [Microsoft Learn · System.Security](https://learn.microsoft.com/dotnet/api/system.security?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
