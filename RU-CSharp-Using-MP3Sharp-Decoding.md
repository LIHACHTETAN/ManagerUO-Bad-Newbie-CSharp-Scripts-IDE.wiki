[Українська](CSharp-Using-MP3Sharp-Decoding) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding) · [English](EN-CSharp-Using-MP3Sharp-Decoding) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding) · [Français](FR-CSharp-Using-MP3Sharp-Decoding) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding) · [Español](ES-CSharp-Using-MP3Sharp-Decoding) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding)

# `using MP3Sharp.Decoding;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Чтение битового потока, декодер и метаданные MP3-кадров.

Основной тип `Decoder`.

## Когда использовать

Проверяйте `Decoder` в тесте, когда требуется локализовать ошибку чтения или декодирования одного известного MP3-кадра.

## Подключение в движке

- Явная директива `using MP3Sharp.Decoding;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `MP3Sharp.dll`

## Короткий пример · .cs

```csharp
using MP3Sharp.Decoding;

System.Console.WriteLine(typeof(Decoder).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using MP3Sharp.Decoding;
using System;

Console.WriteLine(typeof(Decoder).GetConstructors().Length);
```

## См. также

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
