[Українська](CSharp-Using-ClassicUO-Renderer-Sounds) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Sounds) · [English](EN-CSharp-Using-ClassicUO-Renderer-Sounds) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Sounds) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Sounds) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Sounds) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Sounds) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Sounds) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Sounds) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Sounds)

# `using ClassicUO.Renderer.Sounds;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Интеграция ресурсов игры со звуковыми эффектами клиента.

Основной тип `Sound`.

## Когда использовать

Проверка звукового эффекта по ID перед воспроизведением. В офлайн-примере без загрузчика выводится False.

## Подключение в движке

- Явная директива `using ClassicUO.Renderer.Sounds;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Renderer.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.Renderer.Sounds;

System.Console.WriteLine(typeof(Sound).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Renderer.Sounds;

static bool HasEffect(Sound? assets, int id) => assets?.GetSound(id) is not null;

Console.WriteLine(HasEffect(null, 42));
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
