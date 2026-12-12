[Українська](CSharp-Using-MP3Sharp) · [Русский](RU-CSharp-Using-MP3Sharp) · [English](EN-CSharp-Using-MP3Sharp) · [Deutsch](DE-CSharp-Using-MP3Sharp) · [Français](FR-CSharp-Using-MP3Sharp) · [Italiano](IT-CSharp-Using-MP3Sharp) · [Español](ES-CSharp-Using-MP3Sharp) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp) · [日本語](JA-CSharp-Using-MP3Sharp) · [한국어](KO-CSharp-Using-MP3Sharp)

# `using MP3Sharp;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Потік декодування MP3 у PCM.

Основний тип `MP3Stream`.

## Коли використовувати

Використовуйте `MP3Stream`, коли клієнтський звуковий компонент приймає PCM через `Stream`, а джерело містить стиснені MP3-кадри.

## Підключення в рушії

- Явна директива `using MP3Sharp;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `MP3Sharp.dll`

## Мінімальний приклад · .cs

```csharp
using MP3Sharp;

System.Console.WriteLine(typeof(MP3Stream).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using MP3Sharp;
using System;

Console.WriteLine(typeof(System.IO.Stream).IsAssignableFrom(typeof(MP3Stream)));
```

## Дивіться також

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
