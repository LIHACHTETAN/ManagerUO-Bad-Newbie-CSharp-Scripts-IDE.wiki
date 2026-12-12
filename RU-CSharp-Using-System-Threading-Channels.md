[Українська](CSharp-Using-System-Threading-Channels) · [Русский](RU-CSharp-Using-System-Threading-Channels) · [English](EN-CSharp-Using-System-Threading-Channels) · [Deutsch](DE-CSharp-Using-System-Threading-Channels) · [Français](FR-CSharp-Using-System-Threading-Channels) · [Italiano](IT-CSharp-Using-System-Threading-Channels) · [Español](ES-CSharp-Using-System-Threading-Channels) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Channels) · [日本語](JA-CSharp-Using-System-Threading-Channels) · [한국어](KO-CSharp-Using-System-Threading-Channels)

# `using System.Threading.Channels;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Асинхронные очереди между производителем и потребителем.

Основной тип `Channel`.

## Когда использовать

Используйте `Channel.CreateBounded`, когда производитель добавляет работу быстрее потребителя и нужно ограничить число заявок, ожидающих в памяти.

## Подключение в движке

- Явная директива `using System.Threading.Channels;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Threading.Channels.dll`

## Короткий пример · .cs

```csharp
using System.Threading.Channels;

System.Console.WriteLine(typeof(Channel).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Threading.Channels;
using System;

var queue = Channel.CreateBounded<int>(2);
await queue.Writer.WriteAsync(42);
queue.Writer.Complete();
Console.WriteLine(await queue.Reader.ReadAsync());
```

## См. также

- [Microsoft Learn · System.Threading.Channels](https://learn.microsoft.com/dotnet/api/system.threading.channels?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
