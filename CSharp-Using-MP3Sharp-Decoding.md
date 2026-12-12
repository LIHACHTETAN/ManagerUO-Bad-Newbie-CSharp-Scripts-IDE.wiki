[Українська](CSharp-Using-MP3Sharp-Decoding) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding) · [English](EN-CSharp-Using-MP3Sharp-Decoding) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding) · [Français](FR-CSharp-Using-MP3Sharp-Decoding) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding) · [Español](ES-CSharp-Using-MP3Sharp-Decoding) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding)

# `using MP3Sharp.Decoding;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Читання бітового потоку, декодер і метадані MP3-кадрів.

Основний тип `Decoder`.

## Коли використовувати

Перевіряйте `Decoder` у тесті, коли потрібно локалізувати помилку читання або розкодування одного відомого MP3-кадру.

## Підключення в рушії

- Явна директива `using MP3Sharp.Decoding;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `MP3Sharp.dll`

## Мінімальний приклад · .cs

```csharp
using MP3Sharp.Decoding;

System.Console.WriteLine(typeof(Decoder).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using MP3Sharp.Decoding;
using System;

Console.WriteLine(typeof(Decoder).GetConstructors().Length);
```

## Дивіться також

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
