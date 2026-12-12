[Українська](CSharp-Using-System-Xml-Xsl-Runtime) · [Русский](RU-CSharp-Using-System-Xml-Xsl-Runtime) · [English](EN-CSharp-Using-System-Xml-Xsl-Runtime) · [Deutsch](DE-CSharp-Using-System-Xml-Xsl-Runtime) · [Français](FR-CSharp-Using-System-Xml-Xsl-Runtime) · [Italiano](IT-CSharp-Using-System-Xml-Xsl-Runtime) · [Español](ES-CSharp-Using-System-Xml-Xsl-Runtime) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Xsl-Runtime) · [日本語](JA-CSharp-Using-System-Xml-Xsl-Runtime) · [한국어](KO-CSharp-Using-System-Xml-Xsl-Runtime)

# `using System.Xml.Xsl.Runtime;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Инфраструктура выполнения сгенерированных XSLT-преобразований.

Основной тип `XmlQueryRuntime`.

## Когда использовать

Изучайте `XmlQueryRuntime`, когда диагностика касается внутреннего исполнения скомпилированного XSLT; приложения запускают преобразование через `XslCompiledTransform`.

## Подключение в движке

- Явная директива `using System.Xml.Xsl.Runtime;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.Xml.dll`

## Короткий пример · .cs

```csharp
using System.Xml.Xsl.Runtime;

System.Console.WriteLine(typeof(XmlQueryRuntime).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Xml.Xsl.Runtime;
using System;

Console.WriteLine(typeof(XmlQueryRuntime).Namespace);
```

## См. также

- [Microsoft Learn · System.Xml.Xsl.Runtime](https://learn.microsoft.com/dotnet/api/system.xml.xsl.runtime?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
