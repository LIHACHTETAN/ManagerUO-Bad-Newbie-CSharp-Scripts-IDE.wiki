[Українська](CSharp-Keyword-partial-type) · [Русский](RU-CSharp-Keyword-partial-type) · [English](EN-CSharp-Keyword-partial-type) · [Deutsch](DE-CSharp-Keyword-partial-type) · [Français](FR-CSharp-Keyword-partial-type) · [Italiano](IT-CSharp-Keyword-partial-type) · [Español](ES-CSharp-Keyword-partial-type) · [繁體中文](ZH-TW-CSharp-Keyword-partial-type) · [日本語](JA-CSharp-Keyword-partial-type) · [한국어](KO-CSharp-Keyword-partial-type)

# C#: `partial` es un tipo parcial

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

parcial combina múltiples declaraciones del mismo tipo en tiempo de compilación. Las piezas deben pertenecer al mismo ensamblaje y espacio de nombres y tener un nombre de tipo coherente. De esta manera puede separar datos y comportamiento entre archivos fuente; No se trata de unos pocos tipos separados.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new Item().Name);
partial class Item { public string Name => GetName(); }
partial class Item { private string GetName() => "Ore"; }
```

Resultado:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
public partial class Label { }
public partial struct Rectangle { }
```

## Una clase con datos y formato en diferentes archivos.

Archivo `Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    
  </PropertyGroup>

</Project>
```

Archivo `Program.cs`:

```csharp
using System;
internal static class Program
{
    public static void Main()
    {
        var label = new Label { Name = "Sensor", Number = 12 };
        Console.WriteLine(label.Format());
    }
}
```

Archivo `Label.Data.cs`:

```csharp
public partial class Label
{
    public string Name { get; init; } = "";
    public int Number { get; init; }
}
```

Archivo `Label.Display.cs`:

```csharp
public partial class Label
{
    public string Format() => $"{Name} #{Number}";
}
```

Resultado:

```text
Sensor #12
```

## Estructura parcial con dimensiones y cálculo de área.

Archivo `Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    
  </PropertyGroup>

</Project>
```

Archivo `Program.cs`:

```csharp
using System;
internal static class Program
{
    public static void Main()
    {
        var size = new Rectangle { Width = 8, Height = 6 };
        Console.WriteLine(size.Area);
    }
}
```

Archivo `Rectangle.Size.cs`:

```csharp
public partial struct Rectangle
{
    public int Width { get; init; }
    public int Height { get; init; }
}
```

Archivo `Rectangle.Area.cs`:

```csharp
public partial struct Rectangle
{
    public int Area => Width * Height;
}
```

Resultado:

```text
48
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/partial-type).
