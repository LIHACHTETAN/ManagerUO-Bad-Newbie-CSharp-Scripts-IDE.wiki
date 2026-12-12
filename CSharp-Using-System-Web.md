[Українська](CSharp-Using-System-Web) · [Русский](RU-CSharp-Using-System-Web) · [English](EN-CSharp-Using-System-Web) · [Deutsch](DE-CSharp-Using-System-Web) · [Français](FR-CSharp-Using-System-Web) · [Italiano](IT-CSharp-Using-System-Web) · [Español](ES-CSharp-Using-System-Web) · [繁體中文](ZH-TW-CSharp-Using-System-Web) · [日本語](JA-CSharp-Using-System-Web) · [한국어](KO-CSharp-Using-System-Web)

# `using System.Web;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Кодування URL, HTML й рядків запиту.

Основний тип `HttpUtility`.

## Коли використовувати

Використовуйте `HttpUtility.ParseQueryString`, коли старий або сумісний код має прочитати значення іменованого параметра з рядка запиту URL.

## Підключення в рушії

- Явна директива `using System.Web;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Web.HttpUtility.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Permissions.dll`, `System.Web.HttpUtility.dll`

## Мінімальний приклад · .cs

```csharp
using System.Web;

System.Console.WriteLine(typeof(HttpUtility).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Web;
using System;

var parsed = HttpUtility.ParseQueryString("page=2&sort=asc");
Console.WriteLine(parsed["page"]);
```

## Дивіться також

- [Microsoft Learn · System.Web](https://learn.microsoft.com/dotnet/api/system.web?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
