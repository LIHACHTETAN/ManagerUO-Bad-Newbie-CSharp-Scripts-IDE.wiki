[Українська](CSharp-Using-System-Net-Http-Headers) · [Русский](RU-CSharp-Using-System-Net-Http-Headers) · [English](EN-CSharp-Using-System-Net-Http-Headers) · [Deutsch](DE-CSharp-Using-System-Net-Http-Headers) · [Français](FR-CSharp-Using-System-Net-Http-Headers) · [Italiano](IT-CSharp-Using-System-Net-Http-Headers) · [Español](ES-CSharp-Using-System-Net-Http-Headers) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Headers) · [日本語](JA-CSharp-Using-System-Net-Http-Headers) · [한국어](KO-CSharp-Using-System-Net-Http-Headers)

# `using System.Net.Http.Headers;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Читання й формування типізованих HTTP-заголовків.

Основний тип `MediaTypeHeaderValue`.

## Коли використовувати

Використовуйте `MediaTypeHeaderValue`, щоб окремо прочитати тип вмісту й кодування з отриманого `Content-Type`.

## Підключення в рушії

- Явна директива `using System.Net.Http.Headers;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Http.dll`
- Збірка перенаправляє типи до іншої DLL `System.Net.Http.dll`

## Мінімальний приклад · .cs

```csharp
using System.Net.Http.Headers;

System.Console.WriteLine(typeof(MediaTypeHeaderValue).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.Http.Headers;
using System;

var type = MediaTypeHeaderValue.Parse("application/json; charset=utf-8");
Console.WriteLine(type.CharSet);
```

## Дивіться також

- [Microsoft Learn · System.Net.Http.Headers](https://learn.microsoft.com/dotnet/api/system.net.http.headers?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
