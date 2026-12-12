[Українська](CSharp-Using-System-Drawing-Design) · [Русский](RU-CSharp-Using-System-Drawing-Design) · [English](EN-CSharp-Using-System-Drawing-Design) · [Deutsch](DE-CSharp-Using-System-Drawing-Design) · [Français](FR-CSharp-Using-System-Drawing-Design) · [Italiano](IT-CSharp-Using-System-Drawing-Design) · [Español](ES-CSharp-Using-System-Drawing-Design) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Design) · [日本語](JA-CSharp-Using-System-Drawing-Design) · [한국어](KO-CSharp-Using-System-Drawing-Design)

# `using System.Drawing.Design;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Типы редакторов свойств и категорий инструментов для дизайнеров графики.

Основной тип `CategoryNameCollection`.

## Когда использовать

Проверка типа категории при сопровождении компоновщика интерфейса Windows.

## Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.Drawing.Design;`
- Сборки `System.Drawing.Common.dll`
- Сборка перенаправляет типы в другую DLL `System.Drawing.Common.dll`

## Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.Drawing.Design;

System.Console.WriteLine(typeof(CategoryNameCollection).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Drawing.Design;

Console.WriteLine(typeof(CategoryNameCollection).Assembly.GetName().Name);
```

## См. также

- [Microsoft Learn · System.Drawing.Design](https://learn.microsoft.com/dotnet/api/system.drawing.design?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.design?view=dotnet-plat-ext-10.0`
