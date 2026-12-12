[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerIII)

# `using MP3Sharp.Decoding.Decoders.LayerIII;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Метаданные гранул и масштабных коэффициентов MPEG Layer III.

Основной тип `GranuleInfo`.

## Когда использовать

Проверяйте `GranuleInfo`, когда разбор ошибки MP3 Layer III требует сверить параметры гранулы конкретного кадра и канала.

## Подключение в движке

- Явная директива `using MP3Sharp.Decoding.Decoders.LayerIII;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `MP3Sharp.dll`

## Короткий пример · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;

System.Console.WriteLine(typeof(GranuleInfo).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using MP3Sharp.Decoding.Decoders.LayerIII;
using System;

Console.WriteLine(typeof(GranuleInfo).GetFields().Length);
```

## См. также

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
