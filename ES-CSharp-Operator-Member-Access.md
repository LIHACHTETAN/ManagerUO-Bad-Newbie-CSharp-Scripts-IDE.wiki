[Українська](CSharp-Operator-Member-Access) · [Русский](RU-CSharp-Operator-Member-Access) · [English](EN-CSharp-Operator-Member-Access) · [Deutsch](DE-CSharp-Operator-Member-Access) · [Français](FR-CSharp-Operator-Member-Access) · [Italiano](IT-CSharp-Operator-Member-Access) · [Español](ES-CSharp-Operator-Member-Access) · [繁體中文](ZH-TW-CSharp-Operator-Member-Access) · [日本語](JA-CSharp-Operator-Member-Access) · [한국어](KO-CSharp-Operator-Member-Access)

# Miembros, convocatoria e indexación.

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Un punto selecciona un miembro, () llama a un invocable, [] lee un elemento o un indexador. ?. y ?[] finalizar el acceso en null.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name?.Length ?? 0);
```

Resultado:

```text
0
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
value.Member / method(args) / items[index] / value?.Member
```

## Ejemplo 1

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
        string text = "ore";
        Console.WriteLine(text.ToUpperInvariant());
        Console.WriteLine(text[1]);
    }
}
```

## Ejemplo 2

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
        string[]? names = null;
        Console.WriteLine(names?[0] ?? "Missing");
        string? text = "wood";
        Console.WriteLine(text?.Length);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators).
