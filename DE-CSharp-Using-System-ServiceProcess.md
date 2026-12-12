[Українська](CSharp-Using-System-ServiceProcess) · [Русский](RU-CSharp-Using-System-ServiceProcess) · [English](EN-CSharp-Using-System-ServiceProcess) · [Deutsch](DE-CSharp-Using-System-ServiceProcess) · [Français](FR-CSharp-Using-System-ServiceProcess) · [Italiano](IT-CSharp-Using-System-ServiceProcess) · [Español](ES-CSharp-Using-System-ServiceProcess) · [繁體中文](ZH-TW-CSharp-Using-System-ServiceProcess) · [日本語](JA-CSharp-Using-System-ServiceProcess) · [한국어](KO-CSharp-Using-System-ServiceProcess)

# `using System.ServiceProcess;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Fragt Windows-Dienste ab und stellt Schnittstellen zu ihrer Steuerung bereit.

Beispieltyp `ServiceController`.

## Wann verwenden

Ermitteln Sie mit `ServiceController` in einem Windows-Verwaltungswerkzeug einen installierten Dienst anhand seines Systemnamens.

## Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.ServiceProcess;`
- Assemblys `System.ServiceProcess.ServiceController.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.Permissions.dll`, `System.ServiceProcess.ServiceController.dll`

## Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.ServiceProcess;

System.Console.WriteLine(typeof(ServiceController).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.ServiceProcess;
using System;

using var service = new ServiceController("ExampleService");
Console.WriteLine(service.ServiceName);
```

## Verwandte Themen

- [Microsoft Learn · System.ServiceProcess](https://learn.microsoft.com/dotnet/api/system.serviceprocess?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
