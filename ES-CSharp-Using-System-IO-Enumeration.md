[Українська](CSharp-Using-System-IO-Enumeration) · [Русский](RU-CSharp-Using-System-IO-Enumeration) · [English](EN-CSharp-Using-System-IO-Enumeration) · [Deutsch](DE-CSharp-Using-System-IO-Enumeration) · [Français](FR-CSharp-Using-System-IO-Enumeration) · [Italiano](IT-CSharp-Using-System-IO-Enumeration) · [Español](ES-CSharp-Using-System-IO-Enumeration) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Enumeration) · [日本語](JA-CSharp-Using-System-IO-Enumeration) · [한국어](KO-CSharp-Using-System-IO-Enumeration)

# `using System.IO.Enumeration;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Compara nombres de archivo con patrones y permite personalizar la enumeración de directorios.

Tipo representativo `FileSystemName`.

## Cuándo usarlo

Al recorrer un directorio, selecciona los nombres `.csx` con `FileSystemName.MatchesSimpleExpression` y configura la distinción entre mayúsculas y minúsculas según las reglas del proyecto.

## Disponibilidad en el motor

- Directiva explícita `using System.IO.Enumeration;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Ejemplo breve · .cs

```csharp
using System.IO.Enumeration;

System.Console.WriteLine(typeof(FileSystemName).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.IO.Enumeration;
using System;

Console.WriteLine(FileSystemName.MatchesSimpleExpression("*.csx", "demo.csx"));
```

## Temas relacionados

- [Microsoft Learn · System.IO.Enumeration](https://learn.microsoft.com/dotnet/api/system.io.enumeration?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
