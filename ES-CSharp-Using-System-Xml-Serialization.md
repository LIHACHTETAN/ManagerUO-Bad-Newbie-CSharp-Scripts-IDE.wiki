[Українська](CSharp-Using-System-Xml-Serialization) · [Русский](RU-CSharp-Using-System-Xml-Serialization) · [English](EN-CSharp-Using-System-Xml-Serialization) · [Deutsch](DE-CSharp-Using-System-Xml-Serialization) · [Français](FR-CSharp-Using-System-Xml-Serialization) · [Italiano](IT-CSharp-Using-System-Xml-Serialization) · [Español](ES-CSharp-Using-System-Xml-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Serialization) · [日本語](JA-CSharp-Using-System-Xml-Serialization) · [한국어](KO-CSharp-Using-System-Xml-Serialization)

# `using System.Xml.Serialization;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Asigna los contratos de datos públicos de .NET a elementos y atributos XML.

Tipo representativo `XmlSerializer`.

## Cuándo usarlo

Usa `XmlSerializer` si el cliente espera XML generado a partir de miembros públicos o de un valor tipado simple.

## Disponibilidad en el motor

- Directiva explícita `using System.Xml.Serialization;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.Xml.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XmlSerializer.dll`

## Ejemplo breve · .cs

```csharp
using System.Xml.Serialization;

System.Console.WriteLine(typeof(XmlSerializer).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Xml.Serialization;
using System;

var serializer = new XmlSerializer(typeof(int));
using var text = new System.IO.StringWriter();
serializer.Serialize(text, 42);
Console.WriteLine(text.ToString());
```

## Temas relacionados

- [Microsoft Learn · System.Xml.Serialization](https://learn.microsoft.com/dotnet/api/system.xml.serialization?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
