[Українська](CSharp-Using-StbRectPackSharp) · [Русский](RU-CSharp-Using-StbRectPackSharp) · [English](EN-CSharp-Using-StbRectPackSharp) · [Deutsch](DE-CSharp-Using-StbRectPackSharp) · [Français](FR-CSharp-Using-StbRectPackSharp) · [Italiano](IT-CSharp-Using-StbRectPackSharp) · [Español](ES-CSharp-Using-StbRectPackSharp) · [繁體中文](ZH-TW-CSharp-Using-StbRectPackSharp) · [日本語](JA-CSharp-Using-StbRectPackSharp) · [한국어](KO-CSharp-Using-StbRectPackSharp)

# `using StbRectPackSharp;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Упаковка прямоугольников в атласы текстур.

Основной тип `Packer`.

## Когда использовать

Используйте `Packer` в графическом коде, когда несколько небольших спрайтов нужно разместить прямоугольниками в одном атласе текстур.

## Подключение в движке

- Явная директива `using StbRectPackSharp;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Utility.dll`

## Короткий пример · .cs

```csharp
using StbRectPackSharp;

System.Console.WriteLine(typeof(Packer).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using StbRectPackSharp;
using System;

Console.WriteLine(typeof(Packer).Assembly.GetName().Name);
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
