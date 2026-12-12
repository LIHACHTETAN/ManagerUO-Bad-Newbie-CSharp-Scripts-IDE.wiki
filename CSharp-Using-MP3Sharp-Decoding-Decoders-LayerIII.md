[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII)

# `using MP3Sharp.Decoding.Decoders.LayerIII;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Метадані гранул і масштабних коефіцієнтів MPEG Layer III.

Основний тип `GranuleInfo`.

## Коли використовувати

Перевіряйте `GranuleInfo`, коли аналіз помилки MP3 Layer III вимагає звірити параметри гранули для конкретного кадру й каналу.

## Підключення в рушії

- Явна директива `using MP3Sharp.Decoding.Decoders.LayerIII;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `MP3Sharp.dll`

## Мінімальний приклад · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;

System.Console.WriteLine(typeof(GranuleInfo).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;
using System;

Console.WriteLine(typeof(GranuleInfo).GetFields().Length);
```

## Дивіться також

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
