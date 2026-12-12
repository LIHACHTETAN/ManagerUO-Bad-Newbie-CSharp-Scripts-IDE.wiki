[Українська](CSharp-Using-ClassicUO-Renderer-Animations) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Animations) · [English](EN-CSharp-Using-ClassicUO-Renderer-Animations) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Animations) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Animations) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Animations) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Animations) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Animations) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Animations) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Animations)

# `using ClassicUO.Renderer.Animations;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Дані кадрів і напрямків для анімації в рендері.

Основний тип `AnimationDirection`.

## Коли використовувати

Перевірка кількості кадрів для певного напрямку анімації.

## Підключення в рушії

- Явна директива `using ClassicUO.Renderer.Animations;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `ClassicUO.Renderer.dll`

## Мінімальний приклад · .cs

```csharp
using ClassicUO.Renderer.Animations;

System.Console.WriteLine(typeof(AnimationDirection).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using ClassicUO.Renderer.Animations;

var direction = new AnimationDirection { FrameCount = 4 };
Console.WriteLine(direction.FrameCount);
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
