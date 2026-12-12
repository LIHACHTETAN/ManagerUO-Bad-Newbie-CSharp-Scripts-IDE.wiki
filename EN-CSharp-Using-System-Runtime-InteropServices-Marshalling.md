[Українська](CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [English](EN-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-Marshalling)

# `using System.Runtime.InteropServices.Marshalling;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Configures how generated interop converts data across the native boundary.

Representative type `MarshalUsingAttribute`.

## When to use it

Use `MarshalUsingAttribute` when a native call parameter needs an explicit conversion, such as encoding a managed string to UTF-8.

## Availability in the engine

- Explicit directive `using System.Runtime.InteropServices.Marshalling;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- Assembly forwards types to another DLL `System.Private.CoreLib.dll`

## Quick example · .cs

```csharp
using System.Runtime.InteropServices.Marshalling;

System.Console.WriteLine(typeof(MarshalUsingAttribute).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Runtime.InteropServices.Marshalling;
using System;

var rule = new MarshalUsingAttribute(typeof(Utf8StringMarshaller));
Console.WriteLine(rule.NativeType?.Name);
```

## Related topics

- [Microsoft Learn · System.Runtime.InteropServices.Marshalling](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.marshalling?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
