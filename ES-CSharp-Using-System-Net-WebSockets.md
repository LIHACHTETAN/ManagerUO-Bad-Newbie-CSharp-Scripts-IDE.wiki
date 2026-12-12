[Українська](CSharp-Using-System-Net-WebSockets) · [Русский](RU-CSharp-Using-System-Net-WebSockets) · [English](EN-CSharp-Using-System-Net-WebSockets) · [Deutsch](DE-CSharp-Using-System-Net-WebSockets) · [Français](FR-CSharp-Using-System-Net-WebSockets) · [Italiano](IT-CSharp-Using-System-Net-WebSockets) · [Español](ES-CSharp-Using-System-Net-WebSockets) · [繁體中文](ZH-TW-CSharp-Using-System-Net-WebSockets) · [日本語](JA-CSharp-Using-System-Net-WebSockets) · [한국어](KO-CSharp-Using-System-Net-WebSockets)

# `using System.Net.WebSockets;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Define sesiones, tramas y estados de cierre de WebSocket.

Tipo representativo `ClientWebSocket`.

## Cuándo usarlo

En un cliente de actualizaciones en directo, consulta `ClientWebSocket.State` para decidir si leer de la conexión bidireccional o cerrarla.

## Disponibilidad en el motor

- Directiva explícita `using System.Net.WebSockets;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`

## Ejemplo breve · .cs

```csharp
using System.Net.WebSockets;

System.Console.WriteLine(typeof(ClientWebSocket).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.WebSockets;
using System;

using var socket = new ClientWebSocket();
Console.WriteLine(socket.State);
```

## Temas relacionados

- [Microsoft Learn · System.Net.WebSockets](https://learn.microsoft.com/dotnet/api/system.net.websockets?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
