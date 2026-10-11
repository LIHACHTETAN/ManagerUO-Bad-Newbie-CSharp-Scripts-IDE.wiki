[Українська](CSharp-Keyword-partial-type) · [Русский](RU-CSharp-Keyword-partial-type) · [English](EN-CSharp-Keyword-partial-type) · [Deutsch](DE-CSharp-Keyword-partial-type) · [Français](FR-CSharp-Keyword-partial-type) · [Italiano](IT-CSharp-Keyword-partial-type) · [Español](ES-CSharp-Keyword-partial-type) · [繁體中文](ZH-TW-CSharp-Keyword-partial-type) · [日本語](JA-CSharp-Keyword-partial-type) · [한국어](KO-CSharp-Keyword-partial-type)

# C#: `partial` is a partial type

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

partial combines multiple declarations of the same type at compile time. The parts must belong to the same assembly and namespace and have a consistent type name. This way you can separate data and behavior between source files; it is not a few separate types.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new Item().Name);
partial class Item { public string Name => GetName(); }
partial class Item { private string GetName() => "Ore"; }
```

Result:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
public partial class Label { }
public partial struct Rectangle { }
```

## A class with data and formatting in different files

File `Example.csproj`:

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

File `Program.cs`:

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

File `Label.Data.cs`:

```csharp
public partial class Label
{
    public string Name { get; init; } = "";
    public int Number { get; init; }
}
```

File `Label.Display.cs`:

```csharp
public partial class Label
{
    public string Format() => $"{Name} #{Number}";
}
```

Result:

```text
Sensor #12
```

## Partial structure with dimensions and area calculation

File `Example.csproj`:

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

File `Program.cs`:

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

File `Rectangle.Size.cs`:

```csharp
public partial struct Rectangle
{
    public int Width { get; init; }
    public int Height { get; init; }
}
```

File `Rectangle.Area.cs`:

```csharp
public partial struct Rectangle
{
    public int Area => Width * Height;
}
```

Result:

```text
48
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/partial-type).
