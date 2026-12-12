[Українська](CSharp-Using-System-ServiceProcess) · [Русский](RU-CSharp-Using-System-ServiceProcess) · [English](EN-CSharp-Using-System-ServiceProcess) · [Deutsch](DE-CSharp-Using-System-ServiceProcess) · [Français](FR-CSharp-Using-System-ServiceProcess) · [Italiano](IT-CSharp-Using-System-ServiceProcess) · [Español](ES-CSharp-Using-System-ServiceProcess) · [繁體中文](ZH-TW-CSharp-Using-System-ServiceProcess) · [日本語](JA-CSharp-Using-System-ServiceProcess) · [한국어](KO-CSharp-Using-System-ServiceProcess)

# `using System.ServiceProcess;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Interroga i servizi Windows e fornisce interfacce per controllarli.

Tipo rappresentativo `ServiceController`.

## Quando usarlo

Usa `ServiceController` in uno strumento di amministrazione Windows per individuare un servizio installato dal nome di sistema.

## Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.ServiceProcess;`
- Assembly `System.ServiceProcess.ServiceController.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.Permissions.dll`, `System.ServiceProcess.ServiceController.dll`

## Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.ServiceProcess;

System.Console.WriteLine(typeof(ServiceController).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.ServiceProcess;
using System;

using var service = new ServiceController("ExampleService");
Console.WriteLine(service.ServiceName);
```

## Argomenti correlati

- [Microsoft Learn · System.ServiceProcess](https://learn.microsoft.com/dotnet/api/system.serviceprocess?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
