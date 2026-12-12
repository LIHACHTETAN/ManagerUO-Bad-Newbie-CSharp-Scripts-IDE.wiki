[Українська](CSharp-Using-Microsoft-VisualBasic-FileIO) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic-FileIO) · [English](EN-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Français](FR-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Español](ES-CSharp-Using-Microsoft-VisualBasic-FileIO) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic-FileIO) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic-FileIO) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic-FileIO)

# `using Microsoft.VisualBasic.FileIO;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Analizador de texto y operaciones con archivos de Visual Basic.

Tipo representativo `TextFieldParser`.

## Cuándo usarlo

Lee campos CSV entre comillas mediante TextFieldParser.

## Disponibilidad en el motor

- Directiva explícita `using Microsoft.VisualBasic.FileIO;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `Microsoft.VisualBasic.Core.dll`
- El ensamblado reenvía tipos a otra DLL `Microsoft.VisualBasic.Core.dll`

## Ejemplo breve · .cs

```csharp
using Microsoft.VisualBasic.FileIO;

System.Console.WriteLine(typeof(TextFieldParser).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.VisualBasic.FileIO;

using var input = new System.IO.StringReader("\"Iron, pure\",42");
using var parser = new TextFieldParser(input);
parser.SetDelimiters(",");
Console.WriteLine(parser.ReadFields()![0]);
```

## Temas relacionados

- [Microsoft Learn · Microsoft.VisualBasic.FileIO](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0`
