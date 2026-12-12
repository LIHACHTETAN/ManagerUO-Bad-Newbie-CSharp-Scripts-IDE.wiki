[Українська](CSharp-Using-System-IO-Ports) · [Русский](RU-CSharp-Using-System-IO-Ports) · [English](EN-CSharp-Using-System-IO-Ports) · [Deutsch](DE-CSharp-Using-System-IO-Ports) · [Français](FR-CSharp-Using-System-IO-Ports) · [Italiano](IT-CSharp-Using-System-IO-Ports) · [Español](ES-CSharp-Using-System-IO-Ports) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Ports) · [日本語](JA-CSharp-Using-System-IO-Ports) · [한국어](KO-CSharp-Using-System-IO-Ports)

# `using System.IO.Ports;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Konfiguriert den Zugriff auf serielle Geräte an COM-Ports.

Beispieltyp `SerialPort`.

## Wann verwenden

Richten Sie ein lokales serielles Gerät mit `SerialPort` ein und gleichen Sie Baudrate, Parität und weitere Parameter vor dem Öffnen mit der Gerätedokumentation ab.

## Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.IO.Ports;`
- Assemblys `System.IO.Ports.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.IO.Ports.dll`

## Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.IO.Ports;

System.Console.WriteLine(typeof(SerialPort).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.IO.Ports;
using System;

using var port = new SerialPort("COM1", 9600);
Console.WriteLine(port.BaudRate);
```

## Verwandte Themen

- [Microsoft Learn · System.IO.Ports](https://learn.microsoft.com/dotnet/api/system.io.ports?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
