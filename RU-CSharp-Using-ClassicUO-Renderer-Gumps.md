[Українська](CSharp-Using-ClassicUO-Renderer-Gumps) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Gumps) · [English](EN-CSharp-Using-ClassicUO-Renderer-Gumps) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Gumps) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Gumps) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Gumps) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Gumps) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Gumps) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Gumps) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Gumps)

# `using ClassicUO.Renderer.Gumps;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Графическая часть панелей и элементов gump.

Основной тип `Gump`.

## Когда использовать

Чтение ширины спрайта gump для компоновки. Реальная картинка берётся из готового атласа. Пример с null выводит ноль.

## Подключение в движке

- Явная директива `using ClassicUO.Renderer.Gumps;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Renderer.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.Renderer.Gumps;

System.Console.WriteLine(typeof(Gump).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Renderer.Gumps;

static int PanelWidth(Gump? atlas, uint id) =>
    atlas is null ? 0 : atlas.GetGump(id).UV.Width;

Console.WriteLine(PanelWidth(null, 42));
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
