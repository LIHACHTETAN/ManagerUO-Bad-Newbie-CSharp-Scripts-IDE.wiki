[Українська](CSharp-Keyword-unchecked) · [Русский](RU-CSharp-Keyword-unchecked) · [English](EN-CSharp-Keyword-unchecked) · [Deutsch](DE-CSharp-Keyword-unchecked) · [Français](FR-CSharp-Keyword-unchecked) · [Italiano](IT-CSharp-Keyword-unchecked) · [Español](ES-CSharp-Keyword-unchecked) · [繁體中文](ZH-TW-CSharp-Keyword-unchecked) · [日本語](JA-CSharp-Keyword-unchecked) · [한국어](KO-CSharp-Keyword-unchecked)

# C#: `unchecked`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Desactiva la comprobación de desbordamientos de enteros coincidentes; el resultado se trunca al rango de tipos.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = int.MaxValue;
System.Console.WriteLine(unchecked(value + 1));
```

Resultado:

```text
-2147483648
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
unchecked(expression) / unchecked { ... }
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
        int maximum = int.MaxValue;
        try { Console.WriteLine(checked(maximum + 1)); } catch (OverflowException) { Console.WriteLine("Overflow"); }
    }
}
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
        int maximum = int.MaxValue;
        int wrapped = unchecked(maximum + 1);
        Console.WriteLine(wrapped);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/checked-and-unchecked).
