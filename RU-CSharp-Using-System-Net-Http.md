[Українська](CSharp-Using-System-Net-Http) · [Русский](RU-CSharp-Using-System-Net-Http) · [English](EN-CSharp-Using-System-Net-Http) · [Deutsch](DE-CSharp-Using-System-Net-Http) · [Français](FR-CSharp-Using-System-Net-Http) · [Italiano](IT-CSharp-Using-System-Net-Http) · [Español](ES-CSharp-Using-System-Net-Http) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http) · [日本語](JA-CSharp-Using-System-Net-Http) · [한국어](KO-CSharp-Using-System-Net-Http)

# `using System.Net.Http;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

HTTP-запросы, ответы, отмена и потоковое чтение.

Основной тип `HttpClient`.

## Когда использовать

Соберите `HttpRequestMessage`, когда клиенту нужно задать метод, адрес или заголовки перед асинхронной отправкой через переиспользуемый `HttpClient`.

## Подключение в движке

- Явная директива `using System.Net.Http;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Http.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.Http.dll`

## Короткий пример · .cs

```csharp
using System.Net.Http;

System.Console.WriteLine(typeof(HttpClient).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Http;
using System;

using var request = new HttpRequestMessage(HttpMethod.Get, "https://example.invalid/status");
Console.WriteLine(request.Method);
```

## См. также

- [Microsoft Learn · System.Net.Http](https://learn.microsoft.com/dotnet/api/system.net.http?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
