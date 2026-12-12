[Українська](CSharp-Using-System-Net-Sockets) · [Русский](RU-CSharp-Using-System-Net-Sockets) · [English](EN-CSharp-Using-System-Net-Sockets) · [Deutsch](DE-CSharp-Using-System-Net-Sockets) · [Français](FR-CSharp-Using-System-Net-Sockets) · [Italiano](IT-CSharp-Using-System-Net-Sockets) · [Español](ES-CSharp-Using-System-Net-Sockets) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Sockets) · [日本語](JA-CSharp-Using-System-Net-Sockets) · [한국어](KO-CSharp-Using-System-Net-Sockets)

# `using System.Net.Sockets;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Modela puntos de conexión de transporte y clientes o servidores de sockets de bajo nivel.

Tipo representativo `Socket`.

## Cuándo usarlo

Usa `Socket` para un protocolo que requiera control explícito sobre familia de direcciones, tipo de flujo y E/S de TCP.

## Disponibilidad en el motor

- Directiva explícita `using System.Net.Sockets;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Primitives.dll`, `System.Net.Sockets.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.Primitives.dll`, `System.Net.Sockets.dll`

## Ejemplo breve · .cs

```csharp
using System.Net.Sockets;

System.Console.WriteLine(typeof(Socket).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.Sockets;
using System;

using var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
Console.WriteLine(socket.SocketType);
```

## Temas relacionados

- [Microsoft Learn · System.Net.Sockets](https://learn.microsoft.com/dotnet/api/system.net.sockets?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
