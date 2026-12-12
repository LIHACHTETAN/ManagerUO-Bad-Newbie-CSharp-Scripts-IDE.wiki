[Українська](CSharp-Using-System-Xml-Schema) · [Русский](RU-CSharp-Using-System-Xml-Schema) · [English](EN-CSharp-Using-System-Xml-Schema) · [Deutsch](DE-CSharp-Using-System-Xml-Schema) · [Français](FR-CSharp-Using-System-Xml-Schema) · [Italiano](IT-CSharp-Using-System-Xml-Schema) · [Español](ES-CSharp-Using-System-Xml-Schema) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Schema) · [日本語](JA-CSharp-Using-System-Xml-Schema) · [한국어](KO-CSharp-Using-System-Xml-Schema)

# `using System.Xml.Schema;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Carga esquemas XSD y valida la estructura de documentos XML.

Tipo representativo `XmlSchemaSet`.

## Cuándo usarlo

Reúne los XSD en un `XmlSchemaSet` si una importación debe validar su estructura XML con esquemas preparados.

## Disponibilidad en el motor

- Directiva explícita `using System.Xml.Schema;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XDocument.dll`

## Ejemplo breve · .cs

```csharp
using System.Xml.Schema;

System.Console.WriteLine(typeof(XmlSchemaSet).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Xml.Schema;
using System;

var schemas = new XmlSchemaSet();
Console.WriteLine(schemas.Count);
```

## Temas relacionados

- [Microsoft Learn · System.Xml.Schema](https://learn.microsoft.com/dotnet/api/system.xml.schema?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
