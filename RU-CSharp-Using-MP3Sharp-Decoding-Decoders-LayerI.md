[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI)

# `using MP3Sharp.Decoding.Decoders.LayerI;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Декодирование поддиапазонов MPEG Layer I.

Основной тип `SubbandLayer1`.

## Когда использовать

Проверяйте `SubbandLayer1` на тестовом кадре MPEG Layer I, если ошибка связана с декодированием поддиапазонов этого слоя.

## Подключение в движке

- Явная директива `using MP3Sharp.Decoding.Decoders.LayerI;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `MP3Sharp.dll`

## Короткий пример · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;

System.Console.WriteLine(typeof(SubbandLayer1).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;
using System;

Console.WriteLine(typeof(SubbandLayer1).GetConstructors().Length);
```

## См. также

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
