[Українська](CSharp-Using-System-Net-ServerSentEvents) · [Русский](RU-CSharp-Using-System-Net-ServerSentEvents) · [English](EN-CSharp-Using-System-Net-ServerSentEvents) · [Deutsch](DE-CSharp-Using-System-Net-ServerSentEvents) · [Français](FR-CSharp-Using-System-Net-ServerSentEvents) · [Italiano](IT-CSharp-Using-System-Net-ServerSentEvents) · [Español](ES-CSharp-Using-System-Net-ServerSentEvents) · [繁體中文](ZH-TW-CSharp-Using-System-Net-ServerSentEvents) · [日本語](JA-CSharp-Using-System-Net-ServerSentEvents) · [한국어](KO-CSharp-Using-System-Net-ServerSentEvents)

# `using System.Net.ServerSentEvents;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Читання й формування потоку подій Server-Sent Events.

Основний тип `SseParser`.

## Коли використовувати

Використовуйте `SseParser`, коли сервер повертає довгий текстовий потік `text/event-stream`, а клієнт має обробляти завершені події по одній.

## Підключення в рушії

- Явна директива `using System.Net.ServerSentEvents;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.ServerSentEvents.dll`

## Мінімальний приклад · .cs

```csharp
using System.Net.ServerSentEvents;

System.Console.WriteLine(typeof(SseParser).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.ServerSentEvents;
using System;

using var stream = new System.IO.MemoryStream("data: ready\n\n"u8.ToArray());
foreach (var item in SseParser.Create(stream).Enumerate())
    Console.WriteLine(item.Data);
```

## Дивіться також

- [Microsoft Learn · System.Net.ServerSentEvents](https://learn.microsoft.com/dotnet/api/system.net.serversentevents?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
