[Українська](CSharp-Using-System-Xml-Linq) · [Русский](RU-CSharp-Using-System-Xml-Linq) · [English](EN-CSharp-Using-System-Xml-Linq) · [Deutsch](DE-CSharp-Using-System-Xml-Linq) · [Français](FR-CSharp-Using-System-Xml-Linq) · [Italiano](IT-CSharp-Using-System-Xml-Linq) · [Español](ES-CSharp-Using-System-Xml-Linq) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Linq) · [日本語](JA-CSharp-Using-System-Xml-Linq) · [한국어](KO-CSharp-Using-System-Xml-Linq)

# `using System.Xml.Linq;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

XML-деревья с запросами и редактированием через LINQ.

Основной тип `XElement`.

## Когда использовать

Берите `XElement`, когда небольшой XML-документ можно загрузить в дерево и требуется удобный доступ к элементам и их атрибутам.

## Подключение в движке

- Явная директива `using System.Xml.Linq;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.Xml.Linq.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.Xml.Linq.dll`, `System.Xml.XDocument.dll`

## Короткий пример · .cs

```csharp
using System.Xml.Linq;

System.Console.WriteLine(typeof(XElement).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Xml.Linq;
using System;

var xml = XElement.Parse("<items><item id='1'/></items>");
Console.WriteLine((int?)xml.Element("item")?.Attribute("id"));
```

## См. также

- [Microsoft Learn · System.Xml.Linq](https://learn.microsoft.com/dotnet/api/system.xml.linq?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
