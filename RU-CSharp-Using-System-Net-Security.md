[Українська](CSharp-Using-System-Net-Security) · [Русский](RU-CSharp-Using-System-Net-Security) · [English](EN-CSharp-Using-System-Net-Security) · [Deutsch](DE-CSharp-Using-System-Net-Security) · [Français](FR-CSharp-Using-System-Net-Security) · [Italiano](IT-CSharp-Using-System-Net-Security) · [Español](ES-CSharp-Using-System-Net-Security) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Security) · [日本語](JA-CSharp-Using-System-Net-Security) · [한국어](KO-CSharp-Using-System-Net-Security)

# `using System.Net.Security;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Настройка TLS и аутентификации защищённых потоков.

Основной тип `SslClientAuthenticationOptions`.

## Когда использовать

Задавайте ожидаемое DNS-имя сервера в `SslClientAuthenticationOptions.TargetHost`, когда приложение само управляет клиентским TLS через `SslStream`.

## Подключение в движке

- Явная директива `using System.Net.Security;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

## Короткий пример · .cs

```csharp
using System.Net.Security;

System.Console.WriteLine(typeof(SslClientAuthenticationOptions).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Security;
using System;

var options = new SslClientAuthenticationOptions { TargetHost = "example.invalid" };
Console.WriteLine(options.TargetHost);
```

## См. также

- [Microsoft Learn · System.Net.Security](https://learn.microsoft.com/dotnet/api/system.net.security?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
