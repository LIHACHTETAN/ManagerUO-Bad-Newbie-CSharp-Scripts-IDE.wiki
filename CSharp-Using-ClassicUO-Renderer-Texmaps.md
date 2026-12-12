[Українська](CSharp-Using-ClassicUO-Renderer-Texmaps) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Texmaps) · [English](EN-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Texmaps) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Texmaps) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Texmaps) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Texmaps)

# `using ClassicUO.Renderer.Texmaps;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Графічні ресурси текстур поверхні карти.

Основний тип `Texmap`.

## Коли використовувати

Перевірка наявності тайла поверхні в готовому атласі перед малюванням.

## Підключення в рушії

- Явна директива `using ClassicUO.Renderer.Texmaps;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `ClassicUO.Renderer.dll`

## Мінімальний приклад · .cs

```csharp
using ClassicUO.Renderer.Texmaps;

System.Console.WriteLine(typeof(Texmap).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using ClassicUO.Renderer.Texmaps;

static bool HasTerrain(Texmap? atlas, uint id) =>
    atlas is not null && atlas.GetTexmap(id).Texture is not null;

Console.WriteLine(HasTerrain(null, 42));
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
