[Українська](CSharp-Using-System-Reflection-Metadata-Ecma335) · [Русский](RU-CSharp-Using-System-Reflection-Metadata-Ecma335) · [English](EN-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Deutsch](DE-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Français](FR-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Italiano](IT-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Español](ES-CSharp-Using-System-Reflection-Metadata-Ecma335) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-Metadata-Ecma335) · [日本語](JA-CSharp-Using-System-Reflection-Metadata-Ecma335) · [한국어](KO-CSharp-Using-System-Reflection-Metadata-Ecma335)

# `using System.Reflection.Metadata.Ecma335;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Construye o decodifica tablas y tokens de metadatos de ECMA-335.

Tipo representativo `MetadataBuilder`.

## Cuándo usarlo

Usa `MetadataBuilder.GetOrAddString` para obtener un identificador del montón de cadenas para una fila de metadatos .NET.

## Disponibilidad en el motor

- Directiva explícita `using System.Reflection.Metadata.Ecma335;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Reflection.Metadata.dll`

## Ejemplo breve · .cs

```csharp
using System.Reflection.Metadata.Ecma335;

System.Console.WriteLine(typeof(MetadataBuilder).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Reflection.Metadata.Ecma335;
using System;

var tables = new MetadataBuilder();
var name = tables.GetOrAddString("Example");
Console.WriteLine(name.IsNil);
```

## Temas relacionados

- [Microsoft Learn · System.Reflection.Metadata.Ecma335](https://learn.microsoft.com/dotnet/api/system.reflection.metadata.ecma335?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
