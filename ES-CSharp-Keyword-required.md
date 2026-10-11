[Українська](CSharp-Keyword-required) · [Русский](RU-CSharp-Keyword-required) · [English](EN-CSharp-Keyword-required) · [Deutsch](DE-CSharp-Keyword-required) · [Français](FR-CSharp-Keyword-required) · [Italiano](IT-CSharp-Keyword-required) · [Español](ES-CSharp-Keyword-required) · [繁體中文](ZH-TW-CSharp-Keyword-required) · [日本語](JA-CSharp-Keyword-required) · [한국어](KO-CSharp-Keyword-required)

# C#: `required`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Requiere que se llame al miembro durante la inicialización a menos que el constructor esté marcado como SetsRequiredMembers.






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

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/required).
