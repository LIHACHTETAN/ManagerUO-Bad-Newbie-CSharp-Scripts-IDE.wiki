[Українська](CSharp-Keyword-partial-type) · [Русский](RU-CSharp-Keyword-partial-type) · [English](EN-CSharp-Keyword-partial-type) · [Deutsch](DE-CSharp-Keyword-partial-type) · [Français](FR-CSharp-Keyword-partial-type) · [Italiano](IT-CSharp-Keyword-partial-type) · [Español](ES-CSharp-Keyword-partial-type) · [繁體中文](ZH-TW-CSharp-Keyword-partial-type) · [日本語](JA-CSharp-Keyword-partial-type) · [한국어](KO-CSharp-Keyword-partial-type)

# C#: `partial` — частковий тип

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

partial объединяет несколько объявлений одного типа при компиляции. Части должны принадлежать к тому же сборнику и пространству имен и содержать согласованное имя типа. Так можно поделить данные и поведение меж исходными файлами; это несколько отдельных типов.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new Item().Name);
partial class Item { public string Name => GetName(); }
partial class Item { private string GetName() => "Ore"; }
```

Результат:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
public partial class Label { }
public partial struct Rectangle { }
```

## Класс с данными и форматированием в разных файлах

Файл `Example.csproj`:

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

Файл `Program.cs`:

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

Файл `Label.Data.cs`:

```csharp
public partial class Label
{
    public string Name { get; init; } = "";
    public int Number { get; init; }
}
```

Файл `Label.Display.cs`:

```csharp
public partial class Label
{
    public string Format() => $"{Name} #{Number}";
}
```

Результат:

```text
Sensor #12
```

## Частичная структура с размерами и вычислением площади

Файл `Example.csproj`:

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

Файл `Program.cs`:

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

Файл `Rectangle.Size.cs`:

```csharp
public partial struct Rectangle
{
    public int Width { get; init; }
    public int Height { get; init; }
}
```

Файл `Rectangle.Area.cs`:

```csharp
public partial struct Rectangle
{
    public int Area => Width * Height;
}
```

Результат:

```text
48
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/partial-type).
