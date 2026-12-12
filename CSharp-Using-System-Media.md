[Українська](CSharp-Using-System-Media) · [Русский](RU-CSharp-Using-System-Media) · [English](EN-CSharp-Using-System-Media) · [Deutsch](DE-CSharp-Using-System-Media) · [Français](FR-CSharp-Using-System-Media) · [Italiano](IT-CSharp-Using-System-Media) · [Español](ES-CSharp-Using-System-Media) · [繁體中文](ZH-TW-CSharp-Using-System-Media) · [日本語](JA-CSharp-Using-System-Media) · [한국어](KO-CSharp-Using-System-Media)

# `using System.Media;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Сигнали Windows і відтворення WAV.

Основний тип `SoundPlayer`.

## Коли використовувати

Встановіть `SoundPlayer.SoundLocation`, коли Windows-застосунку потрібне коротке WAV-сповіщення, а відтворення має запускатися окремою явною дією.

## Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Media;`
- Збірки `System.Windows.Extensions.dll`
- Збірка перенаправляє типи до іншої DLL `System.Windows.Extensions.dll`

## Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Media;

System.Console.WriteLine(typeof(SoundPlayer).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Media;
using System;

using var player = new SoundPlayer("notice.wav");
Console.WriteLine(player.SoundLocation);
```

## Дивіться також

- [Microsoft Learn · System.Media](https://learn.microsoft.com/dotnet/api/system.media?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
