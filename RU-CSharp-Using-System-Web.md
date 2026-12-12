[Українська](CSharp-Using-System-Web) · [Русский](RU-CSharp-Using-System-Web) · [English](EN-CSharp-Using-System-Web) · [Deutsch](DE-CSharp-Using-System-Web) · [Français](FR-CSharp-Using-System-Web) · [Italiano](IT-CSharp-Using-System-Web) · [Español](ES-CSharp-Using-System-Web) · [繁體中文](ZH-TW-CSharp-Using-System-Web) · [日本語](JA-CSharp-Using-System-Web) · [한국어](KO-CSharp-Using-System-Web)

# `using System.Web;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Кодирование URL, HTML и строк запроса.

Основной тип `HttpUtility`.

## Когда использовать

Используйте `HttpUtility.ParseQueryString`, когда старый код или слой совместимости должен прочитать значение именованного параметра из строки запроса URL.

## Подключение в движке

- Явная директива `using System.Web;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Web.HttpUtility.dll`
- Сборка перенаправляет типы в другую DLL `System.Security.Permissions.dll`, `System.Web.HttpUtility.dll`

## Короткий пример · .cs

```csharp
using System.Web;

System.Console.WriteLine(typeof(HttpUtility).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Web;
using System;

var parsed = HttpUtility.ParseQueryString("page=2&sort=asc");
Console.WriteLine(parsed["page"]);
```

## См. также

- [Microsoft Learn · System.Web](https://learn.microsoft.com/dotnet/api/system.web?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
