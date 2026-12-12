[Українська](CSharp-Using-System-Configuration-Provider) · [Русский](RU-CSharp-Using-System-Configuration-Provider) · [English](EN-CSharp-Using-System-Configuration-Provider) · [Deutsch](DE-CSharp-Using-System-Configuration-Provider) · [Français](FR-CSharp-Using-System-Configuration-Provider) · [Italiano](IT-CSharp-Using-System-Configuration-Provider) · [Español](ES-CSharp-Using-System-Configuration-Provider) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration-Provider) · [日本語](JA-CSharp-Using-System-Configuration-Provider) · [한국어](KO-CSharp-Using-System-Configuration-Provider)

# `using System.Configuration.Provider;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Legacy extensibility types for configuration provider registries.

Representative type `ProviderCollection`.

## When to use it

Build a named provider registry in maintenance code for an existing .NET configuration application.

## Availability in the engine

- Additional assembly reference required `using System.Configuration.Provider;`
- Assemblies `System.Configuration.ConfigurationManager.dll`
- Assembly forwards types to another DLL `System.Configuration.ConfigurationManager.dll`

## Quick example · .cs

An example for an external assembly requires the additional dependency in the bundled configuration.

```csharp
using System.Configuration.Provider;

System.Console.WriteLine(typeof(ProviderCollection).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Configuration.Provider;

var entries = new ProviderCollection();
Console.WriteLine(entries.Count);
```

## Related topics

- [Microsoft Learn · System.Configuration.Provider](https://learn.microsoft.com/dotnet/api/system.configuration.provider?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration.provider?view=dotnet-plat-ext-10.0`
