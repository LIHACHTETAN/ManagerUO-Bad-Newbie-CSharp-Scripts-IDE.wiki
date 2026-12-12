[Українська](CSharp-Using-ClassicUO-Renderer-Gumps) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Gumps) · [English](EN-CSharp-Using-ClassicUO-Renderer-Gumps) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Gumps) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Gumps) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Gumps) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Gumps) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Gumps) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Gumps) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Gumps)

# `using ClassicUO.Renderer.Gumps;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Графічна частина панелей та елементів gump.

Основний тип `Gump`.

## Коли використовувати

Читання ширини спрайта gump для компонування. Справжнє зображення береться з готового атласу. Приклад із null виводить нуль.

## Підключення в рушії

- Явна директива `using ClassicUO.Renderer.Gumps;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `ClassicUO.Renderer.dll`

## Мінімальний приклад · .cs

```csharp
using ClassicUO.Renderer.Gumps;

System.Console.WriteLine(typeof(Gump).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using ClassicUO.Renderer.Gumps;

static int PanelWidth(Gump? atlas, uint id) =>
    atlas is null ? 0 : atlas.GetGump(id).UV.Width;

Console.WriteLine(PanelWidth(null, 42));
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
