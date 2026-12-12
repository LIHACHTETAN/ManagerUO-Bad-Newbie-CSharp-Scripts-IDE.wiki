[Українська](CSharp-Using-System-IO-Ports) · [Русский](RU-CSharp-Using-System-IO-Ports) · [English](EN-CSharp-Using-System-IO-Ports) · [Deutsch](DE-CSharp-Using-System-IO-Ports) · [Français](FR-CSharp-Using-System-IO-Ports) · [Italiano](IT-CSharp-Using-System-IO-Ports) · [Español](ES-CSharp-Using-System-IO-Ports) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Ports) · [日本語](JA-CSharp-Using-System-IO-Ports) · [한국어](KO-CSharp-Using-System-IO-Ports)

# `using System.IO.Ports;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Configura l’accesso ai dispositivi seriali tramite porte COM.

Tipo rappresentativo `SerialPort`.

## Quando usarlo

Configura un dispositivo seriale locale con `SerialPort` e verifica baud rate, parità e altre impostazioni nella documentazione prima di aprire la porta.

## Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.IO.Ports;`
- Assembly `System.IO.Ports.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.IO.Ports.dll`

## Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.IO.Ports;

System.Console.WriteLine(typeof(SerialPort).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.IO.Ports;
using System;

using var port = new SerialPort("COM1", 9600);
Console.WriteLine(port.BaudRate);
```

## Argomenti correlati

- [Microsoft Learn · System.IO.Ports](https://learn.microsoft.com/dotnet/api/system.io.ports?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
