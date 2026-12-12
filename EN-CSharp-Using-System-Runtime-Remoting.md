[Українська](CSharp-Using-System-Runtime-Remoting) · [Русский](RU-CSharp-Using-System-Runtime-Remoting) · [English](EN-CSharp-Using-System-Runtime-Remoting) · [Deutsch](DE-CSharp-Using-System-Runtime-Remoting) · [Français](FR-CSharp-Using-System-Runtime-Remoting) · [Italiano](IT-CSharp-Using-System-Runtime-Remoting) · [Español](ES-CSharp-Using-System-Runtime-Remoting) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Remoting) · [日本語](JA-CSharp-Using-System-Runtime-Remoting) · [한국어](KO-CSharp-Using-System-Runtime-Remoting)

# `using System.Runtime.Remoting;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Contains legacy compatibility types such as ObjectHandle.

Representative type `ObjectHandle`.

## When to use it

Use `ObjectHandle.Unwrap` in compatibility code whose older activation interface still returns a wrapped value.

## Availability in the engine

- Explicit directive `using System.Runtime.Remoting;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`
- Assembly forwards types to another DLL `System.Private.CoreLib.dll`

## Quick example · .cs

```csharp
using System.Runtime.Remoting;

System.Console.WriteLine(typeof(ObjectHandle).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Runtime.Remoting;
using System;

var handle = new ObjectHandle("hello");
Console.WriteLine(handle.Unwrap());
```

## Related topics

- [Microsoft Learn · System.Runtime.Remoting](https://learn.microsoft.com/dotnet/api/system.runtime.remoting?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
