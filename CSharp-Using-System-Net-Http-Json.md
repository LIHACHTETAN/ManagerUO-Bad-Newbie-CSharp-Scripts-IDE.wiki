[Українська](CSharp-Using-System-Net-Http-Json) · [Русский](RU-CSharp-Using-System-Net-Http-Json) · [English](EN-CSharp-Using-System-Net-Http-Json) · [Deutsch](DE-CSharp-Using-System-Net-Http-Json) · [Français](FR-CSharp-Using-System-Net-Http-Json) · [Italiano](IT-CSharp-Using-System-Net-Http-Json) · [Español](ES-CSharp-Using-System-Net-Http-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Json) · [日本語](JA-CSharp-Using-System-Net-Http-Json) · [한국어](KO-CSharp-Using-System-Net-Http-Json)

# `using System.Net.Http.Json;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Серіалізація тіла HTTP-запиту й читання JSON-відповіді.

Основний тип `JsonContent`.

## Коли використовувати

Складіть `JsonContent.Create`, коли DTO потрібно перетворити на JSON-тіло HTTP-запиту й перевірити формат перед відправленням.

## Підключення в рушії

- Явна директива `using System.Net.Http.Json;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Http.Json.dll`

## Мінімальний приклад · .cs

```csharp
using System.Net.Http.Json;

System.Console.WriteLine(typeof(JsonContent).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.Http.Json;
using System;

using var content = JsonContent.Create(new { Count = 3 });
Console.WriteLine(await content.ReadAsStringAsync());
```

## Дивіться також

- [Microsoft Learn · System.Net.Http.Json](https://learn.microsoft.com/dotnet/api/system.net.http.json?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
