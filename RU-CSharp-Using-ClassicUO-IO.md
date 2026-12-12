[Українська](CSharp-Using-ClassicUO-IO) · [Русский](RU-CSharp-Using-ClassicUO-IO) · [English](EN-CSharp-Using-ClassicUO-IO) · [Deutsch](DE-CSharp-Using-ClassicUO-IO) · [Français](FR-CSharp-Using-ClassicUO-IO) · [Italiano](IT-CSharp-Using-ClassicUO-IO) · [Español](ES-CSharp-Using-ClassicUO-IO) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-IO) · [日本語](JA-CSharp-Using-ClassicUO-IO) · [한국어](KO-CSharp-Using-ClassicUO-IO)

# `using ClassicUO.IO;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Чтение и запись байтовых буферов, структуры игровых архивов.

Основной тип `StackDataReader`.

## Когда использовать

Декодирование известного двоичного формата с заданным порядком байтов для каждого поля.

## Подключение в движке

- Явная директива `using ClassicUO.IO;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.IO.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.IO;

System.Console.WriteLine(typeof(StackDataReader).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.IO;

ReadOnlySpan<byte> data = new byte[] { 0x2A, 0x00 };
var reader = new StackDataReader(data);
Console.WriteLine(reader.ReadUInt16LE());
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
