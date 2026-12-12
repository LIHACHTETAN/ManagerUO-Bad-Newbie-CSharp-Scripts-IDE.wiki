[Українська](CSharp-Using-System-Security-Authentication) · [Русский](RU-CSharp-Using-System-Security-Authentication) · [English](EN-CSharp-Using-System-Security-Authentication) · [Deutsch](DE-CSharp-Using-System-Security-Authentication) · [Français](FR-CSharp-Using-System-Security-Authentication) · [Italiano](IT-CSharp-Using-System-Security-Authentication) · [Español](ES-CSharp-Using-System-Security-Authentication) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Authentication) · [日本語](JA-CSharp-Using-System-Security-Authentication) · [한국어](KO-CSharp-Using-System-Security-Authentication)

# `using System.Security.Authentication;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Винятки автентифікації й позначення протоколів TLS.

Основний тип `SslProtocols`.

## Коли використовувати

Залишайте `SslProtocols.None` у сучасному TLS-клієнті, коли вибір підтримуваної версії TLS має виконувати платформа за системною політикою.

## Підключення в рушії

- Явна директива `using System.Security.Authentication;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Збірка перенаправляє типи до іншої DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

## Мінімальний приклад · .cs

```csharp
using System.Security.Authentication;

System.Console.WriteLine(typeof(SslProtocols).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Security.Authentication;
using System;

var protocols = SslProtocols.None;
Console.WriteLine(protocols);
```

## Дивіться також

- [Microsoft Learn · System.Security.Authentication](https://learn.microsoft.com/dotnet/api/system.security.authentication?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
