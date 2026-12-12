[Українська](CSharp-Using-ClassicUO-Renderer-Sounds) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Sounds) · [English](EN-CSharp-Using-ClassicUO-Renderer-Sounds) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Sounds) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Sounds) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Sounds) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Sounds) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Sounds) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Sounds) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Sounds)

# `using ClassicUO.Renderer.Sounds;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Інтеграція ресурсів гри зі звуковими ефектами клієнта.

Основний тип `Sound`.

## Коли використовувати

Перевірка звукового ефекту за ID перед відтворенням. В офлайн-прикладі без завантажувача виводиться False.

## Підключення в рушії

- Явна директива `using ClassicUO.Renderer.Sounds;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `ClassicUO.Renderer.dll`

## Мінімальний приклад · .cs

```csharp
using ClassicUO.Renderer.Sounds;

System.Console.WriteLine(typeof(Sound).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using ClassicUO.Renderer.Sounds;

static bool HasEffect(Sound? assets, int id) => assets?.GetSound(id) is not null;

Console.WriteLine(HasEffect(null, 42));
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
