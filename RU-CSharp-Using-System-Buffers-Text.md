[Українська](CSharp-Using-System-Buffers-Text) · [Русский](RU-CSharp-Using-System-Buffers-Text) · [English](EN-CSharp-Using-System-Buffers-Text) · [Deutsch](DE-CSharp-Using-System-Buffers-Text) · [Français](FR-CSharp-Using-System-Buffers-Text) · [Italiano](IT-CSharp-Using-System-Buffers-Text) · [Español](ES-CSharp-Using-System-Buffers-Text) · [繁體中文](ZH-TW-CSharp-Using-System-Buffers-Text) · [日本語](JA-CSharp-Using-System-Buffers-Text) · [한국어](KO-CSharp-Using-System-Buffers-Text)

# `using System.Buffers.Text;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Разбор и форматирование значений непосредственно в буфере UTF-8.

Основной тип `Utf8Parser`.

## Когда использовать

Чтение начального числа и сохранение смещения для разбора следующего поля.

## Подключение в движке

- Явная директива `using System.Buffers.Text;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Короткий пример · .cs

```csharp
using System.Buffers.Text;

System.Console.WriteLine(typeof(Utf8Parser).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Buffers.Text;

if (Utf8Parser.TryParse("42,iron"u8, out int amount, out int consumed))
    Console.WriteLine($"{amount} ({consumed} bytes)");
```

## См. также

- [Microsoft Learn · System.Buffers.Text](https://learn.microsoft.com/dotnet/api/system.buffers.text?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.text?view=net-10.0`
