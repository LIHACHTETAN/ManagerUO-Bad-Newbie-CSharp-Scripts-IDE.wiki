[Українська](CSharp-Using-System-Xml-Schema) · [Русский](RU-CSharp-Using-System-Xml-Schema) · [English](EN-CSharp-Using-System-Xml-Schema) · [Deutsch](DE-CSharp-Using-System-Xml-Schema) · [Français](FR-CSharp-Using-System-Xml-Schema) · [Italiano](IT-CSharp-Using-System-Xml-Schema) · [Español](ES-CSharp-Using-System-Xml-Schema) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Schema) · [日本語](JA-CSharp-Using-System-Xml-Schema) · [한국어](KO-CSharp-Using-System-Xml-Schema)

# `using System.Xml.Schema;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Загрузка XSD и проверка структуры XML-документа.

Основной тип `XmlSchemaSet`.

## Когда использовать

Соберите связанные XSD в `XmlSchemaSet`, когда перед импортом документа нужно проверить структуру XML по заранее подготовленным схемам.

## Подключение в движке

- Явная директива `using System.Xml.Schema;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XDocument.dll`

## Короткий пример · .cs

```csharp
using System.Xml.Schema;

System.Console.WriteLine(typeof(XmlSchemaSet).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Xml.Schema;
using System;

var schemas = new XmlSchemaSet();
Console.WriteLine(schemas.Count);
```

## См. также

- [Microsoft Learn · System.Xml.Schema](https://learn.microsoft.com/dotnet/api/system.xml.schema?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
