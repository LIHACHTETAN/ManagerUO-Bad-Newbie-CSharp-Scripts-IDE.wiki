[Українська](CSharp-Using-ClassicUO-Renderer) · [Русский](RU-CSharp-Using-ClassicUO-Renderer) · [English](EN-CSharp-Using-ClassicUO-Renderer) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer) · [Français](FR-CSharp-Using-ClassicUO-Renderer) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer) · [Español](ES-CSharp-Using-ClassicUO-Renderer) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer) · [日本語](JA-CSharp-Using-ClassicUO-Renderer) · [한국어](KO-CSharp-Using-ClassicUO-Renderer)

# `using ClassicUO.Renderer;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Типи графічного шару, зокрема описувачі спрайтів, атласи текстур і допоміжні операції.

Основний тип `SpriteInfo`.

## Коли використовувати

Перевірка наявності текстури в описувачі спрайта перед малюванням.

## Підключення в рушії

- Явна директива `using ClassicUO.Renderer;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `ClassicUO.Renderer.dll`

## Мінімальний приклад · .cs

```csharp
using ClassicUO.Renderer;

System.Console.WriteLine(typeof(SpriteInfo).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using ClassicUO.Renderer;

SpriteInfo sprite = SpriteInfo.Empty;
Console.WriteLine(sprite.Texture is not null);
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
