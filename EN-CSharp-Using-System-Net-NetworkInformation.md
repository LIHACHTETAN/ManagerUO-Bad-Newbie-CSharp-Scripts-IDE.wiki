[Українська](CSharp-Using-System-Net-NetworkInformation) · [Русский](RU-CSharp-Using-System-Net-NetworkInformation) · [English](EN-CSharp-Using-System-Net-NetworkInformation) · [Deutsch](DE-CSharp-Using-System-Net-NetworkInformation) · [Français](FR-CSharp-Using-System-Net-NetworkInformation) · [Italiano](IT-CSharp-Using-System-Net-NetworkInformation) · [Español](ES-CSharp-Using-System-Net-NetworkInformation) · [繁體中文](ZH-TW-CSharp-Using-System-Net-NetworkInformation) · [日本語](JA-CSharp-Using-System-Net-NetworkInformation) · [한국어](KO-CSharp-Using-System-Net-NetworkInformation)

# `using System.Net.NetworkInformation;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Models network-interface addresses and obtains local statistics.

Representative type `PhysicalAddress`.

## When to use it

Use `PhysicalAddress.Parse` to validate a known MAC address in a diagnostic tool and check the resulting byte length.

## Availability in the engine

- Explicit directive `using System.Net.NetworkInformation;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`
- Assembly forwards types to another DLL `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`, `System.Security.Permissions.dll`

## Quick example · .cs

```csharp
using System.Net.NetworkInformation;

System.Console.WriteLine(typeof(PhysicalAddress).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Net.NetworkInformation;
using System;

var local = PhysicalAddress.Parse("02-00-00-00-00-01");
Console.WriteLine(local.GetAddressBytes().Length);
```

## Related topics

- [Microsoft Learn · System.Net.NetworkInformation](https://learn.microsoft.com/dotnet/api/system.net.networkinformation?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
