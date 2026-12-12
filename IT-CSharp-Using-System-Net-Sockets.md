[Українська](CSharp-Using-System-Net-Sockets) · [Русский](RU-CSharp-Using-System-Net-Sockets) · [English](EN-CSharp-Using-System-Net-Sockets) · [Deutsch](DE-CSharp-Using-System-Net-Sockets) · [Français](FR-CSharp-Using-System-Net-Sockets) · [Italiano](IT-CSharp-Using-System-Net-Sockets) · [Español](ES-CSharp-Using-System-Net-Sockets) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Sockets) · [日本語](JA-CSharp-Using-System-Net-Sockets) · [한국어](KO-CSharp-Using-System-Net-Sockets)

# `using System.Net.Sockets;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Rappresenta gli endpoint di trasporto e i client o server a basso livello basati su socket.

Tipo rappresentativo `Socket`.

## Quando usarlo

Usa `Socket` per un protocollo che richiede controllo esplicito su famiglia di indirizzi, tipo di flusso e I/O TCP.

## Disponibilità nel motore

- Direttiva esplicita `using System.Net.Sockets;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Primitives.dll`, `System.Net.Sockets.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.Primitives.dll`, `System.Net.Sockets.dll`

## Esempio breve · .cs

```csharp
using System.Net.Sockets;

System.Console.WriteLine(typeof(Socket).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Sockets;
using System;

using var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
Console.WriteLine(socket.SocketType);
```

## Argomenti correlati

- [Microsoft Learn · System.Net.Sockets](https://learn.microsoft.com/dotnet/api/system.net.sockets?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
