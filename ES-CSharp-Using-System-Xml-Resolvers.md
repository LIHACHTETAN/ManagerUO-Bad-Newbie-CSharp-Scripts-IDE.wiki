[Українська](CSharp-Using-System-Xml-Resolvers) · [Русский](RU-CSharp-Using-System-Xml-Resolvers) · [English](EN-CSharp-Using-System-Xml-Resolvers) · [Deutsch](DE-CSharp-Using-System-Xml-Resolvers) · [Français](FR-CSharp-Using-System-Xml-Resolvers) · [Italiano](IT-CSharp-Using-System-Xml-Resolvers) · [Español](ES-CSharp-Using-System-Xml-Resolvers) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Resolvers) · [日本語](JA-CSharp-Using-System-Xml-Resolvers) · [한국어](KO-CSharp-Using-System-Xml-Resolvers)

# `using System.Xml.Resolvers;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Resuelve entidades XML a partir de datos precargados para el procesamiento expresamente sin conexión.

Tipo representativo `XmlPreloadedResolver`.

## Cuándo usarlo

Usa `XmlPreloadedResolver` para resolver recursos XML conocidos desde copias precargadas, incluso sin conexión.

## Disponibilidad en el motor

- Directiva explícita `using System.Xml.Resolvers;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.Xml.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## Ejemplo breve · .cs

```csharp
using System.Xml.Resolvers;

System.Console.WriteLine(typeof(XmlPreloadedResolver).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Xml.Resolvers;
using System;

var resolver = new XmlPreloadedResolver(null, XmlKnownDtds.None);
Console.WriteLine(resolver.GetType().Name);
```

## Temas relacionados

- [Microsoft Learn · System.Xml.Resolvers](https://learn.microsoft.com/dotnet/api/system.xml.resolvers?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
