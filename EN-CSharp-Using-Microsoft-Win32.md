[Українська](CSharp-Using-Microsoft-Win32) · [Русский](RU-CSharp-Using-Microsoft-Win32) · [English](EN-CSharp-Using-Microsoft-Win32) · [Deutsch](DE-CSharp-Using-Microsoft-Win32) · [Français](FR-CSharp-Using-Microsoft-Win32) · [Italiano](IT-CSharp-Using-Microsoft-Win32) · [Español](ES-CSharp-Using-Microsoft-Win32) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Win32) · [日本語](JA-CSharp-Using-Microsoft-Win32) · [한국어](KO-CSharp-Using-Microsoft-Win32)

# `using Microsoft.Win32;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Windows registry keys, hives and view selection.

Representative type `RegistryHive`.

## When to use it

Specify which registry hive configuration belongs to in a Windows tool. The example examines the enum.

## Availability in the engine

- Explicit directive `using Microsoft.Win32;`
- Graphical client, Background session, Offline editor
- Assemblies `Microsoft.Win32.Registry.dll`
- Assembly forwards types to another DLL `Microsoft.Win32.Registry.dll`, `Microsoft.Win32.SystemEvents.dll`

## Quick example · .cs

```csharp
using Microsoft.Win32;

System.Console.WriteLine(typeof(RegistryHive).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using Microsoft.Win32;

if (OperatingSystem.IsWindows())
{
    RegistryHive scope = RegistryHive.CurrentUser;
    Console.WriteLine(scope);
}
```

## Related topics

- [Microsoft Learn · Microsoft.Win32](https://learn.microsoft.com/dotnet/api/microsoft.win32?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32?view=net-10.0`
