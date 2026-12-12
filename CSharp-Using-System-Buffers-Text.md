[Українська](CSharp-Using-System-Buffers-Text) · [Русский](RU-CSharp-Using-System-Buffers-Text) · [English](EN-CSharp-Using-System-Buffers-Text) · [Deutsch](DE-CSharp-Using-System-Buffers-Text) · [Français](FR-CSharp-Using-System-Buffers-Text) · [Italiano](IT-CSharp-Using-System-Buffers-Text) · [Español](ES-CSharp-Using-System-Buffers-Text) · [繁體中文](ZH-TW-CSharp-Using-System-Buffers-Text) · [日本語](JA-CSharp-Using-System-Buffers-Text) · [한국어](KO-CSharp-Using-System-Buffers-Text)

# `using System.Buffers.Text;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Розбір і форматування значень безпосередньо в буфері UTF-8.

Основний тип `Utf8Parser`.

## Коли використовувати

Читання початкового числа й збереження зміщення для розбору наступного поля.

## Підключення в рушії

- Явна директива `using System.Buffers.Text;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Мінімальний приклад · .cs

```csharp
using System.Buffers.Text;

System.Console.WriteLine(typeof(Utf8Parser).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Buffers.Text;

if (Utf8Parser.TryParse("42,iron"u8, out int amount, out int consumed))
    Console.WriteLine($"{amount} ({consumed} bytes)");
```

## Дивіться також

- [Microsoft Learn · System.Buffers.Text](https://learn.microsoft.com/dotnet/api/system.buffers.text?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.text?view=net-10.0`
