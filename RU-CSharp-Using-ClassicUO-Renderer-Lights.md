[Українська](CSharp-Using-ClassicUO-Renderer-Lights) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Lights) · [English](EN-CSharp-Using-ClassicUO-Renderer-Lights) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Lights) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Lights) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Lights) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Lights) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Lights) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Lights) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Lights)

# `using ClassicUO.Renderer.Lights;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Графические ресурсы освещения игрового мира.

Основной тип `Light`.

## Когда использовать

Проверка готового атласа освещения перед отрисовкой эффекта. Офлайн-пример без атласа выводит False.

## Подключение в движке

- Явная директива `using ClassicUO.Renderer.Lights;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Renderer.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.Renderer.Lights;

System.Console.WriteLine(typeof(Light).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Renderer.Lights;

static bool HasLightTexture(Light? atlas, uint id) =>
    atlas is not null && atlas.GetLight(id).Texture is not null;

Console.WriteLine(HasLightTexture(null, 42));
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
