[Українська](CSharp-Using-System-IO-Packaging) · [Русский](RU-CSharp-Using-System-IO-Packaging) · [English](EN-CSharp-Using-System-IO-Packaging) · [Deutsch](DE-CSharp-Using-System-IO-Packaging) · [Français](FR-CSharp-Using-System-IO-Packaging) · [Italiano](IT-CSharp-Using-System-IO-Packaging) · [Español](ES-CSharp-Using-System-IO-Packaging) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Packaging) · [日本語](JA-CSharp-Using-System-IO-Packaging) · [한국어](KO-CSharp-Using-System-IO-Packaging)

# `using System.IO.Packaging;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Контейнеры из частей и связей, например документы Open XML.

Основной тип `Package`.

## Когда использовать

Используйте `Package`, когда документ Open XML состоит из отдельных частей и нужно найти или добавить связи между ними.

## Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.IO.Packaging;`
- Сборки `System.IO.Packaging.dll`
- Сборка перенаправляет типы в другую DLL `System.IO.Packaging.dll`

## Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.IO.Packaging;

System.Console.WriteLine(typeof(Package).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.IO.Packaging;
using System;
using System.Linq;

using var contents = new System.IO.MemoryStream();
using var package = Package.Open(contents, System.IO.FileMode.Create);
Console.WriteLine(package.GetParts().Count());
```

## См. также

- [Microsoft Learn · System.IO.Packaging](https://learn.microsoft.com/dotnet/api/system.io.packaging?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
