[Українська](CSharp-Using-System-Security-Authentication) · [Русский](RU-CSharp-Using-System-Security-Authentication) · [English](EN-CSharp-Using-System-Security-Authentication) · [Deutsch](DE-CSharp-Using-System-Security-Authentication) · [Français](FR-CSharp-Using-System-Security-Authentication) · [Italiano](IT-CSharp-Using-System-Security-Authentication) · [Español](ES-CSharp-Using-System-Security-Authentication) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Authentication) · [日本語](JA-CSharp-Using-System-Security-Authentication) · [한국어](KO-CSharp-Using-System-Security-Authentication)

# `using System.Security.Authentication;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Исключения аутентификации и обозначения протоколов TLS.

Основной тип `SslProtocols`.

## Когда использовать

Оставляйте `SslProtocols.None` в современном TLS-клиенте, когда выбор поддерживаемой версии TLS должна выполнить платформа по системной политике.

## Подключение в движке

- Явная директива `using System.Security.Authentication;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Primitives.dll`, `System.Net.Security.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

## Короткий пример · .cs

```csharp
using System.Security.Authentication;

System.Console.WriteLine(typeof(SslProtocols).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Security.Authentication;
using System;

var protocols = SslProtocols.None;
Console.WriteLine(protocols);
```

## См. также

- [Microsoft Learn · System.Security.Authentication](https://learn.microsoft.com/dotnet/api/system.security.authentication?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
