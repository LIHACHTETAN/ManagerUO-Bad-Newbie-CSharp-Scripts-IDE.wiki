[Українська](CSharp-Using-System-Net-Security) · [Русский](RU-CSharp-Using-System-Net-Security) · [English](EN-CSharp-Using-System-Net-Security) · [Deutsch](DE-CSharp-Using-System-Net-Security) · [Français](FR-CSharp-Using-System-Net-Security) · [Italiano](IT-CSharp-Using-System-Net-Security) · [Español](ES-CSharp-Using-System-Net-Security) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Security) · [日本語](JA-CSharp-Using-System-Net-Security) · [한국어](KO-CSharp-Using-System-Net-Security)

# `using System.Net.Security;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Налаштування TLS й автентифікації захищених потоків.

Основний тип `SslClientAuthenticationOptions`.

## Коли використовувати

Задавайте справжнє очікуване DNS-ім’я сервера в `SslClientAuthenticationOptions.TargetHost`, коли застосунок сам керує клієнтським TLS через `SslStream`.

## Підключення в рушії

- Явна директива `using System.Net.Security;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Збірка перенаправляє типи до іншої DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

## Мінімальний приклад · .cs

```csharp
using System.Net.Security;

System.Console.WriteLine(typeof(SslClientAuthenticationOptions).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.Security;
using System;

var options = new SslClientAuthenticationOptions { TargetHost = "example.invalid" };
Console.WriteLine(options.TargetHost);
```

## Дивіться також

- [Microsoft Learn · System.Net.Security](https://learn.microsoft.com/dotnet/api/system.net.security?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
