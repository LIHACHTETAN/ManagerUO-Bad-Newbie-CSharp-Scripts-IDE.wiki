[Українська](CSharp-Using-System-Net-ServerSentEvents) · [Русский](RU-CSharp-Using-System-Net-ServerSentEvents) · [English](EN-CSharp-Using-System-Net-ServerSentEvents) · [Deutsch](DE-CSharp-Using-System-Net-ServerSentEvents) · [Français](FR-CSharp-Using-System-Net-ServerSentEvents) · [Italiano](IT-CSharp-Using-System-Net-ServerSentEvents) · [Español](ES-CSharp-Using-System-Net-ServerSentEvents) · [繁體中文](ZH-TW-CSharp-Using-System-Net-ServerSentEvents) · [日本語](JA-CSharp-Using-System-Net-ServerSentEvents) · [한국어](KO-CSharp-Using-System-Net-ServerSentEvents)

# `using System.Net.ServerSentEvents;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Чтение и формирование потока событий Server-Sent Events.

Основной тип `SseParser`.

## Когда использовать

Используйте `SseParser`, когда сервер возвращает длительный поток `text/event-stream`, а клиент должен обрабатывать завершённые события по одному.

## Подключение в движке

- Явная директива `using System.Net.ServerSentEvents;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.ServerSentEvents.dll`

## Короткий пример · .cs

```csharp
using System.Net.ServerSentEvents;

System.Console.WriteLine(typeof(SseParser).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.ServerSentEvents;
using System;

using var stream = new System.IO.MemoryStream("data: ready\n\n"u8.ToArray());
foreach (var item in SseParser.Create(stream).Enumerate())
    Console.WriteLine(item.Data);
```

## См. также

- [Microsoft Learn · System.Net.ServerSentEvents](https://learn.microsoft.com/dotnet/api/system.net.serversentevents?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
