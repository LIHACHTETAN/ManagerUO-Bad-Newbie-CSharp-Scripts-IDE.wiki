[Українська](CSharp-Using-System-Drawing-Printing) · [Русский](RU-CSharp-Using-System-Drawing-Printing) · [English](EN-CSharp-Using-System-Drawing-Printing) · [Deutsch](DE-CSharp-Using-System-Drawing-Printing) · [Français](FR-CSharp-Using-System-Drawing-Printing) · [Italiano](IT-CSharp-Using-System-Drawing-Printing) · [Español](ES-CSharp-Using-System-Drawing-Printing) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Printing) · [日本語](JA-CSharp-Using-System-Drawing-Printing) · [한국어](KO-CSharp-Using-System-Drawing-Printing)

# `using System.Drawing.Printing;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Diseño de página, configuración y trabajos de impresión de Windows.

Tipo representativo `Duplex`.

## Cuándo usarlo

Define el lado de encuadernación o la impresión por una cara antes de abrir la impresora.

## Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Drawing.Printing;`
- Ensamblados `System.Drawing.Common.dll`
- El ensamblado reenvía tipos a otra DLL `System.Drawing.Common.dll`, `System.Security.Permissions.dll`

## Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Drawing.Printing;

System.Console.WriteLine(typeof(Duplex).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Drawing.Printing;

Duplex mode = Duplex.Simplex;
Console.WriteLine(mode);
```

## Temas relacionados

- [Microsoft Learn · System.Drawing.Printing](https://learn.microsoft.com/dotnet/api/system.drawing.printing?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.printing?view=dotnet-plat-ext-10.0`
