[Українська](CSharp-Using-System-Net-WebSockets) · [Русский](RU-CSharp-Using-System-Net-WebSockets) · [English](EN-CSharp-Using-System-Net-WebSockets) · [Deutsch](DE-CSharp-Using-System-Net-WebSockets) · [Français](FR-CSharp-Using-System-Net-WebSockets) · [Italiano](IT-CSharp-Using-System-Net-WebSockets) · [Español](ES-CSharp-Using-System-Net-WebSockets) · [繁體中文](ZH-TW-CSharp-Using-System-Net-WebSockets) · [日本語](JA-CSharp-Using-System-Net-WebSockets) · [한국어](KO-CSharp-Using-System-Net-WebSockets)

# `using System.Net.WebSockets;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Definisce sessioni, frame e stati di chiusura WebSocket.

Tipo rappresentativo `ClientWebSocket`.

## Quando usarlo

In un client di aggiornamenti in tempo reale, consulta `ClientWebSocket.State` per decidere se leggere dalla connessione bidirezionale o chiuderla.

## Disponibilità nel motore

- Direttiva esplicita `using System.Net.WebSockets;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`

## Esempio breve · .cs

```csharp
using System.Net.WebSockets;

System.Console.WriteLine(typeof(ClientWebSocket).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.WebSockets;
using System;

using var socket = new ClientWebSocket();
Console.WriteLine(socket.State);
```

## Argomenti correlati

- [Microsoft Learn · System.Net.WebSockets](https://learn.microsoft.com/dotnet/api/system.net.websockets?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
