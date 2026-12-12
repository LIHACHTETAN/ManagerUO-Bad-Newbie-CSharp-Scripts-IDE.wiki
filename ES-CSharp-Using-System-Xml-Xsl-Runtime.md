[Українська](CSharp-Using-System-Xml-Xsl-Runtime) · [Русский](RU-CSharp-Using-System-Xml-Xsl-Runtime) · [English](EN-CSharp-Using-System-Xml-Xsl-Runtime) · [Deutsch](DE-CSharp-Using-System-Xml-Xsl-Runtime) · [Français](FR-CSharp-Using-System-Xml-Xsl-Runtime) · [Italiano](IT-CSharp-Using-System-Xml-Xsl-Runtime) · [Español](ES-CSharp-Using-System-Xml-Xsl-Runtime) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Xsl-Runtime) · [日本語](JA-CSharp-Using-System-Xml-Xsl-Runtime) · [한국어](KO-CSharp-Using-System-Xml-Xsl-Runtime)

# `using System.Xml.Xsl.Runtime;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contiene la infraestructura de ejecución del código generado a partir de hojas de estilo.

Tipo representativo `XmlQueryRuntime`.

## Cuándo usarlo

Inspecciona `XmlQueryRuntime` para diagnosticar detalles internos del XSLT compilado y ejecuta normalmente las transformaciones con `XslCompiledTransform`.

## Disponibilidad en el motor

- Directiva explícita `using System.Xml.Xsl.Runtime;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.Xml.dll`

## Ejemplo breve · .cs

```csharp
using System.Xml.Xsl.Runtime;

System.Console.WriteLine(typeof(XmlQueryRuntime).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Xml.Xsl.Runtime;
using System;

Console.WriteLine(typeof(XmlQueryRuntime).Namespace);
```

## Temas relacionados

- [Microsoft Learn · System.Xml.Xsl.Runtime](https://learn.microsoft.com/dotnet/api/system.xml.xsl.runtime?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
