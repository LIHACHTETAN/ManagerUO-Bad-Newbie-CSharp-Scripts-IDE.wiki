# Espacios de nombres de C# 2

<a name="entry-csharp-using-system-drawing-configuration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-configuration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-configuration)

<a name="entry-csharp-using-system-drawing-configuration-using-systemdrawingconfiguration"></a>
## `using System.Drawing.Configuration;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-configuration-propósito"></a>
### Propósito

Metadatos heredados de configuración de System.Drawing.

Tipo representativo `SystemDrawingSection`.

<a name="entry-csharp-using-system-drawing-configuration-cuándo-usarlo"></a>
### Cuándo usarlo

Identifica opciones de dibujo antiguas al migrar desde .NET Framework y comprueba la referencia necesaria.

<a name="entry-csharp-using-system-drawing-configuration-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Drawing.Configuration;`
- Ensamblados `System.Configuration.ConfigurationManager.dll`
- El ensamblado reenvía tipos a otra DLL `System.Configuration.ConfigurationManager.dll`

<a name="entry-csharp-using-system-drawing-configuration-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Drawing.Configuration;

System.Console.WriteLine(typeof(SystemDrawingSection).Name);
```

<a name="entry-csharp-using-system-drawing-configuration-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Drawing.Configuration;

Console.WriteLine(typeof(SystemDrawingSection).FullName);
```

<a name="entry-csharp-using-system-drawing-configuration-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Drawing.Configuration](https://learn.microsoft.com/dotnet/api/system.drawing.configuration?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.configuration?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-design"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Deutsch](DE-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [Italiano](IT-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-design) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-design)

<a name="entry-csharp-using-system-drawing-design-using-systemdrawingdesign"></a>
## `using System.Drawing.Design;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-design-propósito"></a>
### Propósito

Editores gráficos de diseño y tipos para categorías de herramientas.

Tipo representativo `CategoryNameCollection`.

<a name="entry-csharp-using-system-drawing-design-cuándo-usarlo"></a>
### Cuándo usarlo

Usa un tipo de categoría gráfica al mantener un entorno de diseño de Windows.

<a name="entry-csharp-using-system-drawing-design-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Drawing.Design;`
- Ensamblados `System.Drawing.Common.dll`
- El ensamblado reenvía tipos a otra DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-design-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Drawing.Design;

System.Console.WriteLine(typeof(CategoryNameCollection).Name);
```

<a name="entry-csharp-using-system-drawing-design-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Drawing.Design;

Console.WriteLine(typeof(CategoryNameCollection).Assembly.GetName().Name);
```

<a name="entry-csharp-using-system-drawing-design-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Drawing.Design](https://learn.microsoft.com/dotnet/api/system.drawing.design?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.design?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-drawing2d"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [English](EN-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-drawing2d) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-drawing2d) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-drawing2d)

<a name="entry-csharp-using-system-drawing-drawing2d-using-systemdrawingdrawing2d"></a>
## `using System.Drawing.Drawing2D;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-drawing2d-propósito"></a>
### Propósito

Trazados, transformaciones y opciones de representación 2D para GDI+ de Windows.

Tipo representativo `SmoothingMode`.

<a name="entry-csharp-using-system-drawing-drawing2d-cuándo-usarlo"></a>
### Cuándo usarlo

Selecciona el suavizado antes de dibujar formas vectoriales con System.Drawing.Common.

<a name="entry-csharp-using-system-drawing-drawing2d-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Drawing.Drawing2D;`
- Ensamblados `System.Drawing.Common.dll`
- El ensamblado reenvía tipos a otra DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-drawing2d-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Drawing.Drawing2D;

System.Console.WriteLine(typeof(SmoothingMode).Name);
```

<a name="entry-csharp-using-system-drawing-drawing2d-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Drawing.Drawing2D;

SmoothingMode smoothing = SmoothingMode.AntiAlias;
Console.WriteLine(smoothing);
```

<a name="entry-csharp-using-system-drawing-drawing2d-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Drawing.Drawing2D](https://learn.microsoft.com/dotnet/api/system.drawing.drawing2d?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.drawing2d?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-imaging"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-imaging) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-imaging)

<a name="entry-csharp-using-system-drawing-imaging-using-systemdrawingimaging"></a>
## `using System.Drawing.Imaging;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-imaging-propósito"></a>
### Propósito

Diseños de píxeles, códecs y tipos de transformación de imágenes.

Tipo representativo `PixelFormat`.

<a name="entry-csharp-using-system-drawing-imaging-cuándo-usarlo"></a>
### Cuándo usarlo

Elige un formato de píxeles con canales separados para alfa, rojo, verde y azul.

<a name="entry-csharp-using-system-drawing-imaging-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Drawing.Imaging;`
- Ensamblados `System.Drawing.Common.dll`
- El ensamblado reenvía tipos a otra DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-imaging-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Drawing.Imaging;

System.Console.WriteLine(typeof(PixelFormat).Name);
```

<a name="entry-csharp-using-system-drawing-imaging-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Drawing.Imaging;

PixelFormat format = PixelFormat.Format32bppArgb;
Console.WriteLine(format);
```

<a name="entry-csharp-using-system-drawing-imaging-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Drawing.Imaging](https://learn.microsoft.com/dotnet/api/system.drawing.imaging?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.imaging?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-printing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-printing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-printing)

<a name="entry-csharp-using-system-drawing-printing-using-systemdrawingprinting"></a>
## `using System.Drawing.Printing;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-printing-propósito"></a>
### Propósito

Diseño de página, configuración y trabajos de impresión de Windows.

Tipo representativo `Duplex`.

<a name="entry-csharp-using-system-drawing-printing-cuándo-usarlo"></a>
### Cuándo usarlo

Define el lado de encuadernación o la impresión por una cara antes de abrir la impresora.

<a name="entry-csharp-using-system-drawing-printing-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Drawing.Printing;`
- Ensamblados `System.Drawing.Common.dll`
- El ensamblado reenvía tipos a otra DLL `System.Drawing.Common.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-drawing-printing-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Drawing.Printing;

System.Console.WriteLine(typeof(Duplex).Name);
```

<a name="entry-csharp-using-system-drawing-printing-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Drawing.Printing;

Duplex mode = Duplex.Simplex;
Console.WriteLine(mode);
```

<a name="entry-csharp-using-system-drawing-printing-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Drawing.Printing](https://learn.microsoft.com/dotnet/api/system.drawing.printing?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.printing?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing-text"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-01#entry-csharp-using-system-drawing-text) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing-text)

<a name="entry-csharp-using-system-drawing-text-using-systemdrawingtext"></a>
## `using System.Drawing.Text;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-text-propósito"></a>
### Propósito

Indicaciones de representación de texto y colecciones de fuentes de GDI+.

Tipo representativo `TextRenderingHint`.

<a name="entry-csharp-using-system-drawing-text-cuándo-usarlo"></a>
### Cuándo usarlo

Selecciona el suavizado de un rótulo en una aplicación de dibujo de Windows.

<a name="entry-csharp-using-system-drawing-text-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Drawing.Text;`
- Ensamblados `System.Drawing.Common.dll`
- El ensamblado reenvía tipos a otra DLL `System.Drawing.Common.dll`

<a name="entry-csharp-using-system-drawing-text-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Drawing.Text;

System.Console.WriteLine(typeof(TextRenderingHint).Name);
```

<a name="entry-csharp-using-system-drawing-text-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Drawing.Text;

TextRenderingHint style = TextRenderingHint.AntiAliasGridFit;
Console.WriteLine(style);
```

<a name="entry-csharp-using-system-drawing-text-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Drawing.Text](https://learn.microsoft.com/dotnet/api/system.drawing.text?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.text?view=dotnet-plat-ext-10.0`


<a name="entry-csharp-using-system-drawing"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-drawing)

<a name="entry-csharp-using-system-drawing-using-systemdrawing"></a>
## `using System.Drawing;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-drawing-propósito"></a>
### Propósito

Geometría 2D y colores. El ejemplo emplea primitivas portables.

Tipo representativo `Rectangle`.

<a name="entry-csharp-using-system-drawing-cuándo-usarlo"></a>
### Cuándo usarlo

Comprueba si un punto cae dentro de un rectángulo de la interfaz antes de dibujar o dirigir una entrada.

<a name="entry-csharp-using-system-drawing-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Drawing;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Primitives.dll`
- El ensamblado reenvía tipos a otra DLL `System.ComponentModel.TypeConverter.dll`, `System.Drawing.Common.dll`, `System.Drawing.Primitives.dll`

<a name="entry-csharp-using-system-drawing-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Drawing;

System.Console.WriteLine(typeof(Rectangle).Name);
```

<a name="entry-csharp-using-system-drawing-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Drawing;

var journal = new Rectangle(10, 20, 180, 60);
Console.WriteLine(journal.Contains(new Point(30, 35)));
```

<a name="entry-csharp-using-system-drawing-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Drawing](https://learn.microsoft.com/dotnet/api/system.drawing?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing?view=net-10.0`


<a name="entry-csharp-using-system-dynamic"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-dynamic)

<a name="entry-csharp-using-system-dynamic-using-systemdynamic"></a>
## `using System.Dynamic;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-dynamic-propósito"></a>
### Propósito

Abstracciones de enlace dinámico y estructuras de objetos ampliables.

Tipo representativo `ExpandoObject`.

<a name="entry-csharp-using-system-dynamic-cuándo-usarlo"></a>
### Cuándo usarlo

Crea un objeto temporal cuyos miembros se agregan en tiempo de ejecución desde un adaptador de compatibilidad.

<a name="entry-csharp-using-system-dynamic-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Dynamic;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Linq.Expressions.dll`
- El ensamblado reenvía tipos a otra DLL `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-dynamic-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Dynamic;

System.Console.WriteLine(typeof(ExpandoObject).Name);
```

<a name="entry-csharp-using-system-dynamic-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Dynamic;

dynamic row = new ExpandoObject();
row.Quantity = 42;
Console.WriteLine(row.Quantity);
```

<a name="entry-csharp-using-system-dynamic-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Dynamic](https://learn.microsoft.com/dotnet/api/system.dynamic?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.dynamic?view=net-10.0`


<a name="entry-csharp-using-system-formats-asn1"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-asn1)

<a name="entry-csharp-using-system-formats-asn1-using-systemformatsasn1"></a>
## `using System.Formats.Asn1;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-formats-asn1-propósito"></a>
### Propósito

Lectores y escritores binarios ASN.1 para BER, CER y DER.

Tipo representativo `AsnReader`.

<a name="entry-csharp-using-system-formats-asn1-cuándo-usarlo"></a>
### Cuándo usarlo

Decodifica un campo entero DER de un certificado local o de datos de prueba.

<a name="entry-csharp-using-system-formats-asn1-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Formats.Asn1;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Formats.Asn1.dll`

<a name="entry-csharp-using-system-formats-asn1-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Formats.Asn1;

System.Console.WriteLine(typeof(AsnReader).Name);
```

<a name="entry-csharp-using-system-formats-asn1-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Formats.Asn1;

var reader = new AsnReader(new byte[] { 0x02, 0x01, 0x2A }, AsnEncodingRules.DER);
Console.WriteLine(reader.ReadInteger());
```

<a name="entry-csharp-using-system-formats-asn1-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Formats.Asn1](https://learn.microsoft.com/dotnet/api/system.formats.asn1?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.asn1?view=net-10.0`


<a name="entry-csharp-using-system-formats-tar"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-formats-tar)

<a name="entry-csharp-using-system-formats-tar-using-systemformatstar"></a>
## `using System.Formats.Tar;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-formats-tar-propósito"></a>
### Propósito

Lectura y escritura de encabezados y entradas de archivos TAR.

Tipo representativo `TarWriter`.

<a name="entry-csharp-using-system-formats-tar-cuándo-usarlo"></a>
### Cuándo usarlo

Crea un archivo pequeño en memoria antes de guardar o transferir sus bytes.

<a name="entry-csharp-using-system-formats-tar-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Formats.Tar;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Formats.Tar.dll`

<a name="entry-csharp-using-system-formats-tar-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Formats.Tar;

System.Console.WriteLine(typeof(TarWriter).Name);
```

<a name="entry-csharp-using-system-formats-tar-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System;
using System.Formats.Tar;

using var archive = new System.IO.MemoryStream();
using var data = new System.IO.MemoryStream("42"u8.ToArray());
using (var writer = new TarWriter(archive, leaveOpen: true))
    writer.WriteEntry(new PaxTarEntry(TarEntryType.RegularFile, "count.txt") { DataStream = data });
archive.Position = 0;
using var reader = new TarReader(archive);
Console.WriteLine(reader.GetNextEntry()!.Name);
```

<a name="entry-csharp-using-system-formats-tar-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Formats.Tar](https://learn.microsoft.com/dotnet/api/system.formats.tar?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.tar?view=net-10.0`


<a name="entry-csharp-using-system-io-compression"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-compression)

<a name="entry-csharp-using-system-io-compression-using-systemiocompression"></a>
## `using System.IO.Compression;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-compression-propósito"></a>
### Propósito

Comprime flujos y crea o lee archivos ZIP.

Tipo representativo `ZipArchive`.

<a name="entry-csharp-using-system-io-compression-cuándo-usarlo"></a>
### Cuándo usarlo

Para reunir varios archivos en un ZIP, asigna un nombre a cada entrada con `ZipArchive.CreateEntry` y libera el archivo ZIP para finalizarlo.

<a name="entry-csharp-using-system-io-compression-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.IO.Compression;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`
- El ensamblado reenvía tipos a otra DLL `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`

<a name="entry-csharp-using-system-io-compression-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.IO.Compression;

System.Console.WriteLine(typeof(ZipArchive).Name);
```

<a name="entry-csharp-using-system-io-compression-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.IO.Compression;
using System;

using var memory = new System.IO.MemoryStream();
using var zip = new ZipArchive(memory, ZipArchiveMode.Create);
Console.WriteLine(zip.CreateEntry("notes.txt").Name);
```

<a name="entry-csharp-using-system-io-compression-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.IO.Compression](https://learn.microsoft.com/dotnet/api/system.io.compression?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-enumeration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-enumeration)

<a name="entry-csharp-using-system-io-enumeration-using-systemioenumeration"></a>
## `using System.IO.Enumeration;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-enumeration-propósito"></a>
### Propósito

Compara nombres de archivo con patrones y permite personalizar la enumeración de directorios.

Tipo representativo `FileSystemName`.

<a name="entry-csharp-using-system-io-enumeration-cuándo-usarlo"></a>
### Cuándo usarlo

Al recorrer un directorio, selecciona los nombres `.csx` con `FileSystemName.MatchesSimpleExpression` y configura la distinción entre mayúsculas y minúsculas según las reglas del proyecto.

<a name="entry-csharp-using-system-io-enumeration-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.IO.Enumeration;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-io-enumeration-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.IO.Enumeration;

System.Console.WriteLine(typeof(FileSystemName).Name);
```

<a name="entry-csharp-using-system-io-enumeration-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.IO.Enumeration;
using System;

Console.WriteLine(FileSystemName.MatchesSimpleExpression("*.csx", "demo.csx"));
```

<a name="entry-csharp-using-system-io-enumeration-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.IO.Enumeration](https://learn.microsoft.com/dotnet/api/system.io.enumeration?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-isolatedstorage"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-isolatedstorage)

<a name="entry-csharp-using-system-io-isolatedstorage-using-systemioisolatedstorage"></a>
## `using System.IO.IsolatedStorage;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-isolatedstorage-propósito"></a>
### Propósito

Organiza el almacenamiento de las aplicaciones según los ámbitos de aislamiento.

Tipo representativo `IsolatedStorageFile`.

<a name="entry-csharp-using-system-io-isolatedstorage-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `IsolatedStorageScope` en código de compatibilidad que mantiene un almacén de archivos separado por usuario o ensamblado.

<a name="entry-csharp-using-system-io-isolatedstorage-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.IO.IsolatedStorage;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.IO.IsolatedStorage.dll`
- El ensamblado reenvía tipos a otra DLL `System.IO.IsolatedStorage.dll`

<a name="entry-csharp-using-system-io-isolatedstorage-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.IO.IsolatedStorage;

System.Console.WriteLine(typeof(IsolatedStorageFile).Name);
```

<a name="entry-csharp-using-system-io-isolatedstorage-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.IO.IsolatedStorage;
using System;

var scope = IsolatedStorageScope.User | IsolatedStorageScope.Assembly;
Console.WriteLine(scope.HasFlag(IsolatedStorageScope.User));
```

<a name="entry-csharp-using-system-io-isolatedstorage-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.IO.IsolatedStorage](https://learn.microsoft.com/dotnet/api/system.io.isolatedstorage?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-memorymappedfiles"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-memorymappedfiles)

<a name="entry-csharp-using-system-io-memorymappedfiles-using-systemiomemorymappedfiles"></a>
## `using System.IO.MemoryMappedFiles;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-memorymappedfiles-propósito"></a>
### Propósito

Asigna una región a memoria para acceder a datos binarios mediante desplazamientos.

Tipo representativo `MemoryMappedFile`.

<a name="entry-csharp-using-system-io-memorymappedfiles-cuándo-usarlo"></a>
### Cuándo usarlo

Usa una vista asignada para acceder repetidamente a campos binarios con desplazamientos conocidos y comprueba que el intervalo solicitado quepa en la vista.

<a name="entry-csharp-using-system-io-memorymappedfiles-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.IO.MemoryMappedFiles;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.IO.MemoryMappedFiles.dll`
- El ensamblado reenvía tipos a otra DLL `System.IO.MemoryMappedFiles.dll`

<a name="entry-csharp-using-system-io-memorymappedfiles-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.IO.MemoryMappedFiles;

System.Console.WriteLine(typeof(MemoryMappedFile).Name);
```

<a name="entry-csharp-using-system-io-memorymappedfiles-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.IO.MemoryMappedFiles;
using System;

using var map = MemoryMappedFile.CreateNew(null, 64);
using var view = map.CreateViewAccessor();
view.Write(0, 42);
Console.WriteLine(view.ReadInt32(0));
```

<a name="entry-csharp-using-system-io-memorymappedfiles-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.IO.MemoryMappedFiles](https://learn.microsoft.com/dotnet/api/system.io.memorymappedfiles?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-packaging"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-packaging)

<a name="entry-csharp-using-system-io-packaging-using-systemiopackaging"></a>
## `using System.IO.Packaging;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-packaging-propósito"></a>
### Propósito

Lee o escribe paquetes compuestos de partes y relaciones, como los contenedores Open XML.

Tipo representativo `Package`.

<a name="entry-csharp-using-system-io-packaging-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `Package` para buscar o crear relaciones entre las partes de un documento Open XML.

<a name="entry-csharp-using-system-io-packaging-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.IO.Packaging;`
- Ensamblados `System.IO.Packaging.dll`
- El ensamblado reenvía tipos a otra DLL `System.IO.Packaging.dll`

<a name="entry-csharp-using-system-io-packaging-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.IO.Packaging;

System.Console.WriteLine(typeof(Package).Name);
```

<a name="entry-csharp-using-system-io-packaging-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.IO.Packaging;
using System;
using System.Linq;

using var contents = new System.IO.MemoryStream();
using var package = Package.Open(contents, System.IO.FileMode.Create);
Console.WriteLine(package.GetParts().Count());
```

<a name="entry-csharp-using-system-io-packaging-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.IO.Packaging](https://learn.microsoft.com/dotnet/api/system.io.packaging?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-pipelines"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipelines)

<a name="entry-csharp-using-system-io-pipelines-using-systemiopipelines"></a>
## `using System.IO.Pipelines;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-pipelines-propósito"></a>
### Propósito

Conecta productores y consumidores de secuencias de bytes con búfer.

Tipo representativo `Pipe`.

<a name="entry-csharp-using-system-io-pipelines-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `Pipe` si un componente produce bloques de bytes y otro los analiza de forma incremental, y marca los bytes consumidos con `AdvanceTo`.

<a name="entry-csharp-using-system-io-pipelines-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.IO.Pipelines;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.IO.Pipelines.dll`

<a name="entry-csharp-using-system-io-pipelines-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.IO.Pipelines;

System.Console.WriteLine(typeof(Pipe).Name);
```

<a name="entry-csharp-using-system-io-pipelines-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.IO.Pipelines;
using System;

var pipe = new Pipe();
await pipe.Writer.WriteAsync(new byte[] { 1, 2 });
pipe.Writer.Complete();
var result = await pipe.Reader.ReadAsync();
Console.WriteLine(result.Buffer.Length);
pipe.Reader.AdvanceTo(result.Buffer.End);
pipe.Reader.Complete();
```

<a name="entry-csharp-using-system-io-pipelines-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.IO.Pipelines](https://learn.microsoft.com/dotnet/api/system.io.pipelines?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-pipes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-pipes)

<a name="entry-csharp-using-system-io-pipes-using-systemiopipes"></a>
## `using System.IO.Pipes;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-pipes-propósito"></a>
### Propósito

Proporciona canalizaciones anónimas y con nombre para la comunicación entre procesos locales.

Tipo representativo `NamedPipeClientStream`.

<a name="entry-csharp-using-system-io-pipes-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `NamedPipeClientStream` cuando un proceso cliente se conecta a un servicio local mediante un nombre de canal acordado.

<a name="entry-csharp-using-system-io-pipes-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.IO.Pipes;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.IO.Pipes.dll`
- El ensamblado reenvía tipos a otra DLL `System.IO.Pipes.AccessControl.dll`, `System.IO.Pipes.dll`

<a name="entry-csharp-using-system-io-pipes-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.IO.Pipes;

System.Console.WriteLine(typeof(NamedPipeClientStream).Name);
```

<a name="entry-csharp-using-system-io-pipes-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.IO.Pipes;
using System;

using var connection = new NamedPipeClientStream(".", "example-pipe");
Console.WriteLine(connection.IsConnected);
```

<a name="entry-csharp-using-system-io-pipes-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.IO.Pipes](https://learn.microsoft.com/dotnet/api/system.io.pipes?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-io-ports"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-io-ports)

<a name="entry-csharp-using-system-io-ports-using-systemioports"></a>
## `using System.IO.Ports;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-io-ports-propósito"></a>
### Propósito

Configura el acceso a dispositivos en puertos serie COM.

Tipo representativo `SerialPort`.

<a name="entry-csharp-using-system-io-ports-cuándo-usarlo"></a>
### Cuándo usarlo

Configura un dispositivo serie local con `SerialPort` y consulta su documentación para ajustar velocidad en baudios, paridad y otros parámetros antes de abrir el puerto.

<a name="entry-csharp-using-system-io-ports-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.IO.Ports;`
- Ensamblados `System.IO.Ports.dll`
- El ensamblado reenvía tipos a otra DLL `System.IO.Ports.dll`

<a name="entry-csharp-using-system-io-ports-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.IO.Ports;

System.Console.WriteLine(typeof(SerialPort).Name);
```

<a name="entry-csharp-using-system-io-ports-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.IO.Ports;
using System;

using var port = new SerialPort("COM1", 9600);
Console.WriteLine(port.BaudRate);
```

<a name="entry-csharp-using-system-io-ports-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.IO.Ports](https://learn.microsoft.com/dotnet/api/system.io.ports?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-linq-expressions-interpreter"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions-interpreter)

<a name="entry-csharp-using-system-linq-expressions-interpreter-using-systemlinqexpressionsinterpreter"></a>
## `using System.Linq.Expressions.Interpreter;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-linq-expressions-interpreter-propósito"></a>
### Propósito

Contiene la infraestructura del intérprete de árboles de expresión.

Tipo representativo `LightLambda`.

<a name="entry-csharp-using-system-linq-expressions-interpreter-cuándo-usarlo"></a>
### Cuándo usarlo

Si la generación de código está restringida, usa `Compile(preferInterpretation: true)` con un árbol compatible y verifica el resultado en el entorno de destino.

<a name="entry-csharp-using-system-linq-expressions-interpreter-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Linq.Expressions.Interpreter;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-linq-expressions-interpreter-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Linq.Expressions.Interpreter;

System.Console.WriteLine(typeof(LightLambda).Name);
```

<a name="entry-csharp-using-system-linq-expressions-interpreter-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Linq.Expressions.Interpreter;
using System;

System.Linq.Expressions.Expression<Func<int>> expr = () => 6 * 7;
Console.WriteLine(expr.Compile(preferInterpretation: true)());
```

<a name="entry-csharp-using-system-linq-expressions-interpreter-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Linq.Expressions.Interpreter](https://learn.microsoft.com/dotnet/api/system.linq.expressions.interpreter?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-linq-expressions"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-linq-expressions)

<a name="entry-csharp-using-system-linq-expressions-using-systemlinqexpressions"></a>
## `using System.Linq.Expressions;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-linq-expressions-propósito"></a>
### Propósito

Construye árboles de expresión inspeccionables para consultas o reglas dinámicas.

Tipo representativo `Expression`.

<a name="entry-csharp-using-system-linq-expressions-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `Expression<Func<…>>` para una condición que debe inspeccionar un generador de consultas o que construyes antes de compilarla como delegado.

<a name="entry-csharp-using-system-linq-expressions-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Linq.Expressions;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Linq.Expressions.dll`
- El ensamblado reenvía tipos a otra DLL `System.Linq.Expressions.dll`

<a name="entry-csharp-using-system-linq-expressions-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Linq.Expressions;

System.Console.WriteLine(typeof(Expression).Name);
```

<a name="entry-csharp-using-system-linq-expressions-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Linq.Expressions;
using System;

Expression<Func<int, bool>> isHealthy = hp => hp >= 40;
Console.WriteLine(isHealthy.Compile()(55));
```

<a name="entry-csharp-using-system-linq-expressions-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Linq.Expressions](https://learn.microsoft.com/dotnet/api/system.linq.expressions?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-media"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-media) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-media)

<a name="entry-csharp-using-system-media-using-systemmedia"></a>
## `using System.Media;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-media-propósito"></a>
### Propósito

Reproduce sonidos WAV y sonidos del sistema de Windows.

Tipo representativo `SoundPlayer`.

<a name="entry-csharp-using-system-media-cuándo-usarlo"></a>
### Cuándo usarlo

Configura `SoundPlayer.SoundLocation` para una notificación breve WAV de Windows que la aplicación reproducirá por separado.

<a name="entry-csharp-using-system-media-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Media;`
- Ensamblados `System.Windows.Extensions.dll`
- El ensamblado reenvía tipos a otra DLL `System.Windows.Extensions.dll`

<a name="entry-csharp-using-system-media-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Media;

System.Console.WriteLine(typeof(SoundPlayer).Name);
```

<a name="entry-csharp-using-system-media-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Media;
using System;

using var player = new SoundPlayer("notice.wav");
Console.WriteLine(player.SoundLocation);
```

<a name="entry-csharp-using-system-media-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Media](https://learn.microsoft.com/dotnet/api/system.media?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-cache"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-cache)

<a name="entry-csharp-using-system-net-cache-using-systemnetcache"></a>
## `using System.Net.Cache;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-cache-propósito"></a>
### Propósito

Contiene las directivas de caché para la API WebRequest heredada.

Tipo representativo `HttpRequestCachePolicy`.

<a name="entry-csharp-using-system-net-cache-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `HttpRequestCachePolicy` para diagnosticar cuándo se recargan recursos en una integración antigua con `WebRequest`.

<a name="entry-csharp-using-system-net-cache-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Net.Cache;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Primitives.dll`, `System.Net.Requests.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.Primitives.dll`, `System.Net.Requests.dll`

<a name="entry-csharp-using-system-net-cache-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Net.Cache;

System.Console.WriteLine(typeof(HttpRequestCachePolicy).Name);
```

<a name="entry-csharp-using-system-net-cache-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.Cache;
using System;

var policy = new HttpRequestCachePolicy(HttpRequestCacheLevel.Reload);
Console.WriteLine(policy.Level);
```

<a name="entry-csharp-using-system-net-cache-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Net.Cache](https://learn.microsoft.com/dotnet/api/system.net.cache?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-headers"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-headers)

<a name="entry-csharp-using-system-net-http-headers-using-systemnethttpheaders"></a>
## `using System.Net.Http.Headers;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-headers-propósito"></a>
### Propósito

Analiza y da formato a encabezados HTTP tipados.

Tipo representativo `MediaTypeHeaderValue`.

<a name="entry-csharp-using-system-net-http-headers-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `MediaTypeHeaderValue` para leer por separado el tipo de medio y la codificación de caracteres de un encabezado `Content-Type` recibido.

<a name="entry-csharp-using-system-net-http-headers-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Net.Http.Headers;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Http.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-headers-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Net.Http.Headers;

System.Console.WriteLine(typeof(MediaTypeHeaderValue).Name);
```

<a name="entry-csharp-using-system-net-http-headers-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.Http.Headers;
using System;

var type = MediaTypeHeaderValue.Parse("application/json; charset=utf-8");
Console.WriteLine(type.CharSet);
```

<a name="entry-csharp-using-system-net-http-headers-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Net.Http.Headers](https://learn.microsoft.com/dotnet/api/system.net.http.headers?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-json"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-json)

<a name="entry-csharp-using-system-net-http-json-using-systemnethttpjson"></a>
## `using System.Net.Http.Json;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-json-propósito"></a>
### Propósito

Serializa los cuerpos de las solicitudes HTTP y deserializa las respuestas JSON.

Tipo representativo `JsonContent`.

<a name="entry-csharp-using-system-net-http-json-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `JsonContent.Create` para convertir datos con tipo en un cuerpo HTTP JSON y revisar el resultado antes de enviarlo.

<a name="entry-csharp-using-system-net-http-json-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Net.Http.Json;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Http.Json.dll`

<a name="entry-csharp-using-system-net-http-json-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Net.Http.Json;

System.Console.WriteLine(typeof(JsonContent).Name);
```

<a name="entry-csharp-using-system-net-http-json-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.Http.Json;
using System;

using var content = JsonContent.Create(new { Count = 3 });
Console.WriteLine(await content.ReadAsStringAsync());
```

<a name="entry-csharp-using-system-net-http-json-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Net.Http.Json](https://learn.microsoft.com/dotnet/api/system.net.http.json?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http-metrics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http-metrics)

<a name="entry-csharp-using-system-net-http-metrics-using-systemnethttpmetrics"></a>
## `using System.Net.Http.Metrics;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-metrics-propósito"></a>
### Propósito

Añade etiquetas de contexto a las métricas del cliente HTTP.

Tipo representativo `HttpMetricsEnrichmentContext`.

<a name="entry-csharp-using-system-net-http-metrics-cuándo-usarlo"></a>
### Cuándo usarlo

Añade a las métricas HTTP una etiqueta de baja cardinalidad, como el nombre de la función, con `HttpMetricsEnrichmentContext`.

<a name="entry-csharp-using-system-net-http-metrics-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Net.Http.Metrics;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-metrics-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Net.Http.Metrics;

System.Console.WriteLine(typeof(HttpMetricsEnrichmentContext).Name);
```

<a name="entry-csharp-using-system-net-http-metrics-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.Http.Metrics;
using System;

using var request = new System.Net.Http.HttpRequestMessage();
HttpMetricsEnrichmentContext.AddCallback(request, context => context.AddCustomTag("feature", "example"));
Console.WriteLine("metric callback registered");
```

<a name="entry-csharp-using-system-net-http-metrics-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Net.Http.Metrics](https://learn.microsoft.com/dotnet/api/system.net.http.metrics?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-http"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-http)

<a name="entry-csharp-using-system-net-http-using-systemnethttp"></a>
## `using System.Net.Http;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-http-propósito"></a>
### Propósito

Construye solicitudes HTTP y lee respuestas con cancelación y procesamiento en flujo.

Tipo representativo `HttpClient`.

<a name="entry-csharp-using-system-net-http-cuándo-usarlo"></a>
### Cuándo usarlo

Crea un `HttpRequestMessage` para configurar método, URL o encabezados antes de enviarlo mediante un `HttpClient` reutilizado.

<a name="entry-csharp-using-system-net-http-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Net.Http;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Http.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.Http.dll`

<a name="entry-csharp-using-system-net-http-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Net.Http;

System.Console.WriteLine(typeof(HttpClient).Name);
```

<a name="entry-csharp-using-system-net-http-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.Http;
using System;

using var request = new HttpRequestMessage(HttpMethod.Get, "https://example.invalid/status");
Console.WriteLine(request.Method);
```

<a name="entry-csharp-using-system-net-http-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Net.Http](https://learn.microsoft.com/dotnet/api/system.net.http?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-mail"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mail)

<a name="entry-csharp-using-system-net-mail-using-systemnetmail"></a>
## `using System.Net.Mail;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-mail-propósito"></a>
### Propósito

Modela direcciones de correo, mensajes, adjuntos y el transporte SMTP heredado.

Tipo representativo `MailMessage`.

<a name="entry-csharp-using-system-net-mail-cuándo-usarlo"></a>
### Cuándo usarlo

Prepara destinatarios, asunto y cuerpo de una notificación con `MailMessage` para verla antes de enviarla.

<a name="entry-csharp-using-system-net-mail-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Net.Mail;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Mail.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.Mail.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-mail-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Net.Mail;

System.Console.WriteLine(typeof(MailMessage).Name);
```

<a name="entry-csharp-using-system-net-mail-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.Mail;
using System;

using var message = new MailMessage("from@example.invalid", "to@example.invalid", "Test", "Preview");
Console.WriteLine(message.Subject);
```

<a name="entry-csharp-using-system-net-mail-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Net.Mail](https://learn.microsoft.com/dotnet/api/system.net.mail?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-mime"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-mime)

<a name="entry-csharp-using-system-net-mime-using-systemnetmime"></a>
## `using System.Net.Mime;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-mime-propósito"></a>
### Propósito

Describe los tipos de contenido MIME, la disposición de adjuntos y las codificaciones de transferencia.

Tipo representativo `ContentType`.

<a name="entry-csharp-using-system-net-mime-cuándo-usarlo"></a>
### Cuándo usarlo

Analiza la declaración MIME de un adjunto de texto con `ContentType` y conserva por separado el valor `charset`.

<a name="entry-csharp-using-system-net-mime-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Net.Mime;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Mail.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.Mail.dll`

<a name="entry-csharp-using-system-net-mime-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Net.Mime;

System.Console.WriteLine(typeof(ContentType).Name);
```

<a name="entry-csharp-using-system-net-mime-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.Mime;
using System;

var mime = new ContentType("text/plain; charset=utf-8");
Console.WriteLine(mime.MediaType);
```

<a name="entry-csharp-using-system-net-mime-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Net.Mime](https://learn.microsoft.com/dotnet/api/system.net.mime?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-networkinformation"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-networkinformation)

<a name="entry-csharp-using-system-net-networkinformation-using-systemnetnetworkinformation"></a>
## `using System.Net.NetworkInformation;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-networkinformation-propósito"></a>
### Propósito

Modela direcciones de interfaces de red y obtiene estadísticas locales.

Tipo representativo `PhysicalAddress`.

<a name="entry-csharp-using-system-net-networkinformation-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `PhysicalAddress.Parse` en una herramienta de diagnóstico para validar una dirección MAC conocida y comprobar su longitud en bytes.

<a name="entry-csharp-using-system-net-networkinformation-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Net.NetworkInformation;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-networkinformation-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Net.NetworkInformation;

System.Console.WriteLine(typeof(PhysicalAddress).Name);
```

<a name="entry-csharp-using-system-net-networkinformation-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.NetworkInformation;
using System;

var local = PhysicalAddress.Parse("02-00-00-00-00-01");
Console.WriteLine(local.GetAddressBytes().Length);
```

<a name="entry-csharp-using-system-net-networkinformation-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Net.NetworkInformation](https://learn.microsoft.com/dotnet/api/system.net.networkinformation?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-peertopeer-collaboration"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer-collaboration)

<a name="entry-csharp-using-system-net-peertopeer-collaboration-using-systemnetpeertopeercollaboration"></a>
## `using System.Net.PeerToPeer.Collaboration;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-peertopeer-collaboration-propósito"></a>
### Propósito

Contiene permisos antiguos de colaboración entre pares.

Tipo representativo `PeerCollaborationPermission`.

<a name="entry-csharp-using-system-net-peertopeer-collaboration-cuándo-usarlo"></a>
### Cuándo usarlo

Consulta `PeerCollaborationPermission` al auditar una integración antigua de Windows para contactos e invitaciones entre pares.

<a name="entry-csharp-using-system-net-peertopeer-collaboration-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Net.PeerToPeer.Collaboration;`
- Ensamblados `System.Security.Permissions.dll`
- El ensamblado reenvía tipos a otra DLL `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-peertopeer-collaboration-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Net.PeerToPeer.Collaboration;

System.Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-collaboration-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.PeerToPeer.Collaboration;
using System;

Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-collaboration-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Net.PeerToPeer.Collaboration](https://learn.microsoft.com/dotnet/api/system.net.peertopeer.collaboration?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-peertopeer"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-peertopeer)

<a name="entry-csharp-using-system-net-peertopeer-using-systemnetpeertopeer"></a>
## `using System.Net.PeerToPeer;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-peertopeer-propósito"></a>
### Propósito

Contiene metadatos obsoletos de permisos PNRP para ensamblados heredados.

Tipo representativo `PnrpPermission`.

<a name="entry-csharp-using-system-net-peertopeer-cuándo-usarlo"></a>
### Cuándo usarlo

Consulta `PnrpScope` al migrar código de .NET Framework que registraba nombres de pares mediante PNRP.

<a name="entry-csharp-using-system-net-peertopeer-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Net.PeerToPeer;`
- Ensamblados `System.Security.Permissions.dll`
- El ensamblado reenvía tipos a otra DLL `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-peertopeer-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Net.PeerToPeer;

System.Console.WriteLine(typeof(PnrpPermission).Name);
```

<a name="entry-csharp-using-system-net-peertopeer-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.PeerToPeer;
using System;

var scope = PnrpScope.All;
Console.WriteLine(scope);
```

<a name="entry-csharp-using-system-net-peertopeer-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Net.PeerToPeer](https://learn.microsoft.com/dotnet/api/system.net.peertopeer?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-quic"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-quic)

<a name="entry-csharp-using-system-net-quic-using-systemnetquic"></a>
## `using System.Net.Quic;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-quic-propósito"></a>
### Propósito

Representa conexiones QUIC y sus flujos multiplexados.

Tipo representativo `QuicConnection`.

<a name="entry-csharp-using-system-net-quic-cuándo-usarlo"></a>
### Cuándo usarlo

Comprueba `QuicConnection.IsSupported` antes de elegir QUIC y ofrece otro transporte si la plataforma no lo admite.

<a name="entry-csharp-using-system-net-quic-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Net.Quic;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Quic.dll`

<a name="entry-csharp-using-system-net-quic-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Net.Quic;

System.Console.WriteLine(typeof(QuicConnection).Name);
```

<a name="entry-csharp-using-system-net-quic-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.Quic;
using System;

Console.WriteLine(QuicConnection.IsSupported);
```

<a name="entry-csharp-using-system-net-quic-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Net.Quic](https://learn.microsoft.com/dotnet/api/system.net.quic?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-security"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-security)

<a name="entry-csharp-using-system-net-security-using-systemnetsecurity"></a>
## `using System.Net.Security;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-security-propósito"></a>
### Propósito

Configura TLS y la autenticación de flujos protegidos.

Tipo representativo `SslClientAuthenticationOptions`.

<a name="entry-csharp-using-system-net-security-cuándo-usarlo"></a>
### Cuándo usarlo

Si la aplicación gestiona el TLS del cliente mediante `SslStream`, indica el nombre DNS esperado del servidor en `SslClientAuthenticationOptions.TargetHost`.

<a name="entry-csharp-using-system-net-security-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Net.Security;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Primitives.dll`, `System.Net.Security.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-net-security-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Net.Security;

System.Console.WriteLine(typeof(SslClientAuthenticationOptions).Name);
```

<a name="entry-csharp-using-system-net-security-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.Security;
using System;

var options = new SslClientAuthenticationOptions { TargetHost = "example.invalid" };
Console.WriteLine(options.TargetHost);
```

<a name="entry-csharp-using-system-net-security-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Net.Security](https://learn.microsoft.com/dotnet/api/system.net.security?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-serversentevents"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-serversentevents)

<a name="entry-csharp-using-system-net-serversentevents-using-systemnetserversentevents"></a>
## `using System.Net.ServerSentEvents;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-serversentevents-propósito"></a>
### Propósito

Analiza y da formato a flujos Server-Sent Events.

Tipo representativo `SseParser`.

<a name="entry-csharp-using-system-net-serversentevents-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `SseParser` para leer los eventos completos uno a uno cuando el servidor mantiene abierto un flujo `text/event-stream`.

<a name="entry-csharp-using-system-net-serversentevents-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Net.ServerSentEvents;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.ServerSentEvents.dll`

<a name="entry-csharp-using-system-net-serversentevents-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Net.ServerSentEvents;

System.Console.WriteLine(typeof(SseParser).Name);
```

<a name="entry-csharp-using-system-net-serversentevents-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.ServerSentEvents;
using System;

using var stream = new System.IO.MemoryStream("data: ready\n\n"u8.ToArray());
foreach (var item in SseParser.Create(stream).Enumerate())
    Console.WriteLine(item.Data);
```

<a name="entry-csharp-using-system-net-serversentevents-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Net.ServerSentEvents](https://learn.microsoft.com/dotnet/api/system.net.serversentevents?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-sockets"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-sockets)

<a name="entry-csharp-using-system-net-sockets-using-systemnetsockets"></a>
## `using System.Net.Sockets;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-sockets-propósito"></a>
### Propósito

Modela puntos de conexión de transporte y clientes o servidores de sockets de bajo nivel.

Tipo representativo `Socket`.

<a name="entry-csharp-using-system-net-sockets-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `Socket` para un protocolo que requiera control explícito sobre familia de direcciones, tipo de flujo y E/S de TCP.

<a name="entry-csharp-using-system-net-sockets-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Net.Sockets;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Primitives.dll`, `System.Net.Sockets.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.Primitives.dll`, `System.Net.Sockets.dll`

<a name="entry-csharp-using-system-net-sockets-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Net.Sockets;

System.Console.WriteLine(typeof(Socket).Name);
```

<a name="entry-csharp-using-system-net-sockets-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.Sockets;
using System;

using var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
Console.WriteLine(socket.SocketType);
```

<a name="entry-csharp-using-system-net-sockets-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Net.Sockets](https://learn.microsoft.com/dotnet/api/system.net.sockets?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net-websockets"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net-websockets)

<a name="entry-csharp-using-system-net-websockets-using-systemnetwebsockets"></a>
## `using System.Net.WebSockets;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-websockets-propósito"></a>
### Propósito

Define sesiones, tramas y estados de cierre de WebSocket.

Tipo representativo `ClientWebSocket`.

<a name="entry-csharp-using-system-net-websockets-cuándo-usarlo"></a>
### Cuándo usarlo

En un cliente de actualizaciones en directo, consulta `ClientWebSocket.State` para decidir si leer de la conexión bidireccional o cerrarla.

<a name="entry-csharp-using-system-net-websockets-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Net.WebSockets;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`

<a name="entry-csharp-using-system-net-websockets-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Net.WebSockets;

System.Console.WriteLine(typeof(ClientWebSocket).Name);
```

<a name="entry-csharp-using-system-net-websockets-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.WebSockets;
using System;

using var socket = new ClientWebSocket();
Console.WriteLine(socket.State);
```

<a name="entry-csharp-using-system-net-websockets-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Net.WebSockets](https://learn.microsoft.com/dotnet/api/system.net.websockets?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-net"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-net) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-net)

<a name="entry-csharp-using-system-net-using-systemnet"></a>
## `using System.Net;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-net-propósito"></a>
### Propósito

Representa direcciones IP, puntos de conexión, cookies y configuración de conexión.

Tipo representativo `IPAddress`.

<a name="entry-csharp-using-system-net-cuándo-usarlo"></a>
### Cuándo usarlo

Para un servicio de prueba que acepte solo conexiones locales, elige `IPAddress.Loopback` y un puerto en un `IPEndPoint`.

<a name="entry-csharp-using-system-net-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Net;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-net-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Net;

System.Console.WriteLine(typeof(IPAddress).Name);
```

<a name="entry-csharp-using-system-net-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net;
using System;

var endpoint = new IPEndPoint(IPAddress.Loopback, 8080);
Console.WriteLine(endpoint.Port);
```

<a name="entry-csharp-using-system-net-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Net](https://learn.microsoft.com/dotnet/api/system.net?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-numerics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-numerics)

<a name="entry-csharp-using-system-numerics-using-systemnumerics"></a>
## `using System.Numerics;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-numerics-propósito"></a>
### Propósito

Proporciona enteros de tamaño arbitrario, números complejos y vectores numéricos.

Tipo representativo `BigInteger`.

<a name="entry-csharp-using-system-numerics-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `BigInteger` para valores que superen `long` y comprueba el rango antes de convertirlos a un entero de ancho fijo.

<a name="entry-csharp-using-system-numerics-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Numerics;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`
- El ensamblado reenvía tipos a otra DLL `System.Numerics.Vectors.dll`, `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-numerics-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Numerics;

System.Console.WriteLine(typeof(BigInteger).Name);
```

<a name="entry-csharp-using-system-numerics-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Numerics;
using System;

BigInteger total = BigInteger.Pow(2, 80);
Console.WriteLine(total > long.MaxValue);
```

<a name="entry-csharp-using-system-numerics-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Numerics](https://learn.microsoft.com/dotnet/api/system.numerics?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-emit"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-emit)

<a name="entry-csharp-using-system-reflection-emit-using-systemreflectionemit"></a>
## `using System.Reflection.Emit;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-emit-propósito"></a>
### Propósito

Crea métodos en tiempo de ejecución y emite IL para el código generado.

Tipo representativo `DynamicMethod`.

<a name="entry-csharp-using-system-reflection-emit-cuándo-usarlo"></a>
### Cuándo usarlo

En un entorno compatible con código dinámico, crea con `DynamicMethod` un pequeño delegado desde IL para llamadas repetidas.

<a name="entry-csharp-using-system-reflection-emit-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Reflection.Emit;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`, `System.Reflection.Emit.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Reflection.Emit.ILGeneration.dll`, `System.Reflection.Emit.Lightweight.dll`, `System.Reflection.Emit.dll`, `System.Reflection.Primitives.dll`

<a name="entry-csharp-using-system-reflection-emit-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Reflection.Emit;

System.Console.WriteLine(typeof(DynamicMethod).Name);
```

<a name="entry-csharp-using-system-reflection-emit-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Reflection.Emit;
using System;

var method = new DynamicMethod("Constant", typeof(int), Type.EmptyTypes);
var il = method.GetILGenerator();
il.Emit(OpCodes.Ldc_I4, 42);
il.Emit(OpCodes.Ret);
Console.WriteLine(method.CreateDelegate<Func<int>>()());
```

<a name="entry-csharp-using-system-reflection-emit-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Reflection.Emit](https://learn.microsoft.com/dotnet/api/system.reflection.emit?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-metadata-ecma335"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata-ecma335)

<a name="entry-csharp-using-system-reflection-metadata-ecma335-using-systemreflectionmetadataecma335"></a>
## `using System.Reflection.Metadata.Ecma335;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-metadata-ecma335-propósito"></a>
### Propósito

Construye o decodifica tablas y tokens de metadatos de ECMA-335.

Tipo representativo `MetadataBuilder`.

<a name="entry-csharp-using-system-reflection-metadata-ecma335-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `MetadataBuilder.GetOrAddString` para obtener un identificador del montón de cadenas para una fila de metadatos .NET.

<a name="entry-csharp-using-system-reflection-metadata-ecma335-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Reflection.Metadata.Ecma335;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Reflection.Metadata.dll`

<a name="entry-csharp-using-system-reflection-metadata-ecma335-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Reflection.Metadata.Ecma335;

System.Console.WriteLine(typeof(MetadataBuilder).Name);
```

<a name="entry-csharp-using-system-reflection-metadata-ecma335-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Reflection.Metadata.Ecma335;
using System;

var tables = new MetadataBuilder();
var name = tables.GetOrAddString("Example");
Console.WriteLine(name.IsNil);
```

<a name="entry-csharp-using-system-reflection-metadata-ecma335-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Reflection.Metadata.Ecma335](https://learn.microsoft.com/dotnet/api/system.reflection.metadata.ecma335?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-metadata"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-metadata)

<a name="entry-csharp-using-system-reflection-metadata-using-systemreflectionmetadata"></a>
## `using System.Reflection.Metadata;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-metadata-propósito"></a>
### Propósito

Lee o construye metadatos administrados sin ejecutar el ensamblado de destino.

Tipo representativo `BlobBuilder`.

<a name="entry-csharp-using-system-reflection-metadata-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `BlobBuilder` en herramientas de ensamblados para construir la secuencia exacta de bytes de un blob de metadatos.

<a name="entry-csharp-using-system-reflection-metadata-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Reflection.Metadata;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`, `System.Reflection.Metadata.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-reflection-metadata-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Reflection.Metadata;

System.Console.WriteLine(typeof(BlobBuilder).Name);
```

<a name="entry-csharp-using-system-reflection-metadata-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Reflection.Metadata;
using System;

var blob = new BlobBuilder();
blob.WriteByte(42);
Console.WriteLine(blob.Count);
```

<a name="entry-csharp-using-system-reflection-metadata-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Reflection.Metadata](https://learn.microsoft.com/dotnet/api/system.reflection.metadata?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection-portableexecutable"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection-portableexecutable)

<a name="entry-csharp-using-system-reflection-portableexecutable-using-systemreflectionportableexecutable"></a>
## `using System.Reflection.PortableExecutable;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-portableexecutable-propósito"></a>
### Propósito

Inspecciona encabezados PE y CLR de archivos ejecutables y DLL.

Tipo representativo `PEReader`.

<a name="entry-csharp-using-system-reflection-portableexecutable-cuándo-usarlo"></a>
### Cuándo usarlo

Comprueba con `PEReader.HasMetadata` si una DLL en disco contiene metadatos .NET antes de inspeccionar las tablas.

<a name="entry-csharp-using-system-reflection-portableexecutable-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Reflection.PortableExecutable;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Reflection.Metadata.dll`

<a name="entry-csharp-using-system-reflection-portableexecutable-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Reflection.PortableExecutable;

System.Console.WriteLine(typeof(PEReader).Name);
```

<a name="entry-csharp-using-system-reflection-portableexecutable-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Reflection.PortableExecutable;
using System;

using var file = System.IO.File.OpenRead(typeof(object).Assembly.Location);
using var pe = new PEReader(file);
Console.WriteLine(pe.HasMetadata);
```

<a name="entry-csharp-using-system-reflection-portableexecutable-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Reflection.PortableExecutable](https://learn.microsoft.com/dotnet/api/system.reflection.portableexecutable?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-reflection"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-reflection)

<a name="entry-csharp-using-system-reflection-using-systemreflection"></a>
## `using System.Reflection;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-reflection-propósito"></a>
### Propósito

Inspecciona tipos, atributos, constructores y miembros de CLR.

Tipo representativo `BindingFlags`.

<a name="entry-csharp-using-system-reflection-cuándo-usarlo"></a>
### Cuándo usarlo

Busca propiedades de un tipo conocido en ejecución con `GetProperty` y `BindingFlags` explícitos, y contempla que no haya coincidencias.

<a name="entry-csharp-using-system-reflection-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Reflection;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.Metadata.dll`, `System.Reflection.TypeExtensions.dll`
- El ensamblado reenvía tipos a otra DLL `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.TypeExtensions.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-reflection-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Reflection;

System.Console.WriteLine(typeof(BindingFlags).Name);
```

<a name="entry-csharp-using-system-reflection-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Reflection;
using System;

var property = typeof(string).GetProperty("Length", BindingFlags.Instance | BindingFlags.Public);
Console.WriteLine(property?.PropertyType.Name);
```

<a name="entry-csharp-using-system-reflection-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Reflection](https://learn.microsoft.com/dotnet/api/system.reflection?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-resources"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-resources)

<a name="entry-csharp-using-system-resources-using-systemresources"></a>
## `using System.Resources;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-resources-propósito"></a>
### Propósito

Lee, escribe y selecciona recursos compilados localizados.

Tipo representativo `ResourceWriter`.

<a name="entry-csharp-using-system-resources-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `ResourceWriter` para convertir pares clave-valor, como textos de interfaz, en datos binarios `.resources`.

<a name="entry-csharp-using-system-resources-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Resources;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Resources.Writer.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-resources-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Resources;

System.Console.WriteLine(typeof(ResourceWriter).Name);
```

<a name="entry-csharp-using-system-resources-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Resources;
using System;

using var data = new System.IO.MemoryStream();
using var writer = new ResourceWriter(data);
writer.AddResource("Message", "Ready");
writer.Generate();
Console.WriteLine(data.Length > 0);
```

<a name="entry-csharp-using-system-resources-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Resources](https://learn.microsoft.com/dotnet/api/system.resources?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-compilerservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-compilerservices)

<a name="entry-csharp-using-system-runtime-compilerservices-using-systemruntimecompilerservices"></a>
## `using System.Runtime.CompilerServices;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-compilerservices-propósito"></a>
### Propósito

Expone atributos y funciones auxiliares del compilador y del entorno de ejecución.

Tipo representativo `CallerMemberNameAttribute`.

<a name="entry-csharp-using-system-runtime-compilerservices-cuándo-usarlo"></a>
### Cuándo usarlo

Coloca `[CallerMemberName]` en un parámetro opcional para pasar automáticamente al registro el nombre del miembro llamador.

<a name="entry-csharp-using-system-runtime-compilerservices-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.CompilerServices;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`
- El ensamblado reenvía tipos a otra DLL `System.Diagnostics.Contracts.dll`, `System.Linq.Expressions.dll`, `System.Private.CoreLib.dll`, `System.Runtime.CompilerServices.VisualC.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-compilerservices-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.CompilerServices;

System.Console.WriteLine(typeof(CallerMemberNameAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-compilerservices-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.CompilerServices;
using System;

void ShowCaller([CallerMemberName] string caller = "") => Console.WriteLine(caller);
void Update() => ShowCaller();
Update();
```

<a name="entry-csharp-using-system-runtime-compilerservices-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.CompilerServices](https://learn.microsoft.com/dotnet/api/system.runtime.compilerservices?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-constrainedexecution"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-constrainedexecution)

<a name="entry-csharp-using-system-runtime-constrainedexecution-using-systemruntimeconstrainedexecution"></a>
## `using System.Runtime.ConstrainedExecution;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-constrainedexecution-propósito"></a>
### Propósito

Contiene contratos de confiabilidad heredados y marcadores de ejecución restringida.

Tipo representativo `Cer`.

<a name="entry-csharp-using-system-runtime-constrainedexecution-cuándo-usarlo"></a>
### Cuándo usarlo

Al migrar desde .NET Framework, revisa `Cer` y las anotaciones antiguas de confiabilidad según las garantías del entorno de destino.

<a name="entry-csharp-using-system-runtime-constrainedexecution-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.ConstrainedExecution;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-constrainedexecution-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.ConstrainedExecution;

System.Console.WriteLine(typeof(Cer).Name);
```

<a name="entry-csharp-using-system-runtime-constrainedexecution-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.ConstrainedExecution;
using System;

Console.WriteLine(Cer.Success);
```

<a name="entry-csharp-using-system-runtime-constrainedexecution-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.ConstrainedExecution](https://learn.microsoft.com/dotnet/api/system.runtime.constrainedexecution?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-exceptionservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-exceptionservices)

<a name="entry-csharp-using-system-runtime-exceptionservices-using-systemruntimeexceptionservices"></a>
## `using System.Runtime.ExceptionServices;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-exceptionservices-propósito"></a>
### Propósito

Transfiere información de excepciones y conserva los detalles de su propagación.

Tipo representativo `ExceptionDispatchInfo`.

<a name="entry-csharp-using-system-runtime-exceptionservices-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `ExceptionDispatchInfo.Capture` para volver a lanzar una excepción más tarde conservando la información de su pila original.

<a name="entry-csharp-using-system-runtime-exceptionservices-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.ExceptionServices;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-exceptionservices-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.ExceptionServices;

System.Console.WriteLine(typeof(ExceptionDispatchInfo).Name);
```

<a name="entry-csharp-using-system-runtime-exceptionservices-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.ExceptionServices;
using System;

try { throw new InvalidOperationException("example"); }
catch (Exception error)
{
    var captured = ExceptionDispatchInfo.Capture(error);
    Console.WriteLine(captured.SourceException.Message);
}
```

<a name="entry-csharp-using-system-runtime-exceptionservices-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.ExceptionServices](https://learn.microsoft.com/dotnet/api/system.runtime.exceptionservices?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-comtypes"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-comtypes)

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-using-systemruntimeinteropservicescomtypes"></a>
## `using System.Runtime.InteropServices.ComTypes;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-propósito"></a>
### Propósito

Representa interfaces y diseños COM para la interoperabilidad con Windows.

Tipo representativo `STATSTG`.

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-cuándo-usarlo"></a>
### Cuándo usarlo

Lee en `STATSTG.cbSize` el tamaño del flujo que devuelve un componente COM de Windows mediante `IStream.Stat`.

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.InteropServices.ComTypes;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.InteropServices.ComTypes;

System.Console.WriteLine(typeof(STATSTG).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.InteropServices.ComTypes;
using System;

var storage = new STATSTG { cbSize = 128 };
Console.WriteLine(storage.cbSize);
```

<a name="entry-csharp-using-system-runtime-interopservices-comtypes-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.InteropServices.ComTypes](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.comtypes?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-java"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-java)

<a name="entry-csharp-using-system-runtime-interopservices-java-using-systemruntimeinteropservicesjava"></a>
## `using System.Runtime.InteropServices.Java;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-java-propósito"></a>
### Propósito

Proporciona infraestructura de CLR para la interoperabilidad con el entorno de ejecución de Java.

Tipo representativo `JavaMarshal`.

<a name="entry-csharp-using-system-runtime-interopservices-java-cuándo-usarlo"></a>
### Cuándo usarlo

Consulta `JavaMarshal` si un adaptador debe pasar valores entre .NET y Java en un entorno que proporciona el puente.

<a name="entry-csharp-using-system-runtime-interopservices-java-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.InteropServices.Java;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-java-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.InteropServices.Java;

System.Console.WriteLine(typeof(JavaMarshal).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-java-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.InteropServices.Java;
using System;

Console.WriteLine(typeof(JavaMarshal).Assembly.GetName().Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-java-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.InteropServices.Java](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.java?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-javascript"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-javascript)

<a name="entry-csharp-using-system-runtime-interopservices-javascript-using-systemruntimeinteropservicesjavascript"></a>
## `using System.Runtime.InteropServices.JavaScript;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-javascript-propósito"></a>
### Propósito

Conecta .NET y JavaScript en navegadores o entornos WebAssembly compatibles.

Tipo representativo `JSImportAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-javascript-cuándo-usarlo"></a>
### Cuándo usarlo

Aplica `JSImport` a la declaración parcial correspondiente para llamar a una función de un módulo JavaScript importado desde una aplicación .NET en el navegador.

<a name="entry-csharp-using-system-runtime-interopservices-javascript-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.InteropServices.JavaScript;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Runtime.InteropServices.JavaScript.dll`

<a name="entry-csharp-using-system-runtime-interopservices-javascript-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.InteropServices.JavaScript;

System.Console.WriteLine(typeof(JSImportAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-javascript-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.InteropServices.JavaScript;
using System;

Console.WriteLine(typeof(JSImportAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-javascript-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.InteropServices.JavaScript](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.javascript?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-marshalling"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-marshalling)

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-using-systemruntimeinteropservicesmarshalling"></a>
## `using System.Runtime.InteropServices.Marshalling;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-propósito"></a>
### Propósito

Configura cómo convierte los datos el código de interoperabilidad generado entre código administrado y nativo.

Tipo representativo `MarshalUsingAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `MarshalUsingAttribute` para convertir explícitamente un parámetro nativo, por ejemplo una cadena .NET a UTF-8.

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.InteropServices.Marshalling;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.InteropServices.Marshalling;

System.Console.WriteLine(typeof(MarshalUsingAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.InteropServices.Marshalling;
using System;

var rule = new MarshalUsingAttribute(typeof(Utf8StringMarshaller));
Console.WriteLine(rule.NativeType?.Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-marshalling-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.InteropServices.Marshalling](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.marshalling?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-objectivec"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-objectivec)

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-using-systemruntimeinteropservicesobjectivec"></a>
## `using System.Runtime.InteropServices.ObjectiveC;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-propósito"></a>
### Propósito

Contiene tipos de interoperabilidad con seguimiento para Objective-C en plataformas Apple.

Tipo representativo `ObjectiveCTrackedTypeAttribute`.

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-cuándo-usarlo"></a>
### Cuándo usarlo

Consulta `ObjectiveCTrackedTypeAttribute` al revisar tipos rastreados por el entorno de interoperabilidad Objective-C de Apple.

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.InteropServices.ObjectiveC;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.InteropServices.ObjectiveC;

System.Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.InteropServices.ObjectiveC;
using System;

Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-objectivec-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.InteropServices.ObjectiveC](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.objectivec?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices-swift"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices-swift)

<a name="entry-csharp-using-system-runtime-interopservices-swift-using-systemruntimeinteropservicesswift"></a>
## `using System.Runtime.InteropServices.Swift;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-swift-propósito"></a>
### Propósito

Modela valores pasados según la convención de llamada de Swift.

Tipo representativo `SwiftError`.

<a name="entry-csharp-using-system-runtime-interopservices-swift-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `SwiftError` cuando una declaración nativa en el límite de la ABI de Swift represente su parámetro de error específico.

<a name="entry-csharp-using-system-runtime-interopservices-swift-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.InteropServices.Swift;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-interopservices-swift-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.InteropServices.Swift;

System.Console.WriteLine(typeof(SwiftError).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-swift-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.InteropServices.Swift;
using System;

Console.WriteLine(typeof(SwiftError).IsValueType);
```

<a name="entry-csharp-using-system-runtime-interopservices-swift-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.InteropServices.Swift](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.swift?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-interopservices"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-interopservices)

<a name="entry-csharp-using-system-runtime-interopservices-using-systemruntimeinteropservices"></a>
## `using System.Runtime.InteropServices;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-interopservices-propósito"></a>
### Propósito

Informa sobre la plataforma y describe la interoperabilidad entre código administrado y nativo.

Tipo representativo `RuntimeInformation`.

<a name="entry-csharp-using-system-runtime-interopservices-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `RuntimeInformation.ProcessArchitecture` para elegir una compilación nativa acorde con la arquitectura del proceso en ejecución.

<a name="entry-csharp-using-system-runtime-interopservices-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.InteropServices;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Collections.Immutable.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Text.Json.dll`
- El ensamblado reenvía tipos a otra DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-interopservices-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.InteropServices;

System.Console.WriteLine(typeof(RuntimeInformation).Name);
```

<a name="entry-csharp-using-system-runtime-interopservices-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.InteropServices;
using System;

Console.WriteLine(RuntimeInformation.ProcessArchitecture);
```

<a name="entry-csharp-using-system-runtime-interopservices-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.InteropServices](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-arm"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-arm)

<a name="entry-csharp-using-system-runtime-intrinsics-arm-using-systemruntimeintrinsicsarm"></a>
## `using System.Runtime.Intrinsics.Arm;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-arm-propósito"></a>
### Propósito

Expone instrucciones vectoriales y de procesador específicas de ARM.

Tipo representativo `AdvSimd`.

<a name="entry-csharp-using-system-runtime-intrinsics-arm-cuándo-usarlo"></a>
### Cuándo usarlo

Comprueba `AdvSimd.IsSupported` antes de usar SIMD en ARM y conserva una alternativa portable para otro hardware.

<a name="entry-csharp-using-system-runtime-intrinsics-arm-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.Intrinsics.Arm;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-arm-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.Intrinsics.Arm;

System.Console.WriteLine(typeof(AdvSimd).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-arm-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.Intrinsics.Arm;
using System;

Console.WriteLine(AdvSimd.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-arm-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.Intrinsics.Arm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.arm?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-wasm"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-wasm)

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-using-systemruntimeintrinsicswasm"></a>
## `using System.Runtime.Intrinsics.Wasm;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-propósito"></a>
### Propósito

Expone instrucciones SIMD empaquetadas para destinos WebAssembly.

Tipo representativo `PackedSimd`.

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-cuándo-usarlo"></a>
### Cuándo usarlo

Comprueba `PackedSimd.IsSupported` antes de usar vectores empaquetados en una compilación WebAssembly.

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.Intrinsics.Wasm;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.Intrinsics.Wasm;

System.Console.WriteLine(typeof(PackedSimd).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.Intrinsics.Wasm;
using System;

Console.WriteLine(PackedSimd.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-wasm-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.Intrinsics.Wasm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.wasm?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics-x86"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics-x86)

<a name="entry-csharp-using-system-runtime-intrinsics-x86-using-systemruntimeintrinsicsx86"></a>
## `using System.Runtime.Intrinsics.X86;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-x86-propósito"></a>
### Propósito

Expone instrucciones vectoriales y de procesador para x86 y x64.

Tipo representativo `Avx2`.

<a name="entry-csharp-using-system-runtime-intrinsics-x86-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `Avx2.IsSupported` para seleccionar un bucle AVX2 medido y conserva su variante portable.

<a name="entry-csharp-using-system-runtime-intrinsics-x86-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.Intrinsics.X86;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-x86-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.Intrinsics.X86;

System.Console.WriteLine(typeof(Avx2).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-x86-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.Intrinsics.X86;
using System;

Console.WriteLine(Avx2.IsSupported);
```

<a name="entry-csharp-using-system-runtime-intrinsics-x86-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.Intrinsics.X86](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.x86?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-intrinsics"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-intrinsics)

<a name="entry-csharp-using-system-runtime-intrinsics-using-systemruntimeintrinsics"></a>
## `using System.Runtime.Intrinsics;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-intrinsics-propósito"></a>
### Propósito

Crea vectores de ancho fijo para operaciones paralelas sobre datos.

Tipo representativo `Vector128`.

<a name="entry-csharp-using-system-runtime-intrinsics-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `Vector128` si las mediciones indican que un bucle crítico se beneficia de procesar varios elementos del mismo ancho a la vez.

<a name="entry-csharp-using-system-runtime-intrinsics-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.Intrinsics;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-intrinsics-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.Intrinsics;

System.Console.WriteLine(typeof(Vector128).Name);
```

<a name="entry-csharp-using-system-runtime-intrinsics-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.Intrinsics;
using System;

var vector = Vector128.Create(4);
Console.WriteLine(vector.GetElement(0));
```

<a name="entry-csharp-using-system-runtime-intrinsics-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.Intrinsics](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-loader"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-loader)

<a name="entry-csharp-using-system-runtime-loader-using-systemruntimeloader"></a>
## `using System.Runtime.Loader;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-loader-propósito"></a>
### Propósito

Separa los contextos de carga de ensamblados y sus reglas de resolución.

Tipo representativo `AssemblyLoadContext`.

<a name="entry-csharp-using-system-runtime-loader-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `AssemblyLoadContext.GetLoadContext` para determinar qué contexto cargó un ensamblado en una aplicación con complementos.

<a name="entry-csharp-using-system-runtime-loader-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.Loader;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-loader-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.Loader;

System.Console.WriteLine(typeof(AssemblyLoadContext).Name);
```

<a name="entry-csharp-using-system-runtime-loader-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.Loader;
using System;

var current = AssemblyLoadContext.GetLoadContext(typeof(object).Assembly);
Console.WriteLine(current?.Name);
```

<a name="entry-csharp-using-system-runtime-loader-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.Loader](https://learn.microsoft.com/dotnet/api/system.runtime.loader?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-remoting"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-remoting)

<a name="entry-csharp-using-system-runtime-remoting-using-systemruntimeremoting"></a>
## `using System.Runtime.Remoting;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-remoting-propósito"></a>
### Propósito

Contiene tipos de compatibilidad heredados, como ObjectHandle.

Tipo representativo `ObjectHandle`.

<a name="entry-csharp-using-system-runtime-remoting-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `ObjectHandle.Unwrap` en código de compatibilidad cuando la interfaz de activación heredada aún devuelve un valor encapsulado.

<a name="entry-csharp-using-system-runtime-remoting-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.Remoting;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-runtime-remoting-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.Remoting;

System.Console.WriteLine(typeof(ObjectHandle).Name);
```

<a name="entry-csharp-using-system-runtime-remoting-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.Remoting;
using System;

var handle = new ObjectHandle("hello");
Console.WriteLine(handle.Unwrap());
```

<a name="entry-csharp-using-system-runtime-remoting-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.Remoting](https://learn.microsoft.com/dotnet/api/system.runtime.remoting?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-datacontracts"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-datacontracts)

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-using-systemruntimeserializationdatacontracts"></a>
## `using System.Runtime.Serialization.DataContracts;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-propósito"></a>
### Propósito

Contiene la infraestructura para los metadatos de contratos de datos.

Tipo representativo `DataContract`.

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-cuándo-usarlo"></a>
### Cuándo usarlo

Inspecciona `DataContract` para diagnosticar el serializador o la compatibilidad del ensamblado con la representación del contrato.

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.Serialization.DataContracts;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.DataContractSerialization.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.DataContractSerialization.dll`

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.Serialization.DataContracts;

System.Console.WriteLine(typeof(DataContract).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.Serialization.DataContracts;
using System;

Console.WriteLine(typeof(DataContract).FullName);
```

<a name="entry-csharp-using-system-runtime-serialization-datacontracts-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.Serialization.DataContracts](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.datacontracts?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-formatters-binary"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters-binary)

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-using-systemruntimeserializationformattersbinary"></a>
## `using System.Runtime.Serialization.Formatters.Binary;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-propósito"></a>
### Propósito

Identifica la API obsoleta de BinaryFormatter para tareas de migración.

Tipo representativo `BinaryFormatter`.

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-cuándo-usarlo"></a>
### Cuándo usarlo

Al migrar un formato heredado, localiza `BinaryFormatter` y planifica un reemplazo compatible con un esquema explícito.

En .NET 10, los métodos de serialización integrados de BinaryFormatter producen PlatformNotSupportedException.

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.Serialization.Formatters.Binary;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Runtime.Serialization.Formatters.dll`
- El ensamblado reenvía tipos a otra DLL `System.Runtime.Serialization.Formatters.dll`

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.Serialization.Formatters.Binary;

#pragma warning disable SYSLIB0011
System.Console.WriteLine(typeof(BinaryFormatter).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.Serialization.Formatters.Binary;
using System;

#pragma warning disable SYSLIB0011
Console.WriteLine(typeof(BinaryFormatter).Name);
#pragma warning restore SYSLIB0011
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-binary-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · BinaryFormatter](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-formatters"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-formatters)

<a name="entry-csharp-using-system-runtime-serialization-formatters-using-systemruntimeserializationformatters"></a>
## `using System.Runtime.Serialization.Formatters;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-formatters-propósito"></a>
### Propósito

Contiene enumeraciones de compatibilidad de las API de formateadores heredadas.

Tipo representativo `TypeFilterLevel`.

<a name="entry-csharp-using-system-runtime-serialization-formatters-cuándo-usarlo"></a>
### Cuándo usarlo

Al migrar datos heredados, interpreta `TypeFilterLevel` como configuración del formateador anterior.

<a name="entry-csharp-using-system-runtime-serialization-formatters-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.Serialization.Formatters;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Runtime.Serialization.Formatters.dll`
- El ensamblado reenvía tipos a otra DLL `System.Runtime.Serialization.Formatters.dll`

<a name="entry-csharp-using-system-runtime-serialization-formatters-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.Serialization.Formatters;

System.Console.WriteLine(typeof(TypeFilterLevel).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.Serialization.Formatters;
using System;

Console.WriteLine(typeof(TypeFilterLevel).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-formatters-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.Serialization.Formatters](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.formatters?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization-json"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization-json)

<a name="entry-csharp-using-system-runtime-serialization-json-using-systemruntimeserializationjson"></a>
## `using System.Runtime.Serialization.Json;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-json-propósito"></a>
### Propósito

Lee y escribe JSON para código basado en contratos de datos.

Tipo representativo `DataContractJsonSerializer`.

<a name="entry-csharp-using-system-runtime-serialization-json-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `DataContractJsonSerializer` para mantener la compatibilidad con un cliente que ya depende de su representación JSON.

<a name="entry-csharp-using-system-runtime-serialization-json-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.Serialization.Json;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.DataContractSerialization.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Json.dll`

<a name="entry-csharp-using-system-runtime-serialization-json-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.Serialization.Json;

System.Console.WriteLine(typeof(DataContractJsonSerializer).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-json-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.Serialization.Json;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractJsonSerializer(typeof(int));
serializer.WriteObject(data, 42);
Console.WriteLine(System.Text.Encoding.UTF8.GetString(data.ToArray()));
```

<a name="entry-csharp-using-system-runtime-serialization-json-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.Serialization.Json](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.json?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-serialization"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-serialization)

<a name="entry-csharp-using-system-runtime-serialization-using-systemruntimeserialization"></a>
## `using System.Runtime.Serialization;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-serialization-propósito"></a>
### Propósito

Serializa objetos con contratos de datos explícitos y admite resolutores personalizados.

Tipo representativo `DataContractSerializer`.

<a name="entry-csharp-using-system-runtime-serialization-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `DataContractSerializer` para intercambiar un valor tipado en ambos sentidos entre componentes con un contrato de datos XML común.

<a name="entry-csharp-using-system-runtime-serialization-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.Serialization;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Primitives.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Json.dll`, `System.Runtime.Serialization.Primitives.dll`, `System.Runtime.Serialization.Schema.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-serialization-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.Serialization;

System.Console.WriteLine(typeof(DataContractSerializer).Name);
```

<a name="entry-csharp-using-system-runtime-serialization-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.Serialization;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractSerializer(typeof(int));
serializer.WriteObject(data, 42);
data.Position = 0;
Console.WriteLine(serializer.ReadObject(data));
```

<a name="entry-csharp-using-system-runtime-serialization-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.Serialization](https://learn.microsoft.com/dotnet/api/system.runtime.serialization?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime-versioning"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime-versioning)

<a name="entry-csharp-using-system-runtime-versioning-using-systemruntimeversioning"></a>
## `using System.Runtime.Versioning;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-versioning-propósito"></a>
### Propósito

Identifica las plataformas, los marcos de destino y los requisitos de compatibilidad.

Tipo representativo `TargetFrameworkAttribute`.

<a name="entry-csharp-using-system-runtime-versioning-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `FrameworkName` para leer la familia y versión del marco de destino en los metadatos de un ensamblado.

<a name="entry-csharp-using-system-runtime-versioning-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime.Versioning;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-versioning-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime.Versioning;

System.Console.WriteLine(typeof(TargetFrameworkAttribute).Name);
```

<a name="entry-csharp-using-system-runtime-versioning-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime.Versioning;
using System;

var framework = new FrameworkName(".NETCoreApp,Version=v10.0");
Console.WriteLine(framework.Version.Major);
```

<a name="entry-csharp-using-system-runtime-versioning-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime.Versioning](https://learn.microsoft.com/dotnet/api/system.runtime.versioning?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-runtime"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-runtime)

<a name="entry-csharp-using-system-runtime-using-systemruntime"></a>
## `using System.Runtime;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-runtime-propósito"></a>
### Propósito

Expone características de CLR y la configuración del recolector de elementos no utilizados.

Tipo representativo `GCSettings`.

<a name="entry-csharp-using-system-runtime-cuándo-usarlo"></a>
### Cuándo usarlo

Registra en un informe de rendimiento el modo real del GC del proceso con `GCSettings.IsServerGC`.

<a name="entry-csharp-using-system-runtime-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Runtime;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-runtime-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Runtime;

System.Console.WriteLine(typeof(GCSettings).Name);
```

<a name="entry-csharp-using-system-runtime-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Runtime;
using System;

Console.WriteLine(GCSettings.IsServerGC);
```

<a name="entry-csharp-using-system-runtime-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Runtime](https://learn.microsoft.com/dotnet/api/system.runtime?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-accesscontrol"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-accesscontrol)

<a name="entry-csharp-using-system-security-accesscontrol-using-systemsecurityaccesscontrol"></a>
## `using System.Security.AccessControl;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-accesscontrol-propósito"></a>
### Propósito

Modela las listas de control de acceso, las reglas y los derechos de acceso de Windows.

Tipo representativo `AccessControlType`.

<a name="entry-csharp-using-system-security-accesscontrol-cuándo-usarlo"></a>
### Cuándo usarlo

Elige un `AccessControlType` para conceder o denegar acceso a una cuenta en una regla de Windows.

<a name="entry-csharp-using-system-security-accesscontrol-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Security.AccessControl;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`
- El ensamblado reenvía tipos a otra DLL `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`

<a name="entry-csharp-using-system-security-accesscontrol-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Security.AccessControl;

System.Console.WriteLine(typeof(AccessControlType).Name);
```

<a name="entry-csharp-using-system-security-accesscontrol-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Security.AccessControl;
using System;

var access = AccessControlType.Allow;
Console.WriteLine(access);
```

<a name="entry-csharp-using-system-security-accesscontrol-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Security.AccessControl](https://learn.microsoft.com/dotnet/api/system.security.accesscontrol?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-authentication-extendedprotection"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication-extendedprotection)

<a name="entry-csharp-using-system-security-authentication-extendedprotection-using-systemsecurityauthenticationextendedprotection"></a>
## `using System.Security.Authentication.ExtendedProtection;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-authentication-extendedprotection-propósito"></a>
### Propósito

Describe la vinculación de canales y las directivas de autenticación extendida.

Tipo representativo `ExtendedProtectionPolicy`.

<a name="entry-csharp-using-system-security-authentication-extendedprotection-cuándo-usarlo"></a>
### Cuándo usarlo

Consulta `ExtendedProtectionPolicy` para comprobar si la autenticación integrada de Windows requiere vinculación de canal.

<a name="entry-csharp-using-system-security-authentication-extendedprotection-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Security.Authentication.ExtendedProtection;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`
- El ensamblado reenvía tipos a otra DLL `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-security-authentication-extendedprotection-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Security.Authentication.ExtendedProtection;

System.Console.WriteLine(typeof(ExtendedProtectionPolicy).Name);
```

<a name="entry-csharp-using-system-security-authentication-extendedprotection-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Security.Authentication.ExtendedProtection;
using System;

var policy = new ExtendedProtectionPolicy(PolicyEnforcement.Never);
Console.WriteLine(policy.PolicyEnforcement);
```

<a name="entry-csharp-using-system-security-authentication-extendedprotection-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Security.Authentication.ExtendedProtection](https://learn.microsoft.com/dotnet/api/system.security.authentication.extendedprotection?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-authentication"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-authentication)

<a name="entry-csharp-using-system-security-authentication-using-systemsecurityauthentication"></a>
## `using System.Security.Authentication;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-authentication-propósito"></a>
### Propósito

Define errores de autenticación e identificadores de protocolo.

Tipo representativo `SslProtocols`.

<a name="entry-csharp-using-system-security-authentication-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `SslProtocols.None` para que la plataforma negocie la versión TLS según su directiva.

<a name="entry-csharp-using-system-security-authentication-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Security.Authentication;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Primitives.dll`, `System.Net.Security.dll`
- El ensamblado reenvía tipos a otra DLL `System.Net.Primitives.dll`, `System.Net.Security.dll`

<a name="entry-csharp-using-system-security-authentication-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Security.Authentication;

System.Console.WriteLine(typeof(SslProtocols).Name);
```

<a name="entry-csharp-using-system-security-authentication-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Security.Authentication;
using System;

var protocols = SslProtocols.None;
Console.WriteLine(protocols);
```

<a name="entry-csharp-using-system-security-authentication-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Security.Authentication](https://learn.microsoft.com/dotnet/api/system.security.authentication?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-claims"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-claims)

<a name="entry-csharp-using-system-security-claims-using-systemsecurityclaims"></a>
## `using System.Security.Claims;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-claims-propósito"></a>
### Propósito

Modela las notificaciones de identidad, las identidades y las entidades de seguridad utilizadas en decisiones de autorización.

Tipo representativo `Claim`.

<a name="entry-csharp-using-system-security-claims-cuándo-usarlo"></a>
### Cuándo usarlo

Tras autenticar al usuario, usa `Claim` y `ClaimsIdentity` para transportar un nombre verificado u otro atributo.

<a name="entry-csharp-using-system-security-claims-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Security.Claims;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Security.Claims.dll`
- El ensamblado reenvía tipos a otra DLL `System.Security.Claims.dll`

<a name="entry-csharp-using-system-security-claims-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Security.Claims;

System.Console.WriteLine(typeof(Claim).Name);
```

<a name="entry-csharp-using-system-security-claims-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Security.Claims;
using System;

var identity = new ClaimsIdentity(new[] { new Claim(ClaimTypes.Name, "Example") }, "Demo");
Console.WriteLine(identity.Name);
```

<a name="entry-csharp-using-system-security-claims-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Security.Claims](https://learn.microsoft.com/dotnet/api/system.security.claims?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-pkcs"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-pkcs)

<a name="entry-csharp-using-system-security-cryptography-pkcs-using-systemsecuritycryptographypkcs"></a>
## `using System.Security.Cryptography.Pkcs;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-pkcs-propósito"></a>
### Propósito

Representa mensajes CMS/PKCS #7 firmados o envueltos mediante cifrado.

Tipo representativo `SignedCms`.

<a name="entry-csharp-using-system-security-cryptography-pkcs-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `SignedCms` para verificar la firma del contenido recibido en un contenedor CMS o PKCS#7.

<a name="entry-csharp-using-system-security-cryptography-pkcs-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Security.Cryptography.Pkcs;`
- Ensamblados `System.Security.Cryptography.Pkcs.dll`
- El ensamblado reenvía tipos a otra DLL `System.Security.Cryptography.Pkcs.dll`

<a name="entry-csharp-using-system-security-cryptography-pkcs-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Security.Cryptography.Pkcs;

System.Console.WriteLine(typeof(SignedCms).Name);
```

<a name="entry-csharp-using-system-security-cryptography-pkcs-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Security.Cryptography.Pkcs;
using System;

var cms = new SignedCms(new ContentInfo("sample"u8.ToArray()));
Console.WriteLine(cms.ContentInfo.Content.Length);
```

<a name="entry-csharp-using-system-security-cryptography-pkcs-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Security.Cryptography.Pkcs](https://learn.microsoft.com/dotnet/api/system.security.cryptography.pkcs?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-x509certificates"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-x509certificates)

<a name="entry-csharp-using-system-security-cryptography-x509certificates-using-systemsecuritycryptographyx509certificates"></a>
## `using System.Security.Cryptography.X509Certificates;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-x509certificates-propósito"></a>
### Propósito

Lee y administra certificados X.509, solicitudes y cadenas de certificados.

Tipo representativo `X509Certificate2`.

<a name="entry-csharp-using-system-security-cryptography-x509certificates-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `X500DistinguishedName` para representar o inspeccionar el sujeto X.509 antes de validar el certificado.

<a name="entry-csharp-using-system-security-cryptography-x509certificates-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Security.Cryptography.X509Certificates;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Security.Cryptography.dll`
- El ensamblado reenvía tipos a otra DLL `System.Security.Cryptography.dll`, `System.Windows.Extensions.dll`

<a name="entry-csharp-using-system-security-cryptography-x509certificates-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Security.Cryptography.X509Certificates;

System.Console.WriteLine(typeof(X509Certificate2).Name);
```

<a name="entry-csharp-using-system-security-cryptography-x509certificates-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Security.Cryptography.X509Certificates;
using System;

var subject = new X500DistinguishedName("CN=Example");
Console.WriteLine(subject.Name);
```

<a name="entry-csharp-using-system-security-cryptography-x509certificates-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Security.Cryptography.X509Certificates](https://learn.microsoft.com/dotnet/api/system.security.cryptography.x509certificates?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography-xml"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography-xml)

<a name="entry-csharp-using-system-security-cryptography-xml-using-systemsecuritycryptographyxml"></a>
## `using System.Security.Cryptography.Xml;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-xml-propósito"></a>
### Propósito

Proporciona formatos para firmar y cifrar documentos XML.

Tipo representativo `SignedXml`.

<a name="entry-csharp-using-system-security-cryptography-xml-cuándo-usarlo"></a>
### Cuándo usarlo

Usa una `Reference` con un identificador de elemento cuando la firma XML abarque una parte concreta del documento.

<a name="entry-csharp-using-system-security-cryptography-xml-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.Security.Cryptography.Xml;`
- Ensamblados `System.Security.Cryptography.Xml.dll`
- El ensamblado reenvía tipos a otra DLL `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.Xml.dll`

<a name="entry-csharp-using-system-security-cryptography-xml-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.Security.Cryptography.Xml;

System.Console.WriteLine(typeof(SignedXml).Name);
```

<a name="entry-csharp-using-system-security-cryptography-xml-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Security.Cryptography.Xml;
using System;

var reference = new System.Security.Cryptography.Xml.Reference("#message");
Console.WriteLine(reference.Uri);
```

<a name="entry-csharp-using-system-security-cryptography-xml-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Security.Cryptography.Xml](https://learn.microsoft.com/dotnet/api/system.security.cryptography.xml?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-cryptography"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-cryptography)

<a name="entry-csharp-using-system-security-cryptography-using-systemsecuritycryptography"></a>
## `using System.Security.Cryptography;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-cryptography-propósito"></a>
### Propósito

Proporciona funciones hash, valores aleatorios seguros y primitivas de cifrado.

Tipo representativo `SHA256`.

<a name="entry-csharp-using-system-security-cryptography-cuándo-usarlo"></a>
### Cuándo usarlo

Calcula la huella de los bytes con `SHA256.HashData` y compárala con un valor de referencia fiable.

<a name="entry-csharp-using-system-security-cryptography-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Security.Cryptography;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.ProtectedData.dll`, `System.Security.Cryptography.dll`

<a name="entry-csharp-using-system-security-cryptography-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Security.Cryptography;

System.Console.WriteLine(typeof(SHA256).Name);
```

<a name="entry-csharp-using-system-security-cryptography-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Security.Cryptography;
using System;

byte[] digest = SHA256.HashData("sample"u8);
Console.WriteLine(Convert.ToHexString(digest));
```

<a name="entry-csharp-using-system-security-cryptography-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Security.Cryptography](https://learn.microsoft.com/dotnet/api/system.security.cryptography?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-permissions"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-permissions)

<a name="entry-csharp-using-system-security-permissions-using-systemsecuritypermissions"></a>
## `using System.Security.Permissions;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-permissions-propósito"></a>
### Propósito

Contiene atributos antiguos de seguridad de acceso del código utilizados en ensamblados heredados.

Tipo representativo `SecurityPermissionAttribute`.

<a name="entry-csharp-using-system-security-permissions-cuándo-usarlo"></a>
### Cuándo usarlo

Busca `SecurityPermissionAttribute` al migrar desde .NET Framework para detectar dependencias de la seguridad de acceso del código antigua.

<a name="entry-csharp-using-system-security-permissions-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Security.Permissions;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-permissions-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Security.Permissions;

System.Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
```

<a name="entry-csharp-using-system-security-permissions-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Security.Permissions;
using System;

#pragma warning disable SYSLIB0003
Console.WriteLine(typeof(SecurityPermissionAttribute).Name);
#pragma warning restore SYSLIB0003
```

<a name="entry-csharp-using-system-security-permissions-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Security.Permissions](https://learn.microsoft.com/dotnet/api/system.security.permissions?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-policy"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-policy)

<a name="entry-csharp-using-system-security-policy-using-systemsecuritypolicy"></a>
## `using System.Security.Policy;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-policy-propósito"></a>
### Propósito

Contiene objetos de evidencia antiguos utilizados por las directivas de confianza de .NET Framework.

Tipo representativo `Evidence`.

<a name="entry-csharp-using-system-security-policy-cuándo-usarlo"></a>
### Cuándo usarlo

Revisa `Evidence` si una directiva de acceso del código antigua decidía según el origen del ensamblado.

<a name="entry-csharp-using-system-security-policy-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Security.Policy;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Security.AccessControl.dll`
- El ensamblado reenvía tipos a otra DLL `System.Security.AccessControl.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-policy-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Security.Policy;

System.Console.WriteLine(typeof(Evidence).Name);
```

<a name="entry-csharp-using-system-security-policy-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Security.Policy;
using System;

Console.WriteLine(typeof(Evidence).Name);
```

<a name="entry-csharp-using-system-security-policy-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Security.Policy](https://learn.microsoft.com/dotnet/api/system.security.policy?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security-principal"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security-principal)

<a name="entry-csharp-using-system-security-principal-using-systemsecurityprincipal"></a>
## `using System.Security.Principal;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-principal-propósito"></a>
### Propósito

Representa identidades, nombres y pertenencia a roles.

Tipo representativo `GenericPrincipal`.

<a name="entry-csharp-using-system-security-principal-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `GenericPrincipal.IsInRole` para autorizar una identidad ya verificada según roles de confianza.

<a name="entry-csharp-using-system-security-principal-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Security.Principal;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`

<a name="entry-csharp-using-system-security-principal-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Security.Principal;

System.Console.WriteLine(typeof(GenericPrincipal).Name);
```

<a name="entry-csharp-using-system-security-principal-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Security.Principal;
using System;

var principal = new GenericPrincipal(new GenericIdentity("Example"), new[] { "Reader" });
Console.WriteLine(principal.IsInRole("Reader"));
```

<a name="entry-csharp-using-system-security-principal-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Security.Principal](https://learn.microsoft.com/dotnet/api/system.security.principal?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-security"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Русский](RU-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-security) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-security)

<a name="entry-csharp-using-system-security-using-systemsecurity"></a>
## `using System.Security;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-security-propósito"></a>
### Propósito

Contiene excepciones comunes de seguridad y contratos de confianza históricos.

Tipo representativo `SecurityException`.

<a name="entry-csharp-using-system-security-cuándo-usarlo"></a>
### Cuándo usarlo

Captura `SecurityException` cuando la aplicación deba mostrar o registrar un acceso denegado por una biblioteca.

<a name="entry-csharp-using-system-security-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Security;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

<a name="entry-csharp-using-system-security-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Security;

System.Console.WriteLine(typeof(SecurityException).Name);
```

<a name="entry-csharp-using-system-security-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Security;
using System;

var error = new SecurityException("Example access refusal");
Console.WriteLine(error.Message);
```

<a name="entry-csharp-using-system-security-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Security](https://learn.microsoft.com/dotnet/api/system.security?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-servicemodel-syndication"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-servicemodel-syndication) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication)

<a name="entry-csharp-using-system-servicemodel-syndication-using-systemservicemodelsyndication"></a>
## `using System.ServiceModel.Syndication;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-servicemodel-syndication-propósito"></a>
### Propósito

Representa fuentes RSS y Atom y sus elementos.

Tipo representativo `SyndicationFeed`.

<a name="entry-csharp-using-system-servicemodel-syndication-cuándo-usarlo"></a>
### Cuándo usarlo

Crea un `SyndicationFeed` para publicar anuncios o actualizaciones de versiones como RSS o Atom.

<a name="entry-csharp-using-system-servicemodel-syndication-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.ServiceModel.Syndication;`
- Ensamblados `System.ServiceModel.Syndication.dll`
- El ensamblado reenvía tipos a otra DLL `System.ServiceModel.Syndication.dll`

<a name="entry-csharp-using-system-servicemodel-syndication-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.ServiceModel.Syndication;

System.Console.WriteLine(typeof(SyndicationFeed).Name);
```

<a name="entry-csharp-using-system-servicemodel-syndication-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.ServiceModel.Syndication;
using System;

var feed = new SyndicationFeed("Updates", "Example feed", new Uri("https://example.invalid/"));
Console.WriteLine(feed.Title.Text);
```

<a name="entry-csharp-using-system-servicemodel-syndication-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.ServiceModel.Syndication](https://learn.microsoft.com/dotnet/api/system.servicemodel.syndication?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-serviceprocess"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-serviceprocess) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess)

<a name="entry-csharp-using-system-serviceprocess-using-systemserviceprocess"></a>
## `using System.ServiceProcess;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-serviceprocess-propósito"></a>
### Propósito

Consulta servicios de Windows y expone interfaces para controlarlos.

Tipo representativo `ServiceController`.

<a name="entry-csharp-using-system-serviceprocess-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `ServiceController` en una herramienta de administración de Windows para identificar un servicio por su nombre de sistema.

<a name="entry-csharp-using-system-serviceprocess-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Requiere referencia a otro ensamblado `using System.ServiceProcess;`
- Ensamblados `System.ServiceProcess.ServiceController.dll`
- El ensamblado reenvía tipos a otra DLL `System.Security.Permissions.dll`, `System.ServiceProcess.ServiceController.dll`

<a name="entry-csharp-using-system-serviceprocess-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

Un ejemplo con un ensamblado externo necesita una dependencia adicional en la distribución.

```csharp
using System.ServiceProcess;

System.Console.WriteLine(typeof(ServiceController).Name);
```

<a name="entry-csharp-using-system-serviceprocess-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.ServiceProcess;
using System;

using var service = new ServiceController("ExampleService");
Console.WriteLine(service.ServiceName);
```

<a name="entry-csharp-using-system-serviceprocess-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.ServiceProcess](https://learn.microsoft.com/dotnet/api/system.serviceprocess?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-encodings-web"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-encodings-web) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-encodings-web) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web)

<a name="entry-csharp-using-system-text-encodings-web-using-systemtextencodingsweb"></a>
## `using System.Text.Encodings.Web;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-encodings-web-propósito"></a>
### Propósito

Aplica secuencias de escape al texto destinado a HTML, JavaScript y URL.

Tipo representativo `HtmlEncoder`.

<a name="entry-csharp-using-system-text-encodings-web-cuándo-usarlo"></a>
### Cuándo usarlo

Codifica texto plano con `HtmlEncoder` para que caracteres como `<` aparezcan como texto en HTML.

<a name="entry-csharp-using-system-text-encodings-web-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Text.Encodings.Web;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Text.Encodings.Web.dll`

<a name="entry-csharp-using-system-text-encodings-web-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Text.Encodings.Web;

System.Console.WriteLine(typeof(HtmlEncoder).Name);
```

<a name="entry-csharp-using-system-text-encodings-web-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Text.Encodings.Web;
using System;

Console.WriteLine(HtmlEncoder.Default.Encode("<tag>"));
```

<a name="entry-csharp-using-system-text-encodings-web-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Text.Encodings.Web](https://learn.microsoft.com/dotnet/api/system.text.encodings.web?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-nodes"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-nodes) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-nodes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes)

<a name="entry-csharp-using-system-text-json-nodes-using-systemtextjsonnodes"></a>
## `using System.Text.Json.Nodes;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-nodes-propósito"></a>
### Propósito

Proporciona un árbol JSON editable para aplicar cambios localizados.

Tipo representativo `JsonObject`.

<a name="entry-csharp-using-system-text-json-nodes-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `JsonObject` para modificar un campo en memoria antes de volver a escribir toda la estructura JSON.

<a name="entry-csharp-using-system-text-json-nodes-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Text.Json.Nodes;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-nodes-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Text.Json.Nodes;

System.Console.WriteLine(typeof(JsonObject).Name);
```

<a name="entry-csharp-using-system-text-json-nodes-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Text.Json.Nodes;
using System;

var item = new JsonObject { ["count"] = 3 };
item["count"] = 4;
Console.WriteLine(item["count"]!.GetValue<int>());
```

<a name="entry-csharp-using-system-text-json-nodes-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Text.Json.Nodes](https://learn.microsoft.com/dotnet/api/system.text.json.nodes?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-schema"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-schema) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-schema) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema)

<a name="entry-csharp-using-system-text-json-schema-using-systemtextjsonschema"></a>
## `using System.Text.Json.Schema;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-schema-propósito"></a>
### Propósito

Exporta un esquema JSON que describe un contrato de serialización .NET.

Tipo representativo `JsonSchemaExporter`.

<a name="entry-csharp-using-system-text-json-schema-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `JsonSchemaExporter` para documentar o validar la forma JSON de un tipo con las opciones actuales del serializador.

<a name="entry-csharp-using-system-text-json-schema-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Text.Json.Schema;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-schema-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Text.Json.Schema;

System.Console.WriteLine(typeof(JsonSchemaExporter).Name);
```

<a name="entry-csharp-using-system-text-json-schema-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Text.Json.Schema;
using System;

var options = System.Text.Json.JsonSerializerOptions.Default;
var schema = JsonSchemaExporter.GetJsonSchemaAsNode(options, typeof(int));
Console.WriteLine(schema["type"]);
```

<a name="entry-csharp-using-system-text-json-schema-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Text.Json.Schema](https://learn.microsoft.com/dotnet/api/system.text.json.schema?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-serialization-metadata"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization-metadata) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization-metadata) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata)

<a name="entry-csharp-using-system-text-json-serialization-metadata-using-systemtextjsonserializationmetadata"></a>
## `using System.Text.Json.Serialization.Metadata;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-serialization-metadata-propósito"></a>
### Propósito

Personaliza el contrato obtenido mediante reflexión que utiliza el serializador JSON.

Tipo representativo `DefaultJsonTypeInfoResolver`.

<a name="entry-csharp-using-system-text-json-serialization-metadata-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `DefaultJsonTypeInfoResolver` para diagnosticar o personalizar el contrato de tipo que usa `JsonSerializer`.

<a name="entry-csharp-using-system-text-json-serialization-metadata-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Text.Json.Serialization.Metadata;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-serialization-metadata-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Text.Json.Serialization.Metadata;

System.Console.WriteLine(typeof(DefaultJsonTypeInfoResolver).Name);
```

<a name="entry-csharp-using-system-text-json-serialization-metadata-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Text.Json.Serialization.Metadata;
using System;

var resolver = new DefaultJsonTypeInfoResolver();
var options = new System.Text.Json.JsonSerializerOptions { TypeInfoResolver = resolver };
Console.WriteLine(options.GetTypeInfo(typeof(int)).Type.Name);
```

<a name="entry-csharp-using-system-text-json-serialization-metadata-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Text.Json.Serialization.Metadata](https://learn.microsoft.com/dotnet/api/system.text.json.serialization.metadata?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-serialization"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization)

<a name="entry-csharp-using-system-text-json-serialization-using-systemtextjsonserialization"></a>
## `using System.Text.Json.Serialization;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-serialization-propósito"></a>
### Propósito

Controla los nombres JSON, los convertidores y los contratos generados a partir del código fuente.

Tipo representativo `JsonPropertyNameAttribute`.

<a name="entry-csharp-using-system-text-json-serialization-cuándo-usarlo"></a>
### Cuándo usarlo

Establece `JsonPropertyName` si un campo JSON debe conservar su nombre externo aunque se renombre la propiedad C#.

<a name="entry-csharp-using-system-text-json-serialization-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Text.Json.Serialization;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-serialization-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Text.Json.Serialization;

System.Console.WriteLine(typeof(JsonPropertyNameAttribute).Name);
```

<a name="entry-csharp-using-system-text-json-serialization-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Text.Json.Serialization;
using System;

var value = new Reading(3);
Console.WriteLine(System.Text.Json.JsonSerializer.Serialize(value));
record Reading([property: JsonPropertyName("count")] int Count);
```

<a name="entry-csharp-using-system-text-json-serialization-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Text.Json.Serialization](https://learn.microsoft.com/dotnet/api/system.text.json.serialization?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json)

<a name="entry-csharp-using-system-text-json-using-systemtextjson"></a>
## `using System.Text.Json;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-propósito"></a>
### Propósito

Lee JSON estructurado y serializa objetos .NET ordinarios.

Tipo representativo `JsonDocument`.

<a name="entry-csharp-using-system-text-json-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `JsonDocument` para leer algunas propiedades JSON y libéralo cuando termines de inspeccionarlas.

<a name="entry-csharp-using-system-text-json-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Text.Json;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Text.Json;

System.Console.WriteLine(typeof(JsonDocument).Name);
```

<a name="entry-csharp-using-system-text-json-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Text.Json;
using System;

using var json = JsonDocument.Parse("""{"count":3}""");
Console.WriteLine(json.RootElement.GetProperty("count").GetInt32());
```

<a name="entry-csharp-using-system-text-json-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Text.Json](https://learn.microsoft.com/dotnet/api/system.text.json?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-unicode"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-unicode) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-unicode) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode)

<a name="entry-csharp-using-system-text-unicode-using-systemtextunicode"></a>
## `using System.Text.Unicode;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-unicode-propósito"></a>
### Propósito

Define bloques Unicode y funciones auxiliares para trabajar directamente con texto UTF-8.

Tipo representativo `UnicodeRanges`.

<a name="entry-csharp-using-system-text-unicode-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `UnicodeRanges` para permitir un rango concreto en el codificador, como el latín básico.

<a name="entry-csharp-using-system-text-unicode-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Text.Unicode;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`, `System.Text.Encodings.Web.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-text-unicode-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Text.Unicode;

System.Console.WriteLine(typeof(UnicodeRanges).Name);
```

<a name="entry-csharp-using-system-text-unicode-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Text.Unicode;
using System;

Console.WriteLine(UnicodeRanges.BasicLatin.Length);
```

<a name="entry-csharp-using-system-text-unicode-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Text.Unicode](https://learn.microsoft.com/dotnet/api/system.text.unicode?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text)

<a name="entry-csharp-using-system-text-using-systemtext"></a>
## `using System.Text;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-propósito"></a>
### Propósito

Construye y codifica texto y trabaja con valores escalares de Unicode.

Tipo representativo `StringBuilder`.

<a name="entry-csharp-using-system-text-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `StringBuilder` para construir un informe con muchas adiciones y obtener la cadena final después del bucle.

<a name="entry-csharp-using-system-text-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Text;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Text.Encoding.CodePages.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Text.Encoding.Extensions.dll`

<a name="entry-csharp-using-system-text-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Text;

System.Console.WriteLine(typeof(StringBuilder).Name);
```

<a name="entry-csharp-using-system-text-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Text;
using System;

var text = new StringBuilder();
text.Append("Count = ").Append(3);
Console.WriteLine(text.ToString());
```

<a name="entry-csharp-using-system-text-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Text](https://learn.microsoft.com/dotnet/api/system.text?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-channels"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-channels) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-channels) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels)

<a name="entry-csharp-using-system-threading-channels-using-systemthreadingchannels"></a>
## `using System.Threading.Channels;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-channels-propósito"></a>
### Propósito

Proporciona colas asincrónicas para productores y consumidores, con o sin límite de capacidad.

Tipo representativo `Channel`.

<a name="entry-csharp-using-system-threading-channels-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `Channel.CreateBounded` si los productores pueden superar a los consumidores y necesitas limitar los elementos pendientes en memoria.

<a name="entry-csharp-using-system-threading-channels-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Threading.Channels;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Threading.Channels.dll`

<a name="entry-csharp-using-system-threading-channels-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Threading.Channels;

System.Console.WriteLine(typeof(Channel).Name);
```

<a name="entry-csharp-using-system-threading-channels-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Threading.Channels;
using System;

var queue = Channel.CreateBounded<int>(2);
await queue.Writer.WriteAsync(42);
queue.Writer.Complete();
Console.WriteLine(await queue.Reader.ReadAsync());
```

<a name="entry-csharp-using-system-threading-channels-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Threading.Channels](https://learn.microsoft.com/dotnet/api/system.threading.channels?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-tasks-dataflow"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-dataflow) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-dataflow) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow)

<a name="entry-csharp-using-system-threading-tasks-dataflow-using-systemthreadingtasksdataflow"></a>
## `using System.Threading.Tasks.Dataflow;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-tasks-dataflow-propósito"></a>
### Propósito

Conecta etapas de procesamiento asincrónico mediante bloques configurables.

Tipo representativo `BufferBlock<int>`.

<a name="entry-csharp-using-system-threading-tasks-dataflow-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `BufferBlock<T>` entre etapas asincrónicas si los mensajes intermedios deben esperar al siguiente paso.

<a name="entry-csharp-using-system-threading-tasks-dataflow-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Threading.Tasks.Dataflow;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Threading.Tasks.Dataflow.dll`

<a name="entry-csharp-using-system-threading-tasks-dataflow-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Threading.Tasks.Dataflow;

System.Console.WriteLine(typeof(BufferBlock<int>).Name);
```

<a name="entry-csharp-using-system-threading-tasks-dataflow-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Threading.Tasks.Dataflow;
using System;

var buffer = new BufferBlock<int>();
buffer.Post(42);
Console.WriteLine(await buffer.ReceiveAsync());
buffer.Complete();
```

<a name="entry-csharp-using-system-threading-tasks-dataflow-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Threading.Tasks.Dataflow](https://learn.microsoft.com/dotnet/api/system.threading.tasks.dataflow?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-tasks-sources"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-sources) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-sources) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources)

<a name="entry-csharp-using-system-threading-tasks-sources-using-systemthreadingtaskssources"></a>
## `using System.Threading.Tasks.Sources;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-tasks-sources-propósito"></a>
### Propósito

Contiene orígenes de bajo nivel para entregar resultados de ValueTask y programar su procesamiento.

Tipo representativo `ManualResetValueTaskSourceCore<int>`.

<a name="entry-csharp-using-system-threading-tasks-sources-cuándo-usarlo"></a>
### Cuándo usarlo

En un origen `ValueTask` reutilizable, incluye `Version` en el token y llama a `Reset` tras la lectura del resultado.

<a name="entry-csharp-using-system-threading-tasks-sources-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Threading.Tasks.Sources;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-threading-tasks-sources-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Threading.Tasks.Sources;

System.Console.WriteLine(typeof(ManualResetValueTaskSourceCore<int>).Name);
```

<a name="entry-csharp-using-system-threading-tasks-sources-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Threading.Tasks.Sources;
using System;

var source = new ManualResetValueTaskSourceCore<int>();
short token = source.Version;
source.SetResult(42);
Console.WriteLine(source.GetResult(token));
```

<a name="entry-csharp-using-system-threading-tasks-sources-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Threading.Tasks.Sources](https://learn.microsoft.com/dotnet/api/system.threading.tasks.sources?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading)

<a name="entry-csharp-using-system-threading-using-systemthreading"></a>
## `using System.Threading;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-propósito"></a>
### Propósito

Proporciona primitivas de cancelación, sincronización y coordinación de subprocesos.

Tipo representativo `CancellationTokenSource`.

<a name="entry-csharp-using-system-threading-cuándo-usarlo"></a>
### Cuándo usarlo

Pasa `CancellationTokenSource.Token` a una operación larga para detenerla al cerrar una ventana o pulsar Cancelar.

<a name="entry-csharp-using-system-threading-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Se importa automáticamente en .csx `using System.Threading;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.CoreLib.dll`, `System.Threading.AccessControl.dll`, `System.Threading.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Threading.Overlapped.dll`, `System.Threading.Thread.dll`, `System.Threading.ThreadPool.dll`, `System.Threading.dll`

<a name="entry-csharp-using-system-threading-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Threading;

System.Console.WriteLine(typeof(CancellationTokenSource).Name);
```

<a name="entry-csharp-using-system-threading-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Threading;
using System;

using var request = new CancellationTokenSource();
request.Cancel();
Console.WriteLine(request.Token.IsCancellationRequested);
```

<a name="entry-csharp-using-system-threading-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Threading](https://learn.microsoft.com/dotnet/api/system.threading?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-timers"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-timers) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-timers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers)

<a name="entry-csharp-using-system-timers-using-systemtimers"></a>
## `using System.Timers;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-timers-propósito"></a>
### Propósito

Programa eventos únicos o repetidos al vencer el intervalo de un temporizador.

Tipo representativo `Timer`.

<a name="entry-csharp-using-system-timers-cuándo-usarlo"></a>
### Cuándo usarlo

Configura `AutoReset = false` en `System.Timers.Timer` si el diagnóstico requiere una sola llamada tras un intervalo.

<a name="entry-csharp-using-system-timers-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Timers;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ComponentModel.TypeConverter.dll`
- El ensamblado reenvía tipos a otra DLL `System.ComponentModel.TypeConverter.dll`

<a name="entry-csharp-using-system-timers-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Timers;

System.Console.WriteLine(typeof(Timer).Name);
```

<a name="entry-csharp-using-system-timers-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Timers;
using System;

using var timer = new System.Timers.Timer(250) { AutoReset = false };
Console.WriteLine(timer.Interval);
```

<a name="entry-csharp-using-system-timers-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Timers](https://learn.microsoft.com/dotnet/api/system.timers?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-transactions"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-transactions) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-transactions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions)

<a name="entry-csharp-using-system-transactions-using-systemtransactions"></a>
## `using System.Transactions;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-transactions-propósito"></a>
### Propósito

Agrupa operaciones en una transacción que se confirma o se revierte en conjunto.

Tipo representativo `TransactionScope`.

<a name="entry-csharp-using-system-transactions-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `TransactionScope` si varias operaciones de un almacén transaccional deben completarse juntas y llama a `Complete` cuando terminen correctamente.

<a name="entry-csharp-using-system-transactions-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Transactions;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Transactions.Local.dll`
- El ensamblado reenvía tipos a otra DLL `System.Security.Permissions.dll`, `System.Transactions.Local.dll`

<a name="entry-csharp-using-system-transactions-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Transactions;

System.Console.WriteLine(typeof(TransactionScope).Name);
```

<a name="entry-csharp-using-system-transactions-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Transactions;
using System;

using var scope = new TransactionScope();
Console.WriteLine(Transaction.Current != null);
scope.Complete();
```

<a name="entry-csharp-using-system-transactions-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Transactions](https://learn.microsoft.com/dotnet/api/system.transactions?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-web"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-web) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-web) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-web)

<a name="entry-csharp-using-system-web-using-systemweb"></a>
## `using System.Web;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-web-propósito"></a>
### Propósito

Contiene funciones web para codificar URL, HTML y cadenas de consulta.

Tipo representativo `HttpUtility`.

<a name="entry-csharp-using-system-web-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `HttpUtility.ParseQueryString` en código de compatibilidad para leer un parámetro con nombre de la consulta de una URL.

<a name="entry-csharp-using-system-web-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Web;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Web.HttpUtility.dll`
- El ensamblado reenvía tipos a otra DLL `System.Security.Permissions.dll`, `System.Web.HttpUtility.dll`

<a name="entry-csharp-using-system-web-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Web;

System.Console.WriteLine(typeof(HttpUtility).Name);
```

<a name="entry-csharp-using-system-web-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Web;
using System;

var parsed = HttpUtility.ParseQueryString("page=2&sort=asc");
Console.WriteLine(parsed["page"]);
```

<a name="entry-csharp-using-system-web-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Web](https://learn.microsoft.com/dotnet/api/system.web?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-windows-input"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-input) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-input) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input)

<a name="entry-csharp-using-system-windows-input-using-systemwindowsinput"></a>
## `using System.Windows.Input;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-windows-input-propósito"></a>
### Propósito

Define un contrato de comandos que se usa habitualmente en los enlaces de la interfaz de usuario.

Tipo representativo `ICommand`.

<a name="entry-csharp-using-system-windows-input-cuándo-usarlo"></a>
### Cuándo usarlo

Enlaza `ICommand` a un botón en una interfaz compatible si `CanExecute` debe decidir cuándo está disponible.

<a name="entry-csharp-using-system-windows-input-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Windows.Input;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ObjectModel.dll`
- El ensamblado reenvía tipos a otra DLL `System.ObjectModel.dll`

<a name="entry-csharp-using-system-windows-input-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Windows.Input;

System.Console.WriteLine(typeof(ICommand).Name);
```

<a name="entry-csharp-using-system-windows-input-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Windows.Input;
using System;

ICommand? command = null;
Console.WriteLine(command?.CanExecute(null) ?? false);
```

<a name="entry-csharp-using-system-windows-input-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Windows.Input](https://learn.microsoft.com/dotnet/api/system.windows.input?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-windows-markup"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-markup) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-markup) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup)

<a name="entry-csharp-using-system-windows-markup-using-systemwindowsmarkup"></a>
## `using System.Windows.Markup;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-windows-markup-propósito"></a>
### Propósito

Contiene los metadatos que utilizan las herramientas de XAML para serializar valores.

Tipo representativo `ValueSerializerAttribute`.

<a name="entry-csharp-using-system-windows-markup-cuándo-usarlo"></a>
### Cuándo usarlo

Consulta `ValueSerializerAttribute` si una herramienta XAML necesita encontrar el mecanismo específico del tipo para convertir un valor en texto.

<a name="entry-csharp-using-system-windows-markup-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Windows.Markup;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.ObjectModel.dll`
- El ensamblado reenvía tipos a otra DLL `System.ObjectModel.dll`

<a name="entry-csharp-using-system-windows-markup-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Windows.Markup;

System.Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

<a name="entry-csharp-using-system-windows-markup-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Windows.Markup;
using System;

Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

<a name="entry-csharp-using-system-windows-markup-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Windows.Markup](https://learn.microsoft.com/dotnet/api/system.windows.markup?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-linq"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-linq) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-linq) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq)

<a name="entry-csharp-using-system-xml-linq-using-systemxmllinq"></a>
## `using System.Xml.Linq;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-linq-propósito"></a>
### Propósito

Representa árboles XML que se pueden consultar y modificar mediante LINQ.

Tipo representativo `XElement`.

<a name="entry-csharp-using-system-xml-linq-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `XElement` si un documento XML pequeño cabe en memoria y necesitas acceso directo a elementos y atributos.

<a name="entry-csharp-using-system-xml-linq-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Xml.Linq;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.Xml.Linq.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.Xml.Linq.dll`, `System.Xml.XDocument.dll`

<a name="entry-csharp-using-system-xml-linq-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Xml.Linq;

System.Console.WriteLine(typeof(XElement).Name);
```

<a name="entry-csharp-using-system-xml-linq-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Xml.Linq;
using System;

var xml = XElement.Parse("<items><item id='1'/></items>");
Console.WriteLine((int?)xml.Element("item")?.Attribute("id"));
```

<a name="entry-csharp-using-system-xml-linq-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Xml.Linq](https://learn.microsoft.com/dotnet/api/system.xml.linq?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-resolvers"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers)

<a name="entry-csharp-using-system-xml-resolvers-using-systemxmlresolvers"></a>
## `using System.Xml.Resolvers;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-resolvers-propósito"></a>
### Propósito

Resuelve entidades XML a partir de datos precargados para el procesamiento expresamente sin conexión.

Tipo representativo `XmlPreloadedResolver`.

<a name="entry-csharp-using-system-xml-resolvers-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `XmlPreloadedResolver` para resolver recursos XML conocidos desde copias precargadas, incluso sin conexión.

<a name="entry-csharp-using-system-xml-resolvers-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Xml.Resolvers;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.Xml.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-resolvers-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Xml.Resolvers;

System.Console.WriteLine(typeof(XmlPreloadedResolver).Name);
```

<a name="entry-csharp-using-system-xml-resolvers-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Xml.Resolvers;
using System;

var resolver = new XmlPreloadedResolver(null, XmlKnownDtds.None);
Console.WriteLine(resolver.GetType().Name);
```

<a name="entry-csharp-using-system-xml-resolvers-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Xml.Resolvers](https://learn.microsoft.com/dotnet/api/system.xml.resolvers?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-schema"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema)

<a name="entry-csharp-using-system-xml-schema-using-systemxmlschema"></a>
## `using System.Xml.Schema;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-schema-propósito"></a>
### Propósito

Carga esquemas XSD y valida la estructura de documentos XML.

Tipo representativo `XmlSchemaSet`.

<a name="entry-csharp-using-system-xml-schema-cuándo-usarlo"></a>
### Cuándo usarlo

Reúne los XSD en un `XmlSchemaSet` si una importación debe validar su estructura XML con esquemas preparados.

<a name="entry-csharp-using-system-xml-schema-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Xml.Schema;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XDocument.dll`

<a name="entry-csharp-using-system-xml-schema-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Xml.Schema;

System.Console.WriteLine(typeof(XmlSchemaSet).Name);
```

<a name="entry-csharp-using-system-xml-schema-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Xml.Schema;
using System;

var schemas = new XmlSchemaSet();
Console.WriteLine(schemas.Count);
```

<a name="entry-csharp-using-system-xml-schema-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Xml.Schema](https://learn.microsoft.com/dotnet/api/system.xml.schema?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-serialization"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization)

<a name="entry-csharp-using-system-xml-serialization-using-systemxmlserialization"></a>
## `using System.Xml.Serialization;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-serialization-propósito"></a>
### Propósito

Asigna los contratos de datos públicos de .NET a elementos y atributos XML.

Tipo representativo `XmlSerializer`.

<a name="entry-csharp-using-system-xml-serialization-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `XmlSerializer` si el cliente espera XML generado a partir de miembros públicos o de un valor tipado simple.

<a name="entry-csharp-using-system-xml-serialization-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Xml.Serialization;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.Xml.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XmlSerializer.dll`

<a name="entry-csharp-using-system-xml-serialization-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Xml.Serialization;

System.Console.WriteLine(typeof(XmlSerializer).Name);
```

<a name="entry-csharp-using-system-xml-serialization-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Xml.Serialization;
using System;

var serializer = new XmlSerializer(typeof(int));
using var text = new System.IO.StringWriter();
serializer.Serialize(text, 42);
Console.WriteLine(text.ToString());
```

<a name="entry-csharp-using-system-xml-serialization-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Xml.Serialization](https://learn.microsoft.com/dotnet/api/system.xml.serialization?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xpath"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath)

<a name="entry-csharp-using-system-xml-xpath-using-systemxmlxpath"></a>
## `using System.Xml.XPath;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xpath-propósito"></a>
### Propósito

Ejecuta expresiones de ruta sobre XML y proporciona navegadores.

Tipo representativo `XPathDocument`.

<a name="entry-csharp-using-system-xml-xpath-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `XPathDocument` y `CreateNavigator` para aplicar la misma consulta XPath a documentos con estructuras similares.

<a name="entry-csharp-using-system-xml-xpath-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Xml.XPath;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.XPath.XDocument.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XPath.XDocument.dll`, `System.Xml.XPath.dll`

<a name="entry-csharp-using-system-xml-xpath-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Xml.XPath;

System.Console.WriteLine(typeof(XPathDocument).Name);
```

<a name="entry-csharp-using-system-xml-xpath-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Xml.XPath;
using System;

var doc = new XPathDocument(new System.IO.StringReader("<x><n>42</n></x>"));
Console.WriteLine(doc.CreateNavigator().Evaluate("string(/x/n)"));
```

<a name="entry-csharp-using-system-xml-xpath-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Xml.XPath](https://learn.microsoft.com/dotnet/api/system.xml.xpath?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xsl-runtime"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime)

<a name="entry-csharp-using-system-xml-xsl-runtime-using-systemxmlxslruntime"></a>
## `using System.Xml.Xsl.Runtime;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xsl-runtime-propósito"></a>
### Propósito

Contiene la infraestructura de ejecución del código generado a partir de hojas de estilo.

Tipo representativo `XmlQueryRuntime`.

<a name="entry-csharp-using-system-xml-xsl-runtime-cuándo-usarlo"></a>
### Cuándo usarlo

Inspecciona `XmlQueryRuntime` para diagnosticar detalles internos del XSLT compilado y ejecuta normalmente las transformaciones con `XslCompiledTransform`.

<a name="entry-csharp-using-system-xml-xsl-runtime-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Xml.Xsl.Runtime;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.Xml.dll`

<a name="entry-csharp-using-system-xml-xsl-runtime-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Xml.Xsl.Runtime;

System.Console.WriteLine(typeof(XmlQueryRuntime).Name);
```

<a name="entry-csharp-using-system-xml-xsl-runtime-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Xml.Xsl.Runtime;
using System;

Console.WriteLine(typeof(XmlQueryRuntime).Namespace);
```

<a name="entry-csharp-using-system-xml-xsl-runtime-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Xml.Xsl.Runtime](https://learn.microsoft.com/dotnet/api/system.xml.xsl.runtime?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xsl"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl)

<a name="entry-csharp-using-system-xml-xsl-using-systemxmlxsl"></a>
## `using System.Xml.Xsl;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xsl-propósito"></a>
### Propósito

Configura los argumentos XSLT y ejecuta transformaciones de hojas de estilo.

Tipo representativo `XsltArgumentList`.

<a name="entry-csharp-using-system-xml-xsl-cuándo-usarlo"></a>
### Cuándo usarlo

Parametriza una transformación XSLT reutilizable con `XsltArgumentList`, por ejemplo para dar un límite de elementos a cada informe.

<a name="entry-csharp-using-system-xml-xsl-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Xml.Xsl;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Private.Xml.dll`
- El ensamblado reenvía tipos a otra DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-xsl-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Xml.Xsl;

System.Console.WriteLine(typeof(XsltArgumentList).Name);
```

<a name="entry-csharp-using-system-xml-xsl-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Xml.Xsl;
using System;

var arguments = new XsltArgumentList();
arguments.AddParam("limit", "", 5);
Console.WriteLine(arguments.GetParam("limit", ""));
```

<a name="entry-csharp-using-system-xml-xsl-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Xml.Xsl](https://learn.microsoft.com/dotnet/api/system.xml.xsl?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml)

<a name="entry-csharp-using-system-xml-using-systemxml"></a>
## `using System.Xml;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-propósito"></a>
### Propósito

Lee y escribe XML mediante lectores y escritores de flujo y el DOM.

Tipo representativo `XmlReader`.

<a name="entry-csharp-using-system-xml-cuándo-usarlo"></a>
### Cuándo usarlo

Usa `XmlReader` para recorrer XML en flujo y extraer elementos individuales sin cargar todo el árbol.

<a name="entry-csharp-using-system-xml-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using System.Xml;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`
- El ensamblado reenvía tipos a otra DLL `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using System.Xml;

System.Console.WriteLine(typeof(XmlReader).Name);
```

<a name="entry-csharp-using-system-xml-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Xml;
using System;

using var xml = XmlReader.Create(new System.IO.StringReader("<count>42</count>"));
xml.MoveToContent();
Console.WriteLine(xml.ReadElementContentAsInt());
```

<a name="entry-csharp-using-system-xml-temas-relacionados"></a>
### Temas relacionados

- [Microsoft Learn · System.Xml](https://learn.microsoft.com/dotnet/api/system.xml?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-zlibnative"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [한국어](KO-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative)

<a name="entry-csharp-using-zlibnative-using-zlibnative"></a>
## `using ZLibNative;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

<a name="entry-csharp-using-zlibnative-propósito"></a>
### Propósito

Encapsula la compresión zlib para el código de integración nativa del motor.

Tipo representativo `ZLIBStream`.

<a name="entry-csharp-using-zlibnative-cuándo-usarlo"></a>
### Cuándo usarlo

Comprueba el ensamblado que define `ZLIBStream` para identificar el contenedor de compresión nativo que carga el cliente.

<a name="entry-csharp-using-zlibnative-disponibilidad-en-el-motor"></a>
### Disponibilidad en el motor

- Directiva explícita `using ZLibNative;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `ClassicUO.Utility.dll`

<a name="entry-csharp-using-zlibnative-ejemplo-breve--cs"></a>
### Ejemplo breve · .cs

```csharp
using ZLibNative;

System.Console.WriteLine(typeof(ZLIBStream).Name);
```

<a name="entry-csharp-using-zlibnative-ejemplo-práctico--cs"></a>
### Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using ZLibNative;
using System;

Console.WriteLine(typeof(ZLIBStream).Assembly.GetName().Name);
```

<a name="entry-csharp-using-zlibnative-temas-relacionados"></a>
### Temas relacionados

- [UO API](ES-Runtime-API-Alphabetical-Index)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)


