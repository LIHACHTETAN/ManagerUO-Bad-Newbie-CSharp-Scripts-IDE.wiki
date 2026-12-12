[Українська](CSharp-Using-System-Drawing-Drawing2D) · [Русский](RU-CSharp-Using-System-Drawing-Drawing2D) · [English](EN-CSharp-Using-System-Drawing-Drawing2D) · [Deutsch](DE-CSharp-Using-System-Drawing-Drawing2D) · [Français](FR-CSharp-Using-System-Drawing-Drawing2D) · [Italiano](IT-CSharp-Using-System-Drawing-Drawing2D) · [Español](ES-CSharp-Using-System-Drawing-Drawing2D) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Drawing2D) · [日本語](JA-CSharp-Using-System-Drawing-Drawing2D) · [한국어](KO-CSharp-Using-System-Drawing-Drawing2D)

# `using System.Drawing.Drawing2D;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Trazados, transformaciones y opciones de representación 2D para GDI+ de Windows.

Tipo representativo `SmoothingMode`.

## Cuándo usarlo

Selecciona el suavizado antes de dibujar formas vectoriales con System.Drawing.Common.

## Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Drawing.Drawing2D;`
- Ensamblados `System.Drawing.Common.dll`
- El ensamblado reenvía tipos a otra DLL `System.Drawing.Common.dll`

## Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Drawing.Drawing2D;

System.Console.WriteLine(typeof(SmoothingMode).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Drawing.Drawing2D;

SmoothingMode smoothing = SmoothingMode.AntiAlias;
Console.WriteLine(smoothing);
```

## Temas relacionados

- [Microsoft Learn · System.Drawing.Drawing2D](https://learn.microsoft.com/dotnet/api/system.drawing.drawing2d?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.drawing2d?view=dotnet-plat-ext-10.0`
