[Українська](CSharp-Using-System-Timers) · [Русский](RU-CSharp-Using-System-Timers) · [English](EN-CSharp-Using-System-Timers) · [Deutsch](DE-CSharp-Using-System-Timers) · [Français](FR-CSharp-Using-System-Timers) · [Italiano](IT-CSharp-Using-System-Timers) · [Español](ES-CSharp-Using-System-Timers) · [繁體中文](ZH-TW-CSharp-Using-System-Timers) · [日本語](JA-CSharp-Using-System-Timers) · [한국어](KO-CSharp-Using-System-Timers)

# `using System.Timers;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Періодичні й одноразові події таймера.

Основний тип `Timer`.

## Коли використовувати

Налаштуйте `System.Timers.Timer` з `AutoReset = false`, коли фоновій діагностиці потрібне одне відкладене сповіщення за вибраним інтервалом.

## Підключення в рушії

- Явна директива `using System.Timers;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.ComponentModel.TypeConverter.dll`
- Збірка перенаправляє типи до іншої DLL `System.ComponentModel.TypeConverter.dll`

## Мінімальний приклад · .cs

```csharp
using System.Timers;

System.Console.WriteLine(typeof(Timer).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Timers;
using System;

using var timer = new System.Timers.Timer(250) { AutoReset = false };
Console.WriteLine(timer.Interval);
```

## Дивіться також

- [Microsoft Learn · System.Timers](https://learn.microsoft.com/dotnet/api/system.timers?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
