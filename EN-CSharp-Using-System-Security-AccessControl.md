[Українська](CSharp-Using-System-Security-AccessControl) · [Русский](RU-CSharp-Using-System-Security-AccessControl) · [English](EN-CSharp-Using-System-Security-AccessControl) · [Deutsch](DE-CSharp-Using-System-Security-AccessControl) · [Français](FR-CSharp-Using-System-Security-AccessControl) · [Italiano](IT-CSharp-Using-System-Security-AccessControl) · [Español](ES-CSharp-Using-System-Security-AccessControl) · [繁體中文](ZH-TW-CSharp-Using-System-Security-AccessControl) · [日本語](JA-CSharp-Using-System-Security-AccessControl) · [한국어](KO-CSharp-Using-System-Security-AccessControl)

# `using System.Security.AccessControl;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Models Windows access control lists, rules and access rights.

Representative type `AccessControlType`.

## When to use it

Choose an `AccessControlType` when a Windows access rule needs to express an allow or deny decision for a particular account.

## Availability in the engine

- Explicit directive `using System.Security.AccessControl;`
- Graphical client, Background session, Offline editor
- Assemblies `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`
- Assembly forwards types to another DLL `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`

## Quick example · .cs

```csharp
using System.Security.AccessControl;

System.Console.WriteLine(typeof(AccessControlType).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Security.AccessControl;
using System;

var access = AccessControlType.Allow;
Console.WriteLine(access);
```

## Related topics

- [Microsoft Learn · System.Security.AccessControl](https://learn.microsoft.com/dotnet/api/system.security.accesscontrol?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
