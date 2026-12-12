[Українська](CSharp-Using-System-Xml-Xsl) · [Русский](RU-CSharp-Using-System-Xml-Xsl) · [English](EN-CSharp-Using-System-Xml-Xsl) · [Deutsch](DE-CSharp-Using-System-Xml-Xsl) · [Français](FR-CSharp-Using-System-Xml-Xsl) · [Italiano](IT-CSharp-Using-System-Xml-Xsl) · [Español](ES-CSharp-Using-System-Xml-Xsl) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Xsl) · [日本語](JA-CSharp-Using-System-Xml-Xsl) · [한국어](KO-CSharp-Using-System-Xml-Xsl)

# `using System.Xml.Xsl;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Параметры и выполнение XSLT-преобразований XML.

Основной тип `XsltArgumentList`.

## Когда использовать

Передавайте параметры через `XsltArgumentList`, когда одно XSLT-преобразование должно поддерживать несколько режимов вывода, например разный лимит записей.

## Подключение в движке

- Явная директива `using System.Xml.Xsl;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.Xml.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## Короткий пример · .cs

```csharp
using System.Xml.Xsl;

System.Console.WriteLine(typeof(XsltArgumentList).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Xml.Xsl;
using System;

var arguments = new XsltArgumentList();
arguments.AddParam("limit", "", 5);
Console.WriteLine(arguments.GetParam("limit", ""));
```

## См. также

- [Microsoft Learn · System.Xml.Xsl](https://learn.microsoft.com/dotnet/api/system.xml.xsl?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
