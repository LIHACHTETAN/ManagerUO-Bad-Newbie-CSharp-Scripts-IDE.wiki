[Українська](CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [English](EN-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Français](FR-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [Español](ES-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-MultiMaps) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-MultiMaps)

# `using ClassicUO.Renderer.MultiMaps;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Ресурсы рендера MultiMap для показа расширенной карты.

Основной тип `MultiMap`.

## Когда использовать

В расширении рендера получите предпросмотр карты и освободите созданную текстуру после использования. Пиксели выдаёт готовая карта с графическим устройством.

## Подключение в движке

- Явная директива `using ClassicUO.Renderer.MultiMaps;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Renderer.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.Renderer.MultiMaps;

System.Console.WriteLine(typeof(MultiMap).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Renderer.MultiMaps;

static int PreviewWidth(MultiMap? atlas)
{
    if (atlas is null) return 0;
    var image = atlas.GetMap(0, 128, 128, 0, 0, 128, 128);
    using var texture = image.Texture;
    return texture?.Width ?? 0;
}

Console.WriteLine(PreviewWidth(null));
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
