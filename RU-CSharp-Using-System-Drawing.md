[Українська](CSharp-Using-System-Drawing) · [Русский](RU-CSharp-Using-System-Drawing) · [English](EN-CSharp-Using-System-Drawing) · [Deutsch](DE-CSharp-Using-System-Drawing) · [Français](FR-CSharp-Using-System-Drawing) · [Italiano](IT-CSharp-Using-System-Drawing) · [Español](ES-CSharp-Using-System-Drawing) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing) · [日本語](JA-CSharp-Using-System-Drawing) · [한국어](KO-CSharp-Using-System-Drawing)

# `using System.Drawing;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Двумерная геометрия и цвет. В примере используются переносимые примитивы.

Основной тип `Rectangle`.

## Когда использовать

Проверка попадания точки в прямоугольник интерфейса перед отрисовкой или обработкой ввода.

## Подключение в движке

- Явная директива `using System.Drawing;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Primitives.dll`
- Сборка перенаправляет типы в другую DLL `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Common.dll`, `System.Drawing.Primitives.dll`

## Короткий пример · .cs

```csharp
using System.Drawing;

System.Console.WriteLine(typeof(Rectangle).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Drawing;

var journal = new Rectangle(10, 20, 180, 60);
Console.WriteLine(journal.Contains(new Point(30, 35)));
```

## См. также

- [Microsoft Learn · System.Drawing](https://learn.microsoft.com/dotnet/api/system.drawing?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing?view=net-10.0`
