[Українська](CSharp-Using-System-Buffers-Binary) · [Русский](RU-CSharp-Using-System-Buffers-Binary) · [English](EN-CSharp-Using-System-Buffers-Binary) · [Deutsch](DE-CSharp-Using-System-Buffers-Binary) · [Français](FR-CSharp-Using-System-Buffers-Binary) · [Italiano](IT-CSharp-Using-System-Buffers-Binary) · [Español](ES-CSharp-Using-System-Buffers-Binary) · [繁體中文](ZH-TW-CSharp-Using-System-Buffers-Binary) · [日本語](JA-CSharp-Using-System-Buffers-Binary) · [한국어](KO-CSharp-Using-System-Buffers-Binary)

# `using System.Buffers.Binary;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Чтение и запись примитивов с явным порядком байтов.

Основной тип `BinaryPrimitives`.

## Когда использовать

Декодирование заголовка по правилам его формата без изменения исходного буфера.

## Подключение в движке

- Явная директива `using System.Buffers.Binary;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Memory.dll`, `System.Private.CoreLib.dll`

## Короткий пример · .cs

```csharp
using System.Buffers.Binary;

System.Console.WriteLine(typeof(BinaryPrimitives).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Buffers.Binary;

byte[] field = [0x01, 0x2C];
Console.WriteLine(BinaryPrimitives.ReadUInt16BigEndian(field));
```

## См. также

- [Microsoft Learn · System.Buffers.Binary](https://learn.microsoft.com/dotnet/api/system.buffers.binary?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.binary?view=net-10.0`
