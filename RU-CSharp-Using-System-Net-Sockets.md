[Українська](CSharp-Using-System-Net-Sockets) · [Русский](RU-CSharp-Using-System-Net-Sockets) · [English](EN-CSharp-Using-System-Net-Sockets) · [Deutsch](DE-CSharp-Using-System-Net-Sockets) · [Français](FR-CSharp-Using-System-Net-Sockets) · [Italiano](IT-CSharp-Using-System-Net-Sockets) · [Español](ES-CSharp-Using-System-Net-Sockets) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Sockets) · [日本語](JA-CSharp-Using-System-Net-Sockets) · [한국어](KO-CSharp-Using-System-Net-Sockets)

# `using System.Net.Sockets;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Транспортные точки и низкоуровневые сетевые сокеты.

Основной тип `Socket`.

## Когда использовать

Используйте `Socket`, когда протоколу нужно явное управление семейством адресов, типом потока и синхронными или асинхронными операциями TCP.

## Подключение в движке

- Явная директива `using System.Net.Sockets;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Primitives.dll`, `System.Net.Sockets.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.Primitives.dll`, `System.Net.Sockets.dll`

## Короткий пример · .cs

```csharp
using System.Net.Sockets;

System.Console.WriteLine(typeof(Socket).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Sockets;
using System;

using var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
Console.WriteLine(socket.SocketType);
```

## См. также

- [Microsoft Learn · System.Net.Sockets](https://learn.microsoft.com/dotnet/api/system.net.sockets?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
