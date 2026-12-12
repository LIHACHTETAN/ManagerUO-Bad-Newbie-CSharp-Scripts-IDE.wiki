[Українська](CSharp-Using-System-ServiceProcess) · [Русский](RU-CSharp-Using-System-ServiceProcess) · [English](EN-CSharp-Using-System-ServiceProcess) · [Deutsch](DE-CSharp-Using-System-ServiceProcess) · [Français](FR-CSharp-Using-System-ServiceProcess) · [Italiano](IT-CSharp-Using-System-ServiceProcess) · [Español](ES-CSharp-Using-System-ServiceProcess) · [繁體中文](ZH-TW-CSharp-Using-System-ServiceProcess) · [日本語](JA-CSharp-Using-System-ServiceProcess) · [한국어](KO-CSharp-Using-System-ServiceProcess)

# `using System.ServiceProcess;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Queries Windows services and exposes service control interfaces.

Representative type `ServiceController`.

## When to use it

Use `ServiceController` when a Windows administration tool needs to identify an installed service by its system name.

## Availability in the engine

- Additional assembly reference required `using System.ServiceProcess;`
- Assemblies `System.ServiceProcess.ServiceController.dll`
- Assembly forwards types to another DLL `System.Security.Permissions.dll`, `System.ServiceProcess.ServiceController.dll`

## Quick example · .cs

An example for an external assembly requires the additional dependency in the bundled configuration.

```csharp
using System.ServiceProcess;

System.Console.WriteLine(typeof(ServiceController).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.ServiceProcess;
using System;

using var service = new ServiceController("ExampleService");
Console.WriteLine(service.ServiceName);
```

## Related topics

- [Microsoft Learn · System.ServiceProcess](https://learn.microsoft.com/dotnet/api/system.serviceprocess?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
