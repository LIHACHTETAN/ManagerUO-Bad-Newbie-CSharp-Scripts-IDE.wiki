[Українська](CSharp-Using-Microsoft-Xna-Framework-Audio) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Audio) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Audio) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Audio) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Audio) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Audio) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Audio)

# `using Microsoft.Xna.Framework.Audio;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Звукові ефекти, потоки звуку й формати каналів FNA.

Основний тип `AudioChannels`.

## Коли використовувати

Зазначення очікуваної конфігурації каналів під час підготовки метаданих звуку.

## Підключення в рушії

- Явна директива `using Microsoft.Xna.Framework.Audio;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `FNA.dll`

## Мінімальний приклад · .cs

```csharp
using Microsoft.Xna.Framework.Audio;

System.Console.WriteLine(typeof(AudioChannels).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using Microsoft.Xna.Framework.Audio;

AudioChannels layout = AudioChannels.Stereo;
Console.WriteLine((int)layout);
```

## Дивіться також

- [FNA](https://fna-xna.github.io/)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
