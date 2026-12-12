[Українська](CSharp-Using-MP3Sharp-IO) · [Русский](RU-CSharp-Using-MP3Sharp-IO) · [English](EN-CSharp-Using-MP3Sharp-IO) · [Deutsch](DE-CSharp-Using-MP3Sharp-IO) · [Français](FR-CSharp-Using-MP3Sharp-IO) · [Italiano](IT-CSharp-Using-MP3Sharp-IO) · [Español](ES-CSharp-Using-MP3Sharp-IO) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-IO) · [日本語](JA-CSharp-Using-MP3Sharp-IO) · [한국어](KO-CSharp-Using-MP3Sharp-IO)

# `using MP3Sharp.IO;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Чтение и запись звуковых данных RIFF/WAV.

Основной тип `WaveFile`.

## Когда использовать

Используйте `WaveFile`, когда тесту декодера нужно записать выход PCM в RIFF/WAV для прослушивания или сравнения.

## Подключение в движке

- Явная директива `using MP3Sharp.IO;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `MP3Sharp.dll`

## Короткий пример · .cs

```csharp
using MP3Sharp.IO;

System.Console.WriteLine(typeof(WaveFile).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using MP3Sharp.IO;
using System;

Console.WriteLine(typeof(WaveFile).BaseType?.Name);
```

## См. также

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
