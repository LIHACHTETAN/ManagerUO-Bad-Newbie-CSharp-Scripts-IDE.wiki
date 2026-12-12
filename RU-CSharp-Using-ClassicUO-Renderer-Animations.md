[Українська](CSharp-Using-ClassicUO-Renderer-Animations) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Animations) · [English](EN-CSharp-Using-ClassicUO-Renderer-Animations) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Animations) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Animations) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Animations) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Animations) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Animations) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Animations) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Animations)

# `using ClassicUO.Renderer.Animations;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Данные кадров и направлений для анимации в рендере.

Основной тип `AnimationDirection`.

## Когда использовать

Проверка количества кадров для конкретного направления анимации.

## Подключение в движке

- Явная директива `using ClassicUO.Renderer.Animations;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Renderer.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.Renderer.Animations;

System.Console.WriteLine(typeof(AnimationDirection).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Renderer.Animations;

var direction = new AnimationDirection { FrameCount = 4 };
Console.WriteLine(direction.FrameCount);
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
