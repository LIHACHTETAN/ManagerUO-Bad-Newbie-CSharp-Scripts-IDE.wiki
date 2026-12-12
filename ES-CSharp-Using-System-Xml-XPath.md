[Українська](CSharp-Using-System-Xml-XPath) · [Русский](RU-CSharp-Using-System-Xml-XPath) · [English](EN-CSharp-Using-System-Xml-XPath) · [Deutsch](DE-CSharp-Using-System-Xml-XPath) · [Français](FR-CSharp-Using-System-Xml-XPath) · [Italiano](IT-CSharp-Using-System-Xml-XPath) · [Español](ES-CSharp-Using-System-Xml-XPath) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-XPath) · [日本語](JA-CSharp-Using-System-Xml-XPath) · [한국어](KO-CSharp-Using-System-Xml-XPath)

# `using System.Xml.XPath;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Ejecuta expresiones de ruta sobre XML y proporciona navegadores.

Tipo representativo `XPathDocument`.

## Cuándo usarlo

Usa `XPathDocument` y `CreateNavigator` para aplicar la misma consulta XPath a documentos con estructuras similares.

## Disponibilidad en el motor

- Directiva explícita `using System.Xml.XPath;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.XPath.XDocument.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XPath.XDocument.dll`, `System.Xml.XPath.dll`

## Ejemplo breve · .cs

```csharp
using System.Xml.XPath;

System.Console.WriteLine(typeof(XPathDocument).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Xml.XPath;
using System;

var doc = new XPathDocument(new System.IO.StringReader("<x><n>42</n></x>"));
Console.WriteLine(doc.CreateNavigator().Evaluate("string(/x/n)"));
```

## Temas relacionados

- [Microsoft Learn · System.Xml.XPath](https://learn.microsoft.com/dotnet/api/system.xml.xpath?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
