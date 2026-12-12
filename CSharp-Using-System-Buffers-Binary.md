[Українська](CSharp-Using-System-Buffers-Binary) · [Русский](RU-CSharp-Using-System-Buffers-Binary) · [English](EN-CSharp-Using-System-Buffers-Binary) · [Deutsch](DE-CSharp-Using-System-Buffers-Binary) · [Français](FR-CSharp-Using-System-Buffers-Binary) · [Italiano](IT-CSharp-Using-System-Buffers-Binary) · [Español](ES-CSharp-Using-System-Buffers-Binary) · [繁體中文](ZH-TW-CSharp-Using-System-Buffers-Binary) · [日本語](JA-CSharp-Using-System-Buffers-Binary) · [한국어](KO-CSharp-Using-System-Buffers-Binary)

# `using System.Buffers.Binary;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Читання й запис примітивів із явним порядком байтів.

Основний тип `BinaryPrimitives`.

## Коли використовувати

Декодування заголовка за правилами формату без зміни вихідного буфера.

## Підключення в рушії

- Явна директива `using System.Buffers.Binary;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Memory.dll`, `System.Private.CoreLib.dll`

## Мінімальний приклад · .cs

```csharp
using System.Buffers.Binary;

System.Console.WriteLine(typeof(BinaryPrimitives).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using System.Buffers.Binary;

byte[] field = [0x01, 0x2C];
Console.WriteLine(BinaryPrimitives.ReadUInt16BigEndian(field));
```

## Дивіться також

- [Microsoft Learn · System.Buffers.Binary](https://learn.microsoft.com/dotnet/api/system.buffers.binary?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.binary?view=net-10.0`
