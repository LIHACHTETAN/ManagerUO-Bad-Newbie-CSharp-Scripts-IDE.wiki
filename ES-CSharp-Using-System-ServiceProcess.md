[Українська](CSharp-Using-System-ServiceProcess) · [Русский](RU-CSharp-Using-System-ServiceProcess) · [English](EN-CSharp-Using-System-ServiceProcess) · [Deutsch](DE-CSharp-Using-System-ServiceProcess) · [Français](FR-CSharp-Using-System-ServiceProcess) · [Italiano](IT-CSharp-Using-System-ServiceProcess) · [Español](ES-CSharp-Using-System-ServiceProcess) · [繁體中文](ZH-TW-CSharp-Using-System-ServiceProcess) · [日本語](JA-CSharp-Using-System-ServiceProcess) · [한국어](KO-CSharp-Using-System-ServiceProcess)

# `using System.ServiceProcess;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Consulta servicios de Windows y expone interfaces para controlarlos.

Tipo representativo `ServiceController`.

## Cuándo usarlo

Usa `ServiceController` en una herramienta de administración de Windows para identificar un servicio por su nombre de sistema.

## Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.ServiceProcess;`
- Ensamblados `System.ServiceProcess.ServiceController.dll`
- El ensamblado reenvía tipos a otra DLL `System.Security.Permissions.dll`, `System.ServiceProcess.ServiceController.dll`

## Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.ServiceProcess;

System.Console.WriteLine(typeof(ServiceController).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.ServiceProcess;
using System;

using var service = new ServiceController("ExampleService");
Console.WriteLine(service.ServiceName);
```

## Temas relacionados

- [Microsoft Learn · System.ServiceProcess](https://learn.microsoft.com/dotnet/api/system.serviceprocess?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
