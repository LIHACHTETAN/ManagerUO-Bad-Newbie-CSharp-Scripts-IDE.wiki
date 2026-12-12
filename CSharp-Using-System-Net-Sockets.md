[Українська](CSharp-Using-System-Net-Sockets) · [Русский](RU-CSharp-Using-System-Net-Sockets) · [English](EN-CSharp-Using-System-Net-Sockets) · [Deutsch](DE-CSharp-Using-System-Net-Sockets) · [Français](FR-CSharp-Using-System-Net-Sockets) · [Italiano](IT-CSharp-Using-System-Net-Sockets) · [Español](ES-CSharp-Using-System-Net-Sockets) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Sockets) · [日本語](JA-CSharp-Using-System-Net-Sockets) · [한국어](KO-CSharp-Using-System-Net-Sockets)

# `using System.Net.Sockets;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Транспортні точки й низькорівневі мережеві сокети.

Основний тип `Socket`.

## Коли використовувати

Використовуйте `Socket`, коли протокол потребує явного керування сімейством адрес, типом потоку й синхронними або асинхронними операціями TCP.

## Підключення в рушії

- Явна директива `using System.Net.Sockets;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Primitives.dll`, `System.Net.Sockets.dll`
- Збірка перенаправляє типи до іншої DLL `System.Net.Primitives.dll`, `System.Net.Sockets.dll`

## Мінімальний приклад · .cs

```csharp
using System.Net.Sockets;

System.Console.WriteLine(typeof(Socket).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.Sockets;
using System;

using var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
Console.WriteLine(socket.SocketType);
```

## Дивіться також

- [Microsoft Learn · System.Net.Sockets](https://learn.microsoft.com/dotnet/api/system.net.sockets?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
