[Українська](CSharp-Keyword-partial-member) · [Русский](RU-CSharp-Keyword-partial-member) · [English](EN-CSharp-Keyword-partial-member) · [Deutsch](DE-CSharp-Keyword-partial-member) · [Français](FR-CSharp-Keyword-partial-member) · [Italiano](IT-CSharp-Keyword-partial-member) · [Español](ES-CSharp-Keyword-partial-member) · [繁體中文](ZH-TW-CSharp-Keyword-partial-member) · [日本語](JA-CSharp-Keyword-partial-member) · [한국어](KO-CSharp-Keyword-partial-member)

# C#: `partial` es un término parcial

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Un miembro parcial tiene una declaración e implementación separadas dentro del tipo parcial. La implementación es obligatoria para la propiedad y el método públicos determinados; su firma debe coincidir con el anuncio. Se admiten propiedades parciales a partir de C# 13. El proyecto reúne todas las partes.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new Item().Read());
partial class Item { public partial int Read(); }
partial class Item { public partial int Read() => 7; }
```

Resultado:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
public partial string Format(string name, int count);
public partial string Name { get; set; }
```

## Declaración e implementación del método parcial público.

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
        var formatter = new Formatter();
        Console.WriteLine(formatter.Format("Bandages", 15));
    }
}
```

Archivo `Formatter.Contract.cs`:

```csharp
public partial class Formatter
{
    public partial string Format(string name, int count);
}
```

Archivo `Formatter.Implementation.cs`:

```csharp
public partial class Formatter
{
    public partial string Format(string name, int count) => $"{name}: {count}";
}
```

Resultado:

```text
Bandages: 15
```

## Propiedad parcial con validación de cesión.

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
        var settings = new Settings { Name = "  Traveller  " };
        Console.WriteLine($"[{settings.Name}]");
    }
}
```

Archivo `Settings.Contract.cs`:

```csharp
public partial class Settings
{
    public partial string Name { get; set; }
}
```

Archivo `Settings.Implementation.cs`:

```csharp
public partial class Settings
{
    private string name = "";
    public partial string Name
    {
        get => name;
        set => name = value.Trim();
    }
}
```

Resultado:

```text
[Traveller]
```

## Ejemplo 3

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        Counter value = new(5);
        Console.WriteLine(value.Value);
    }
}
public partial class Counter { public int Value { get; } public partial Counter(int value); }
public partial class Counter { public partial Counter(int value) { Value = value; } }
```

## Ejemplo 4

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        Signal value = new();
        value.Fired += () => Console.WriteLine("Fired");
        value.Fire();
    }
}
public partial class Signal { public partial event Action Fired; }
public partial class Signal { private Action? handlers; public partial event Action Fired { add { handlers += value; } remove { handlers -= value; } } public void Fire() { handlers?.Invoke(); } }
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/partial-member).
