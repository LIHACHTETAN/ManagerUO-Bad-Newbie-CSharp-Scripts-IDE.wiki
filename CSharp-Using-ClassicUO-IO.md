[Українська](CSharp-Using-ClassicUO-IO) · [Русский](RU-CSharp-Using-ClassicUO-IO) · [English](EN-CSharp-Using-ClassicUO-IO) · [Deutsch](DE-CSharp-Using-ClassicUO-IO) · [Français](FR-CSharp-Using-ClassicUO-IO) · [Italiano](IT-CSharp-Using-ClassicUO-IO) · [Español](ES-CSharp-Using-ClassicUO-IO) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-IO) · [日本語](JA-CSharp-Using-ClassicUO-IO) · [한국어](KO-CSharp-Using-ClassicUO-IO)

# `using ClassicUO.IO;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Читання й запис байтових буферів, структури ігрових архівів.

Основний тип `StackDataReader`.

## Коли використовувати

Декодування відомого двійкового формату із заданим порядком байтів для кожного поля.

## Підключення в рушії

- Явна директива `using ClassicUO.IO;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `ClassicUO.IO.dll`

## Мінімальний приклад · .cs

```csharp
using ClassicUO.IO;

System.Console.WriteLine(typeof(StackDataReader).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using ClassicUO.IO;

ReadOnlySpan<byte> data = new byte[] { 0x2A, 0x00 };
var reader = new StackDataReader(data);
Console.WriteLine(reader.ReadUInt16LE());
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
