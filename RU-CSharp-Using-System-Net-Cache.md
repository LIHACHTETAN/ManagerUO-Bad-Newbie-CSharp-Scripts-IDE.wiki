[Українська](CSharp-Using-System-Net-Cache) · [Русский](RU-CSharp-Using-System-Net-Cache) · [English](EN-CSharp-Using-System-Net-Cache) · [Deutsch](DE-CSharp-Using-System-Net-Cache) · [Français](FR-CSharp-Using-System-Net-Cache) · [Italiano](IT-CSharp-Using-System-Net-Cache) · [Español](ES-CSharp-Using-System-Net-Cache) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Cache) · [日本語](JA-CSharp-Using-System-Net-Cache) · [한국어](KO-CSharp-Using-System-Net-Cache)

# `using System.Net.Cache;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Политики кэширования старого API WebRequest.

Основной тип `HttpRequestCachePolicy`.

## Когда использовать

В старом коде с `WebRequest` используйте `HttpRequestCachePolicy`, чтобы при диагностике проверить режим повторной загрузки ресурса.

## Подключение в движке

- Явная директива `using System.Net.Cache;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Primitives.dll`, `System.Net.Requests.dll`
- Сборка перенаправляет типы в другую DLL `System.Net.Primitives.dll`, `System.Net.Requests.dll`

## Короткий пример · .cs

```csharp
using System.Net.Cache;

System.Console.WriteLine(typeof(HttpRequestCachePolicy).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Cache;
using System;

var policy = new HttpRequestCachePolicy(HttpRequestCacheLevel.Reload);
Console.WriteLine(policy.Level);
```

## См. также

- [Microsoft Learn · System.Net.Cache](https://learn.microsoft.com/dotnet/api/system.net.cache?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
