[Українська](CSharp-Using-System-Net) · [Русский](RU-CSharp-Using-System-Net) · [English](EN-CSharp-Using-System-Net) · [Deutsch](DE-CSharp-Using-System-Net) · [Français](FR-CSharp-Using-System-Net) · [Italiano](IT-CSharp-Using-System-Net) · [Español](ES-CSharp-Using-System-Net) · [繁體中文](ZH-TW-CSharp-Using-System-Net) · [日本語](JA-CSharp-Using-System-Net) · [한국어](KO-CSharp-Using-System-Net)

# `using System.Net;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

IP-адреса, сетевые точки и параметры соединения.

Основной тип `IPAddress`.

## Когда использовать

Когда локальная служба должна быть доступна только с этого компьютера, задайте `IPAddress.Loopback` и нужный порт в `IPEndPoint`.

## Подключение в движке

- Явная директива `using System.Net;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## Короткий пример · .cs

```csharp
using System.Net;

System.Console.WriteLine(typeof(IPAddress).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net;
using System;

var endpoint = new IPEndPoint(IPAddress.Loopback, 8080);
Console.WriteLine(endpoint.Port);
```

## См. также

- [Microsoft Learn · System.Net](https://learn.microsoft.com/dotnet/api/system.net?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
