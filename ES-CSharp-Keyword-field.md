[Українська](CSharp-Keyword-field) · [Русский](RU-CSharp-Keyword-field) · [English](EN-CSharp-Keyword-field) · [Deutsch](DE-CSharp-Keyword-field) · [Français](FR-CSharp-Keyword-field) · [Italiano](IT-CSharp-Keyword-field) · [Español](ES-CSharp-Keyword-field) · [繁體中文](ZH-TW-CSharp-Keyword-field) · [日本語](JA-CSharp-Keyword-field) · [한국어](KO-CSharp-Keyword-field)

# C#: `field`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Se refiere a un campo de propiedad generado automáticamente dentro de su descriptor de acceso. Le permite combinar el almacenamiento automático con la verificación.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var item = new Item();
item.Count = -2;
System.Console.WriteLine(item.Count);
class Item { public int Count { get; set => field = System.Math.Max(0, value); } }
```

Resultado:

```text
0
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
public int Count { get; set => field = Math.Max(0, value); }
```

Sintaxis C# 14. El identificador @field puede hacer referencia a su propio miembro con el mismo nombre.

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
        Meter meter = new() { Count = -3 };
        Console.WriteLine(meter.Count);
    }
}
public class Meter { public int Count { get; set => field = Math.Max(0, value); } }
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
        Profile profile = new() { Name = " archer " };
        Console.WriteLine(profile.Name);
    }
}
public class Profile { public string Name { get => field ?? ""; set => field = value.Trim(); } }
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/field).
