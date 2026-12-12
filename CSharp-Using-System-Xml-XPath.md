[Українська](CSharp-Using-System-Xml-XPath) · [Русский](RU-CSharp-Using-System-Xml-XPath) · [English](EN-CSharp-Using-System-Xml-XPath) · [Deutsch](DE-CSharp-Using-System-Xml-XPath) · [Français](FR-CSharp-Using-System-Xml-XPath) · [Italiano](IT-CSharp-Using-System-Xml-XPath) · [Español](ES-CSharp-Using-System-Xml-XPath) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-XPath) · [日本語](JA-CSharp-Using-System-Xml-XPath) · [한국어](KO-CSharp-Using-System-Xml-XPath)

# `using System.Xml.XPath;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Вирази XPath і навігація XML-документом.

Основний тип `XPathDocument`.

## Коли використовувати

Використовуйте `XPathDocument` і `CreateNavigator`, коли однаковий XPath-вираз потрібно виконувати над документами схожої структури.

## Підключення в рушії

- Явна директива `using System.Xml.XPath;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.XPath.XDocument.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XPath.XDocument.dll`, `System.Xml.XPath.dll`

## Мінімальний приклад · .cs

```csharp
using System.Xml.XPath;

System.Console.WriteLine(typeof(XPathDocument).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Xml.XPath;
using System;

var doc = new XPathDocument(new System.IO.StringReader("<x><n>42</n></x>"));
Console.WriteLine(doc.CreateNavigator().Evaluate("string(/x/n)"));
```

## Дивіться також

- [Microsoft Learn · System.Xml.XPath](https://learn.microsoft.com/dotnet/api/system.xml.xpath?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
