[Українська](CSharp-Keyword-partial-type) · [Русский](RU-CSharp-Keyword-partial-type) · [English](EN-CSharp-Keyword-partial-type) · [Deutsch](DE-CSharp-Keyword-partial-type) · [Français](FR-CSharp-Keyword-partial-type) · [Italiano](IT-CSharp-Keyword-partial-type) · [Español](ES-CSharp-Keyword-partial-type) · [繁體中文](ZH-TW-CSharp-Keyword-partial-type) · [日本語](JA-CSharp-Keyword-partial-type) · [한국어](KO-CSharp-Keyword-partial-type)

# C# : `partial` est un type partiel

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

partial combine plusieurs déclarations du même type au moment de la compilation. Les pièces doivent appartenir au même assembly et au même espace de noms et avoir un nom de type cohérent. De cette façon, vous pouvez séparer les données et le comportement entre les fichiers sources ; il ne s'agit pas de quelques types distincts.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new Item().Name);
partial class Item { public string Name => GetName(); }
partial class Item { private string GetName() => "Ore"; }
```

Résultat:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
public partial class Label { }
public partial struct Rectangle { }
```

## Une classe avec des données et un formatage dans différents fichiers

Fichier `Example.csproj` :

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

Fichier `Program.cs` :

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

Fichier `Label.Data.cs` :

```csharp
public partial class Label
{
    public string Name { get; init; } = "";
    public int Number { get; init; }
}
```

Fichier `Label.Display.cs` :

```csharp
public partial class Label
{
    public string Format() => $"{Name} #{Number}";
}
```

Résultat:

```text
Sensor #12
```

## Structure partielle avec dimensions et calcul de surface

Fichier `Example.csproj` :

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

Fichier `Program.cs` :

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

Fichier `Rectangle.Size.cs` :

```csharp
public partial struct Rectangle
{
    public int Width { get; init; }
    public int Height { get; init; }
}
```

Fichier `Rectangle.Area.cs` :

```csharp
public partial struct Rectangle
{
    public int Area => Width * Height;
}
```

Résultat:

```text
48
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/partial-type).
