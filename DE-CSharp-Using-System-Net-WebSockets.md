[Українська](CSharp-Using-System-Net-WebSockets) · [Русский](RU-CSharp-Using-System-Net-WebSockets) · [English](EN-CSharp-Using-System-Net-WebSockets) · [Deutsch](DE-CSharp-Using-System-Net-WebSockets) · [Français](FR-CSharp-Using-System-Net-WebSockets) · [Italiano](IT-CSharp-Using-System-Net-WebSockets) · [Español](ES-CSharp-Using-System-Net-WebSockets) · [繁體中文](ZH-TW-CSharp-Using-System-Net-WebSockets) · [日本語](JA-CSharp-Using-System-Net-WebSockets) · [한국어](KO-CSharp-Using-System-Net-WebSockets)

# `using System.Net.WebSockets;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Definiert WebSocket-Sitzungen, Frames und Zustände beim Schließen.

Beispieltyp `ClientWebSocket`.

## Wann verwenden

Prüfen Sie bei Live-Updates `ClientWebSocket.State`, um zu entscheiden, ob Sie aus der bidirektionalen Verbindung lesen oder sie schließen.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Net.WebSockets;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Net.WebSockets;

System.Console.WriteLine(typeof(ClientWebSocket).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Net.WebSockets;
using System;

using var socket = new ClientWebSocket();
Console.WriteLine(socket.State);
```

## Verwandte Themen

- [Microsoft Learn · System.Net.WebSockets](https://learn.microsoft.com/dotnet/api/system.net.websockets?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
