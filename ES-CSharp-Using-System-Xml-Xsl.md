[Українська](CSharp-Using-System-Xml-Xsl) · [Русский](RU-CSharp-Using-System-Xml-Xsl) · [English](EN-CSharp-Using-System-Xml-Xsl) · [Deutsch](DE-CSharp-Using-System-Xml-Xsl) · [Français](FR-CSharp-Using-System-Xml-Xsl) · [Italiano](IT-CSharp-Using-System-Xml-Xsl) · [Español](ES-CSharp-Using-System-Xml-Xsl) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Xsl) · [日本語](JA-CSharp-Using-System-Xml-Xsl) · [한국어](KO-CSharp-Using-System-Xml-Xsl)

# `using System.Xml.Xsl;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Configura los argumentos XSLT y ejecuta transformaciones de hojas de estilo.

Tipo representativo `XsltArgumentList`.

## Cuándo usarlo

Parametriza una transformación XSLT reutilizable con `XsltArgumentList`, por ejemplo para dar un límite de elementos a cada informe.

## Disponibilidad en el motor

- Directiva explícita `using System.Xml.Xsl;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.Xml.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## Ejemplo breve · .cs

```csharp
using System.Xml.Xsl;

System.Console.WriteLine(typeof(XsltArgumentList).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Xml.Xsl;
using System;

var arguments = new XsltArgumentList();
arguments.AddParam("limit", "", 5);
Console.WriteLine(arguments.GetParam("limit", ""));
```

## Temas relacionados

- [Microsoft Learn · System.Xml.Xsl](https://learn.microsoft.com/dotnet/api/system.xml.xsl?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
