[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII)

# `using MP3Sharp.Decoding.Decoders.LayerII;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Декодирование поддиапазонов MPEG Layer II.

Основной тип `SubbandLayer2`.

## Когда использовать

Проверяйте `SubbandLayer2` на известном кадре MPEG Layer II, если нужно сверить параметры распределения битов и поддиапазонов декодера.

## Подключение в движке

- Явная директива `using MP3Sharp.Decoding.Decoders.LayerII;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `MP3Sharp.dll`

## Короткий пример · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;

System.Console.WriteLine(typeof(SubbandLayer2).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;
using System;

Console.WriteLine(typeof(SubbandLayer2).GetConstructors().Length);
```

## См. также

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
