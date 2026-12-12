[Українська](CSharp-Using-System-Net-Sockets) · [Русский](RU-CSharp-Using-System-Net-Sockets) · [English](EN-CSharp-Using-System-Net-Sockets) · [Deutsch](DE-CSharp-Using-System-Net-Sockets) · [Français](FR-CSharp-Using-System-Net-Sockets) · [Italiano](IT-CSharp-Using-System-Net-Sockets) · [Español](ES-CSharp-Using-System-Net-Sockets) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Sockets) · [日本語](JA-CSharp-Using-System-Net-Sockets) · [한국어](KO-CSharp-Using-System-Net-Sockets)

# `using System.Net.Sockets;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Modelliert Transportendpunkte und systemnahe Socket-Clients oder -Server.

Beispieltyp `Socket`.

## Wann verwenden

Verwenden Sie `Socket` für ein Protokoll mit expliziter Steuerung von Adressfamilie, Streamtyp und TCP-Ein- und -Ausgabe.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.Sockets;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.Primitives.dll`, `System.Net.Sockets.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.Primitives.dll`, `System.Net.Sockets.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Net.Sockets;

System.Console.WriteLine(typeof(Socket).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.Sockets;
using System;

using var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
Console.WriteLine(socket.SocketType);
```

## Verwandte Themen

- [Microsoft Learn · System.Net.Sockets](https://learn.microsoft.com/dotnet/api/system.net.sockets?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
