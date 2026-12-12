[Українська](CSharp-Using-System-Xml-Linq) · [Русский](RU-CSharp-Using-System-Xml-Linq) · [English](EN-CSharp-Using-System-Xml-Linq) · [Deutsch](DE-CSharp-Using-System-Xml-Linq) · [Français](FR-CSharp-Using-System-Xml-Linq) · [Italiano](IT-CSharp-Using-System-Xml-Linq) · [Español](ES-CSharp-Using-System-Xml-Linq) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Linq) · [日本語](JA-CSharp-Using-System-Xml-Linq) · [한국어](KO-CSharp-Using-System-Xml-Linq)

# `using System.Xml.Linq;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

XML-дерева із запитами й редагуванням через LINQ.

Основний тип `XElement`.

## Коли використовувати

Беріть `XElement`, коли невеликий XML-документ треба завантажити в дерево й зручно дістатися елементів та їхніх атрибутів.

## Підключення в рушії

- Явна директива `using System.Xml.Linq;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.Xml.Linq.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.Xml.Linq.dll`, `System.Xml.XDocument.dll`

## Мінімальний приклад · .cs

```csharp
using System.Xml.Linq;

System.Console.WriteLine(typeof(XElement).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Xml.Linq;
using System;

var xml = XElement.Parse("<items><item id='1'/></items>");
Console.WriteLine((int?)xml.Element("item")?.Attribute("id"));
```

## Дивіться також

- [Microsoft Learn · System.Xml.Linq](https://learn.microsoft.com/dotnet/api/system.xml.linq?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
