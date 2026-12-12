[Українська](CSharp-Using-MP3Sharp-IO) · [Русский](RU-CSharp-Using-MP3Sharp-IO) · [English](EN-CSharp-Using-MP3Sharp-IO) · [Deutsch](DE-CSharp-Using-MP3Sharp-IO) · [Français](FR-CSharp-Using-MP3Sharp-IO) · [Italiano](IT-CSharp-Using-MP3Sharp-IO) · [Español](ES-CSharp-Using-MP3Sharp-IO) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-IO) · [日本語](JA-CSharp-Using-MP3Sharp-IO) · [한국어](KO-CSharp-Using-MP3Sharp-IO)

# `using MP3Sharp.IO;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Читання й запис звукових даних RIFF/WAV.

Основний тип `WaveFile`.

## Коли використовувати

Використовуйте `WaveFile`, коли тест декодера має записати PCM-вихід у RIFF/WAV для ручного прослуховування або порівняння.

## Підключення в рушії

- Явна директива `using MP3Sharp.IO;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `MP3Sharp.dll`

## Мінімальний приклад · .cs

```csharp
using MP3Sharp.IO;

System.Console.WriteLine(typeof(WaveFile).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using MP3Sharp.IO;
using System;

Console.WriteLine(typeof(WaveFile).BaseType?.Name);
```

## Дивіться також

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
