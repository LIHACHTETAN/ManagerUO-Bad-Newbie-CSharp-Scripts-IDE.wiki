[Українська](CSharp-Using-Microsoft-VisualBasic) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic) · [English](EN-CSharp-Using-Microsoft-VisualBasic) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic) · [Français](FR-CSharp-Using-Microsoft-VisualBasic) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic) · [Español](ES-CSharp-Using-Microsoft-VisualBasic) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic)

# `using Microsoft.VisualBasic;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Funciones de cadenas y conversiones compartidas con Visual Basic.

Tipo representativo `Strings`.

## Cuándo usarlo

Conserva el comportamiento de una rutina VB migrada que extrae los últimos caracteres de un identificador.

## Disponibilidad en el motor

- Directiva explícita `using Microsoft.VisualBasic;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `Microsoft.VisualBasic.Core.dll`
- El ensamblado reenvía tipos a otra DLL `Microsoft.VisualBasic.Core.dll`, `System.CodeDom.dll`

## Ejemplo breve · .cs

```csharp
using Microsoft.VisualBasic;

System.Console.WriteLine(typeof(Strings).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using Microsoft.VisualBasic;

Console.WriteLine(Strings.Right("ore-0042", 4));
```

## Temas relacionados

- [Microsoft Learn · Microsoft.VisualBasic](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic?view=net-10.0`
