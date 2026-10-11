[Українська](CSharp-Keyword-init) · [Русский](RU-CSharp-Keyword-init) · [English](EN-CSharp-Keyword-init) · [Deutsch](DE-CSharp-Keyword-init) · [Français](FR-CSharp-Keyword-init) · [Italiano](IT-CSharp-Keyword-init) · [Español](ES-CSharp-Keyword-init) · [繁體中文](ZH-TW-CSharp-Keyword-init) · [日本語](JA-CSharp-Keyword-init) · [한국어](KO-CSharp-Keyword-init)

# C#: `init`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Permite asignar la propiedad cuando se inicializa el objeto, en lugar de cambiarla arbitrariamente más adelante.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var item = new Item { Name = "Ore" };
System.Console.WriteLine(item.Name);
class Item { public required string Name { get; init; } }
```

Resultado:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
public required string Name { get; init; }
```

## Ejemplo 1: forma básica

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
        Profile profile = new() { Name = "Archer" };
        Console.WriteLine(profile.Name);
    }
}
public class Profile { public required string Name { get; init; } }
```

## Ejemplo 2: otra forma práctica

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
        Item item = new() { Code = 12, Label = "Ore" };
        Console.WriteLine($"{item.Code}:{item.Label}");
    }
}
public class Item { public required int Code { get; init; } public required string Label { get; init; } }
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/init).
