[Українська](CSharp-Using-System-Net-Http-Headers) · [Русский](RU-CSharp-Using-System-Net-Http-Headers) · [English](EN-CSharp-Using-System-Net-Http-Headers) · [Deutsch](DE-CSharp-Using-System-Net-Http-Headers) · [Français](FR-CSharp-Using-System-Net-Http-Headers) · [Italiano](IT-CSharp-Using-System-Net-Http-Headers) · [Español](ES-CSharp-Using-System-Net-Http-Headers) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Headers) · [日本語](JA-CSharp-Using-System-Net-Http-Headers) · [한국어](KO-CSharp-Using-System-Net-Http-Headers)

# `using System.Net.Http.Headers;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Чтение и формирование типизированных HTTP-заголовков.

Основной тип `MediaTypeHeaderValue`.

## Когда использовать

Используйте `MediaTypeHeaderValue`, чтобы отдельно прочитать тип содержимого и кодировку из полученного `Content-Type`.

## Подключение в движке

- Явная директива `using System.Net.Http.Headers;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Http.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.Http.dll`

## Короткий пример · .cs

```csharp
using System.Net.Http.Headers;

System.Console.WriteLine(typeof(MediaTypeHeaderValue).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Http.Headers;
using System;

var type = MediaTypeHeaderValue.Parse("application/json; charset=utf-8");
Console.WriteLine(type.CharSet);
```

## См. также

- [Microsoft Learn · System.Net.Http.Headers](https://learn.microsoft.com/dotnet/api/system.net.http.headers?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
