[Українська](CSharp-Using-System-Threading-Channels) · [Русский](RU-CSharp-Using-System-Threading-Channels) · [English](EN-CSharp-Using-System-Threading-Channels) · [Deutsch](DE-CSharp-Using-System-Threading-Channels) · [Français](FR-CSharp-Using-System-Threading-Channels) · [Italiano](IT-CSharp-Using-System-Threading-Channels) · [Español](ES-CSharp-Using-System-Threading-Channels) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Channels) · [日本語](JA-CSharp-Using-System-Threading-Channels) · [한국어](KO-CSharp-Using-System-Threading-Channels)

# `using System.Threading.Channels;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Асинхронні черги між виробником і споживачем.

Основний тип `Channel`.

## Коли використовувати

Використовуйте `Channel.CreateBounded`, коли виробник додає роботу швидше за споживача й треба обмежити кількість заявок, що чекають у пам’яті.

## Підключення в рушії

- Явна директива `using System.Threading.Channels;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Threading.Channels.dll`

## Мінімальний приклад · .cs

```csharp
using System.Threading.Channels;

System.Console.WriteLine(typeof(Channel).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Threading.Channels;
using System;

var queue = Channel.CreateBounded<int>(2);
await queue.Writer.WriteAsync(42);
queue.Writer.Complete();
Console.WriteLine(await queue.Reader.ReadAsync());
```

## Дивіться також

- [Microsoft Learn · System.Threading.Channels](https://learn.microsoft.com/dotnet/api/system.threading.channels?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
