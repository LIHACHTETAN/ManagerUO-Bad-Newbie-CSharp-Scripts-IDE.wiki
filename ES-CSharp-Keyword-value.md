[Українська](CSharp-Keyword-value) · [Русский](RU-CSharp-Keyword-value) · [English](EN-CSharp-Keyword-value) · [Deutsch](DE-CSharp-Keyword-value) · [Français](FR-CSharp-Keyword-value) · [Italiano](IT-CSharp-Keyword-value) · [Español](ES-CSharp-Keyword-value) · [繁體中文](ZH-TW-CSharp-Keyword-value) · [日本語](JA-CSharp-Keyword-value) · [한국어](KO-CSharp-Keyword-value)

# C#: `value`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Un parámetro set/init/add/remove implícito con el valor pasado por la llamada.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var item = new Item();
item.Count = -2;
System.Console.WriteLine(item.Count);
class Item { private int count; public int Count { get => count; set => count = System.Math.Max(0, value); } }
```

Resultado:

```text
0
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
set => field = value;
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
        Meter value = new();
        value.Amount = -2;
        Console.WriteLine(value.Amount);
    }
}
public class Meter { private int amount; public int Amount { get => amount; set => amount = Math.Max(0, value); } }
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
        Storage storage = new();
        storage[0] = "ore";
        Console.WriteLine(storage[0]);
    }
}
public class Storage { private readonly string[] values = new string[2]; public string this[int index] { get => values[index]; set => values[index] = value; } }
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/value).
