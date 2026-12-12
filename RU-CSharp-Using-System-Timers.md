[Українська](CSharp-Using-System-Timers) · [Русский](RU-CSharp-Using-System-Timers) · [English](EN-CSharp-Using-System-Timers) · [Deutsch](DE-CSharp-Using-System-Timers) · [Français](FR-CSharp-Using-System-Timers) · [Italiano](IT-CSharp-Using-System-Timers) · [Español](ES-CSharp-Using-System-Timers) · [繁體中文](ZH-TW-CSharp-Using-System-Timers) · [日本語](JA-CSharp-Using-System-Timers) · [한국어](KO-CSharp-Using-System-Timers)

# `using System.Timers;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Периодические и одноразовые события таймера.

Основной тип `Timer`.

## Когда использовать

Настройте `System.Timers.Timer` с `AutoReset = false`, когда фоновой диагностике нужно одно отложенное уведомление через выбранный интервал.

## Подключение в движке

- Явная директива `using System.Timers;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ComponentModel.TypeConverter.dll`
- Сборка перенаправляет типы в другую DLL `System.ComponentModel.TypeConverter.dll`

## Короткий пример · .cs

```csharp
using System.Timers;

System.Console.WriteLine(typeof(Timer).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Timers;
using System;

using var timer = new System.Timers.Timer(250) { AutoReset = false };
Console.WriteLine(timer.Interval);
```

## См. также

- [Microsoft Learn · System.Timers](https://learn.microsoft.com/dotnet/api/system.timers?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
