[Українська](CSharp-Using-System-Xml-Schema) · [Русский](RU-CSharp-Using-System-Xml-Schema) · [English](EN-CSharp-Using-System-Xml-Schema) · [Deutsch](DE-CSharp-Using-System-Xml-Schema) · [Français](FR-CSharp-Using-System-Xml-Schema) · [Italiano](IT-CSharp-Using-System-Xml-Schema) · [Español](ES-CSharp-Using-System-Xml-Schema) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Schema) · [日本語](JA-CSharp-Using-System-Xml-Schema) · [한국어](KO-CSharp-Using-System-Xml-Schema)

# `using System.Xml.Schema;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Завантаження XSD й перевірка структури XML-документа.

Основний тип `XmlSchemaSet`.

## Коли використовувати

Зберіть пов’язані XSD у `XmlSchemaSet`, коли перед імпортом документа потрібно перевірити структуру XML за заздалегідь підготовленими схемами.

## Підключення в рушії

- Явна директива `using System.Xml.Schema;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XDocument.dll`

## Мінімальний приклад · .cs

```csharp
using System.Xml.Schema;

System.Console.WriteLine(typeof(XmlSchemaSet).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Xml.Schema;
using System;

var schemas = new XmlSchemaSet();
Console.WriteLine(schemas.Count);
```

## Дивіться також

- [Microsoft Learn · System.Xml.Schema](https://learn.microsoft.com/dotnet/api/system.xml.schema?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
